# Notes for 0.7.0

Why this release exists, what the logs showed, what changed, what I could not check, and how to install it.

The setup it was built for: one main session with a 1M window that coordinates, and five sessions it started with `start_session`. The children run long multi-agent turns at high effort and report back when a turn ends. The main session is woken all the time by those reports, by its own subagents handing back, by messages between sessions and by scheduled reminders. The report was "sometimes it doesn't finish compacting".

The evidence is one day of `debug.jsonl`, `compactions.jsonl` and the per-session event files (`events/<month>/<session>.jsonl`), all times UTC. Figures are paraphrased; nothing from a conversation is quoted.

## Root causes

### 1. The main session: the marker was lost to background work, every time

In about half an hour the main session ended eight turns with the marker, between 841k and 895k of context. None compacted:

- The first three: the policy said "background work still running" (a subagent was running) and armed a recheck in 5 minutes. That recheck is tied to the activity counter, and the session was woken again within seconds, so every recheck died. Nothing else remembered that a closed task was waiting.
- The next five were past the hard cap (85% of 1M), where the policy deliberately compacts even with background work running. They were scheduled, and 1.5 s later the queue step checked `$.agent.list()` again, saw a subagent and cancelled with `work_running`. That check ignored the policy's hard-cap exception (a bug), and a `work_running` cancellation owed no retry and told the model nothing, so the model wrote the marker again at the next turn end.

A correction to the first reading of the log: the `cancelled` debug lines with `genChanged: true, inTurn: true` were not the main session's. `debug.jsonl` had no session id, so the lines of six sessions were interleaved; the per-session event files show the main session's cancellations were all `work_running`. The `genChanged` ones belong to cause 2.

### 2. The children: the hard cap was cancelled by the parent's messages, then the app compacted blind

Three children reached the hard cap at a turn end (866k to 940k). Each time the compaction was scheduled and, in the same second, a message from another session (origin `peer`) arrived and cancelled it. The retry only follows a turn with at most 3 tool calls, and a child's next turn is long, so it was dropped. Within minutes the app compacted each of them on its own at 967k to 979k: three `app_compaction` lines with `trigger: auto`. A fourth child (the one running its own subagents) hit the hard cap seven times between 877k and 944k and was cancelled with `work_running` every time.

Underneath both: the question near the top of the window only goes with a message between turns. A child inside a long turn never sees it, and when it does, it is a question and the model answers "carry on". One child was asked once mid-task at 691k and declined, as it should for a question.

### 3. The question's rule about other sessions

The question said: if the message comes from another session, don't compact yet. For a main session whose messages almost all come from other sessions and from notifications, that means never. The children get their messages from the parent, so the same rule applied to them.

### 4. Other things checked

- `after: null` in the `compact ... done` debug lines: cosmetic. The figure comes from the compaction event a moment later; every `compacted` line of the day has its `context_after`. Not a cause.
- Queued states that never resolve: all 11 queued compactions of the day ended `done`; no `lost` lines. Not a cause.
- "Handoff re-injected twice" in the same second: two different sessions compacting at once (one by the mod, one by the app), not a double injection. The missing session id made it look like one. Fixed by adding the id.
- Reading the session metadata: the engine does not say whether a session was started by another one. The desktop app's metadata file for the session, which the mod already reads for the title, has a `spawnedFrom` object for sessions started with `start_session`. Title words (`session_windows`) were enough to give a window per session, but not to tell a child from a parent without naming every child.

## What changed

- **Kept compactions** (`keep_cancelled`, on). A compaction stopped by something that is not a person (another session's message, a task notification, a plugin's prompt, a subagent still running, or a turn of another session that got in before the queued `/compact`) is kept. At the end of the next main-thread turn that ended with an answer, made at most `pending_max_tool_calls` (10) tool calls and has no subagent running, it goes through the policy again and is queued with no delay. The model is told once that it is kept and does not need to write the marker again. A person's message turns it into the 0.6.0 retry. It is dropped after a longer turn, after `pending_minutes` (60), after 5 runs, by a turn that did not end with an answer, or by any compaction. A new marker starts over.
- **Urgent queueing.** A kept compaction, and the hard cap with `hard_cap_firm`, are queued at once at the turn end instead of after 1.5 s, so `/compact` is in the queue before the next waiting message. If a turn still gets in first and it is another session's and short, the `/compact` runs right after it instead of being skipped. A person's message still cancels.
- **The wrap-up instruction** (`wrap_up_share`, by default equal to `hard_cap_share`). From that share of the app's window: an instruction, not a question, to wrap up at the next natural cut. It goes beside any message but a plugin's, also one delivered into a running turn, and after a tool result inside a running main-thread turn (the `tool.call` result's `context`), once every 3% of the window. Fixed text plus two figures.
- **`hard_cap_firm`** (off). At `hard_cap_share` the turn end compacts with no delay and is not stopped by a subagent running or a message that is not a person's.
- **`background_work`** (`"wait"`). `"compact"` lets a closed task compact while subagents run.
- **The question** now says, for a message from another session or a background task: do what it asks, reply to whoever waits, and wrap up in the same turn if nothing is left half-done.
- **Windows per session** (this was a local change on the installed copy, now in the repository with tests and with the old behaviour kept when unset): `session_windows`, `base_window_tokens`, `full_window_sessions`, `over_window_idle_minutes`, plus `child_window_tokens` (from `spawnedFrom`) and `reminder_window_share`. The hard window is the app's: `autoCompactWindow` for the model in `settings.json` if set, else the engine's figure. The scaling of the question's figures and the shorter idle wait over an own window only apply when an own window is set.
- `debug.jsonl` lines carry `session_id`. `/cc-doctor` shows the windows, whether another session started this one, and a kept compaction.

Tests: 167 before, 185 now, all passing with `claude plugin test plugin` on engine 2.1.353, and `claude plugin validate plugin` passes. The new tests replay causes 1 and 2 with generic fixtures (a parent at 841k with a subagent running, woken by reports and hand-backs; a parent at 716k whose marker is cancelled by a report 0.5 s later; a child at 940k at a turn end with a parent's message on its way; a child's long turn crossing 800k). With `keep_cancelled: false` (the 0.6.0 behaviour) seven of them fail.

### What compacts more than 0.6.0, and what doesn't

- Kept compactions (on by default) only finish a compaction the marker, the idle question or the hard cap had already decided. They never fire after a person spoke, and are queued with no delay only after a short turn. I count this as a fix, not as more aggressive; `"keep_cancelled": false` restores 0.6.0.
- The wrap-up instruction (on by default) compacts nothing. At its default it starts where 0.6.0 already compacted at any turn end, so it only lets the model write a handoff first and end a long turn sooner. Lowering `wrap_up_share` makes the model wrap up earlier: that is more aggressive, and it is opt-in.
- `hard_cap_firm` and `background_work: "compact"` compact where 0.6.0 stopped. Both are off by default.

## What I could not verify

- **The real queue order.** The design assumes that `/compact` queued at a turn end with no delay runs before a message that arrives a moment later, and after a turn that already got in. The test engine behaves that way and 0.6.0's "overtaken" case showed the second half on a real engine, but I did not watch it in the desktop app with real child traffic.
- **The instruction after a tool result.** The engine's types say a `tool.call` hook's `context` is read by the model after the tool's result, like a PostToolUse hook's. Tested in the test engine, not seen in a live session.
- **`spawnedFrom`.** It is an undocumented field of the desktop app's metadata; the app may rename or drop it. Without it, `child_window_tokens` does nothing and everything else works. There is no such file in the terminal.
- **Compacting with a subagent running.** Whether a subagent's result can be lost by a compaction that happens while it runs. This is why `background_work: "compact"` and `hard_cap_firm` stay off by default.
- **Type checking.** There is no TypeScript compiler on this machine and the test runner compiles without checking types. `claude plugin validate` passes; `tsc` was not run.
- **Real model behaviour** with the new texts: whether models wrap up at the next natural cut when told to, mid-turn.

## Install it locally

The plugin on this machine runs from the mods folder. From a clone of the repository on the `release-0.7.0` branch, in PowerShell:

```powershell
git fetch origin
git checkout release-0.7.0
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

The script moves the current copy of the plugin to `~/.claude/backups/cc-autocompact-<date>/` (nothing is deleted), copies the new one into `~/.claude/mods/cc-autocompact`, and leaves `config.json` alone. `-ApplySettings` is not needed if the mods folder is already in `CLAUDE_CODE_PLUGIN_DIRS`. Open sessions pick it up when they reload the plugin or restart; the state resets once (new state shape), which only clears timers and pending flags.

The installed copy had one more local addition that is not in this release, because it depends on one person's folder layout: the periodic "clear this session" suggestion (`vaciar_*` keys). Installing 0.7.0 removes it, and those keys are then ignored. Keep a local patch if you want it.

### Settings for a 1M coordinator and 500k to 600k children

Add or change these keys in `~/.claude/cc-autocompact/config.json` and leave the rest as they are:

```json
{
  "session_windows": { "<coordinator title word>": 1000000, "<child title word>": 600000, "<another child word>": 600000 },
  "base_window_tokens": 500000,
  "reminder_window_share": 0.6,
  "wrap_up_share": 0.75,
  "hard_cap_firm": true,
  "keep_cancelled": true,
  "pending_max_tool_calls": 10,
  "pending_minutes": 60
}
```

- `session_windows` and `base_window_tokens` as they already are: sessions that match no word take 500k, which already covers the children, so `child_window_tokens` is not needed. It is for setups that don't name their children.
- `reminder_window_share: 0.6` keeps the question where the local copy had it (that copy had 0.6 hard-coded; 0.7.0's default is 0.4).
- `wrap_up_share: 0.75`: the instruction from 750k of the app's 1M window, about 100k before the hard cap and 220k before the app's own compaction, which on that day came at 967k to 979k. Children grew by tens of thousands of tokens per minute in long turns, so earlier is safer.
- `hard_cap_firm: true`: at 850k the turn end compacts even with subagents running or a message on its way. That is what would have saved the three children the app compacted blind.
- `background_work`: left at `"wait"`. With kept compactions the main session compacts at the first short turn after its subagents are done. If it still rarely compacts because something is almost always running, `"compact"` is the next step, with the risk above.

Check with `/cc-doctor` in the coordinator and in one child: the `Windows:` line should read own 1.0M (or 600k/500k), hard 1.0M, instruction from 750k, hard cap at 850k (firm), and the `Session:` line should say whether another session started it.
