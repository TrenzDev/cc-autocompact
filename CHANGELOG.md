# Changelog

Every notable change goes here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/).

## [0.7.0] - 2026-12-20

For sessions that start other sessions, and the ones they start. Notes with the evidence: [docs/NOTES_0.7.0.md](docs/NOTES_0.7.0.md).

### Fixed

- **A compaction the model asked for was lost to traffic.** A message from another session, a subagent's hand-back or a subagent still running stopped it, and nothing brought it back: a busy main session wrote the marker again and again and never compacted. It is now kept (`keep_cancelled`, on) and runs, with no delay, at the end of the next turn that stays short (`pending_max_tool_calls`, 10) once no subagent is running. A person's message turns it back into the 0.6.0 retry; a long turn, an hour (`pending_minutes`), 5 runs or any compaction drop it. It only finishes a compaction already decided.
- **A queued `/compact` overtaken by a turn** is no longer always skipped: if it was queued with no delay and the turn that got in first was another session's and short, it runs right after it.
- **The question told the model never to compact on a message from another session.** With constant traffic that meant never. It now says: do what it asks, reply to whoever waits, and wrap up in the same turn if nothing is left half-done.
- `debug.jsonl` lines carry the session id: with several sessions in one folder, their lines looked like one session's (two "handoff re-injected" lines in the same second were two sessions).

### Added

- **A firm instruction near the end of the window** (`wrap_up_share`, by default the same as `hard_cap_share`): no longer a question, beside any message but a plugin's and, inside a long turn, after a tool result, once every 3% of the window. Text only; it compacts nothing.
- **`hard_cap_firm`** (off): at `hard_cap_share` the turn end compacts at once, even with a subagent running or a message from another session on its way. Off by default because it compacts where 0.6.0 stopped.
- **`background_work`** (`"wait"`): `"compact"` lets a closed task compact with subagents still running.
- **Own windows per session:** `session_windows` (a word of the title to a window), `base_window_tokens`, `full_window_sessions`, `over_window_idle_minutes`, and `child_window_tokens` for every session the desktop app started from another one (read from `spawnedFrom` in its metadata). The hard window is the app's: `autoCompactWindow` for the model in `settings.json` if set, else the engine's.
- `reminder_window_share` (0.4, as before): the question's share of the session's window.
- `/cc-doctor` shows the own and hard windows, where the instruction and the hard cap start, whether another session started this one, and a kept compaction.
- New log events and fields: `wrap_up`; `cancelled` with `kept: true`; `retry` with `pending: scheduled` and `pending dropped: …`; `scheduled` with `urgent: true` and `delay_ms: 0`.
- 18 tests (185 in all), modelled on a real day's log: a parent kept waking by reports and hand-backs, and children in long turns near a 1M window.

### Not changed

- Without the new keys, nothing compacts at a size where 0.6.0 would not have. The kept compaction only completes one the marker, the idle question or the hard cap already decided.

## [0.6.0] - 2026-11-05

### Install and docs

- The README is shorter and leads with the install, in the desktop app first. Two new drawings: the install in three steps and what the plugin does at each size of context. The settings, the log and the end-to-end check moved to [docs/CONFIGURATION.md](docs/CONFIGURATION.md).
- The `CLAUDE.md` rule is now optional: from 200k the plugin asks the model by itself.
- Marketplace entry with version, category and tags.

### Added (phase 2)

- **The policy decides.** `decide()` in `plugin/hooks/policy.ts` weighs what a compaction costs now against what it saves later; the marker is still required, and the floor (`min_context_tokens`, now 100k) still applies. New keys: `expected_calls`, `expected_cold_returns`, `margin`, `post_compact_tokens`, `post_compact_cached_tokens`, `summary_tokens`, `main_cache_ttl_minutes`.
- **Window nearly full** (`hard_cap_share`, 0.85): a turn end compacts even without the marker. Only at a turn end, never on a message.
- **Idle** (`idle_minutes` 45, `idle_mode` "ask", `idle_min_tokens` 300k): after a quiet stretch with the cache still warm, a closed task compacts; mid-task the model is asked once and compacts only if it answers with the marker.
- **Pacing** (`pacing`, `five_hour_*_pct`, `seven_day_*_pct`): near a usage limit, messages that did not come from a person get a note to keep work light or defer it; one resume prompt after the reset. A person's message is never touched.
- **Savings**: an estimate per session and week, and last week's line in `weekly.log` (`usd_per_point` to show points).
- Frequent log lines go to a per-session file; `compactions.jsonl` keeps the rare ones and is never written back shorter.

### Changed (phase 2)

- `reminder_tokens` defaults to 200k: from there a closed task saves about twice what compacting costs.

## [0.6.0-dev] - Phase 1 of 0.6.0, released with it

### Added

- **Every attempt is in the log.** `compactions.jsonl` now gets one line per decision on a marker or a wrap-up, and per scheduled, cancelled, refused, retried, finished or lost compaction, each with `event`, `reason`, `context_before` and the session id. Never the text of a message. The finished-compaction line keeps its old fields and adds `event: "compacted"` and `compaction_id`. Lines written before 0.6.0 have no `event`.
- **Compactions the mod didn't start** (Claude Code's auto-compact, a `/compact` you type) are logged as `app_compaction`, with their `trigger`.
- **A retry after a cancellation.** If a message or a new turn cancels a compaction during its delay, the mod tries once more after the next turn, if that turn was a short answer (at most `retry_max_tool_calls` tool calls, 3 by default), ended cleanly and nothing else came in during the delay. Not after a long turn, not after 30 minutes, not if anything compacted in between. The note to the model stays as it was.
- **`/cc-doctor`**: a short, read-only report on the config, the log, the last week's events, rate limits, the context and anything that would stop the mod working.
- New config key: `retry_max_tool_calls`.
- A marked point in `register.ts` where the marker path builds a `PolicyInput` and asks a pure decision function; the stand-in, `decideStub`, does what 0.5.0 did.

### Changed

- **The question for a message from another session.** It now says not to compact yet: that session doesn't see the reply and nobody would give the nudge, so the model does the request, replies if the other session is waiting, and wraps up after.
- The "not in sessions" decision no longer carries the session title.
- The stored session state has a new shape (`state-5`), so state kept by an older version starts over.

### Fixed

- **`context_after` was always `null`.** It is now taken from the compaction's own `tokensAfter` when the engine reports it, or else appended as a `context_after` line, with the same `compaction_id`, at the next measurement or turn end.

## [0.5.0] - 2026-11-01

The model now gets asked. The rule in `CLAUDE.md` depended on it remembering, and in the log of the first six compactions it never did.

### Added

- **The reminder.** When a message from you or from another session comes in between turns on the main thread and the context has crossed a new band (from 400k, then every 100k more), the model gets one short question next to it: is the task closed, and does what comes next not need this context? It only asks. Nothing compacts unless the model writes the marker, and going to the end of the window is fine if the task needs it. It starts over after any compaction. In a window under a million, the threshold drops to 40% of the window and the step to 10%. The reasoning and the numbers are in [D19](docs/DECISIONS.md#d19-size-may-ask-it-never-decides).
- **The note about a cancelled compaction.** If a message cancels a compaction during its delay, it tells the model so, once, and asks it to write the marker again when it finishes answering, if that still applies. Before this, nothing told it and the compaction was lost.
- New config keys: `reminder`, `reminder_tokens`, `reminder_every_tokens`.
- 22 tests (89 in all), 2 of them on security.

### Changed

- "No size thresholds" is now "size never compacts anything": the README, D1, D6 and the FAQ say so, because the reminder does look at the size, to ask.

### Security

- Both notes are constants in the code plus one number. Nothing from the transcript, a file or `config.json` goes in, a custom `marker` included. They reach the main thread only, and they can't compact, run anything or grant anything. See [SECURITY.md](SECURITY.md).

### Tested with

- 89 tests with `claude plugin test`, and engine 2.1.309 run the way the desktop app runs it, with a local server in the model's place that records what the engine sends. Not yet observed: what a real model does with the question.

## [0.4.0] - 2026-10-31

One plugin, installed with one line, that works with no configuration. And a new name.

### Changed

- **Name: cc-autocompact** (was second wind, never published). "secondwind" is already a tool for compressing coding agents' context, on GitHub, npm and PyPI; "autocompact" is the word people use for this in Claude Code, and almost nothing on GitHub uses it. The reasons are in [D17](docs/DECISIONS.md#d17-the-name-cc-autocompact).
- **One plugin.** The mod and the `wrap-up` skill live in `plugin/`, and the repository is a plugin marketplace: `/plugin install cc-autocompact --marketplace TrenzDev/cc-autocompact`.
- **No Python, no `settings.json`.** The mod now saves each compaction summary (`classic.PostCompact`) and puts the handoff back after a compaction or a `/clear` (`classic.SessionStart`) by itself. `hooks/save_summary.py` and `hooks/reinject_handoff.py` are gone, and so are the `SECOND_WIND_*` variables.
- **No config needed.** With no `config.json` the mod runs on its defaults (on, every session, 80k floor). The optional file moved to `~/.claude/cc-autocompact/config.json`, outside the plugin, so updates don't touch it; the logs moved there too. A `config.json` that isn't valid JSON switches the automatic trigger off and says so once.
- The handoff path comes from a `Handoff:` line in `CLAUDE.md`, read by both the skill and the mod (a relative `.md` path inside the project).
- `/compact-now` also tries the skill's namespaced name (`cc-autocompact:wrap-up`).
- On Windows the mod finds the desktop app's session titles by itself (`app_sessions_dir` can stay empty).
- New config keys: `summaries_dir` (or `"off"`), `reinject_handoff`, `handoff_max_chars`.
- The README images are redrawn: a tide record of the context, with a pen lettering of its own (`assets/lettering.py`), an animated illustration of the flow, and the plugin icon.

### Added

- `install.sh` for macOS and Linux. Both installers copy the plugin and add one line to `settings.json` only when asked.
- `tools/measure_context.py --compare`: two windows side by side, plus a direct estimate of what the mod's own compactions saved (`--log`), and `--figures` for the README chart.
- `assets/make_demo.py`: turns a screen recording into a light GIF and MP4 for the README.
- 67 tests (was 26), 28 of them on security.
- `SECURITY.md`: what the plugin reads and writes, the threat model, and private reporting.

### Security

A review before the first public release, against one question: can a repository you clone, or a hostile config, use this plugin against you? Every point has a test. See [SECURITY.md](SECURITY.md) and [D18](docs/DECISIONS.md#d18-only-the-mods-own-copy-of-the-handoff-goes-back).

- **The handoff that goes back is the mod's own copy.** When a turn ends with the marker, the mod copies the handoff into `~/.claude/cc-autocompact/handoffs/`; after a compaction or a `/clear` it puts back that copy, never the project's file. A `HANDOFF.md` that came inside a cloned repository, or one a later pull changed, is never injected, and the injected text says it is notes, not a message from the user.
- **The handoff can't point outside the project.** A `Handoff:` path must be a relative `.md` path inside the project (no `~`, no `..`, no absolute path), and the file is read only if its real path, links followed, is inside the project. A link to `~/.ssh` is refused.
- **The marker only counts as the model's own last line.** Not in a block quote, quotes, backticks or an open code block. The `Stop` fallback is read only when the turn's text is empty.
- **It writes only in its folders.** `summaries_dir` must be inside `~/.claude` and `log_file` a `.jsonl` inside `~/.claude/cc-autocompact`; anything else is refused with one toast. A project folder named `..` can't climb out of the summaries folder.
- **A hostile config can't inject text or commands.** `close_skill` must be a plain command name on one line (never `compact-now`), `marker` one line, long text is cut, and `delay_ms` and `handoff_max_chars` are capped.
- **The skill** applies the same `Handoff:` rule, and runs a `Capture:` command without asking only when it comes from your private instructions; one from a repository's `CLAUDE.md` waits for your yes.
- Checked: no network calls, no telemetry, no shell or `eval`; the installers download nothing and change only `env.CLAUDE_CODE_PLUGIN_DIRS` (tested on a sample `settings.json` with hooks, permissions and Unicode).

## [0.3.0] - 2026-10-31

The project gets a name, second wind, and everything public is now in English.

### Changed

- **Names.** The mod is `second-wind` (was `context-autopilot`), the command is `/compact-now` (was `/compactar-ya`) and the skill is `wrap-up` (was `cierre-ligero`). The hooks are `save_summary.py` and `reinject_handoff.py`, the meter is `tools/measure_context.py`, and the environment variables start with `SECOND_WIND_`.
- **Default marker** is `Ready to compact.` (was `Listo para compactar.`).
- **`config.json` keys** are in English: `enabled`, `debug`, `sessions`, `min_context_tokens`, `delay_ms`, `close_skill`, `marker`, `compact_instructions`, `log_file`, `app_sessions_dir`. Old configs are not read; copy your values over.
- **Log files**: `compactions.jsonl` with `time`, `session`, `session_id`, `context_before`, `context_after`, `trigger` (`task_done` or `manual`), and `debug.jsonl`.
- Summaries go to `~/.claude/compaction-summaries` by default.
- The installer switch is `-ApplySettings` (`-AplicarSettings` still works).
- The meter's flags are `--days`, `--until`, `--titles` and `--prices` (the Spanish ones still work) and its `--json` keys are in English.

### Added

- `marker` in `config.json`: use your own closing line, in any language.
- README images, drawn as SVG by `assets/make_assets.py`, in a light and a dark version, plus a 1280x640 social preview.
- 26 tests with `claude plugin test` (one more: a custom marker).

## [0.2.0] - 2026-10-31

The mod now compacts in the desktop app. Live check: it saw the marker, compacted a 779,650-token session, and the PostCompact hook saved the summary.

### Fixed

- **0.1.0 never compacted in the desktop app.** There every session runs headless (SDK), and on engine 2.1.309 `$.session.compact()` always rejects in that case (*"not available in a headless (-p / SDK) session yet: compaction here runs inside a turn (a /compact prompt)"*). The mod caught the error and only showed a 7-second toast. It now queues `/compact` with `$.command.run({ command: 'compact', args })`, which runs it as if the user typed it, as soon as the session is idle.

### Added

- **Marker fallback:** the mod also listens to the main thread's `Stop` event (`classic.Stop`, field `last_assistant_message`). If `turn.complete` arrives without text, the marker that `Stop` saw in that same turn counts. A subagent's `Stop`, or one from an earlier turn, does not.
- **Debug mode** (off by default): at every turn end, a toast with the decision and its reason, and a line in a JSONL file in the mod folder (last 400) with each compaction step and the engine's exact reason if it refuses.
- **Retries:** if the engine refuses to queue `/compact`, the mod retries twice, 3 s apart, then shows the reason and is free for the next one.
- The closing-skill setting accepts arguments.
- A more forgiving `config.json`: a key with the wrong type falls back to its default.
- 25 tests with `claude plugin test` (was 17). The test engine answers like the app: `$.session.compact()` always rejects.

### Changed

- A compaction is closed exactly once, by the first sign (what `$.command.run` returns, or the end of the `/compact` turn itself), and the `/compact` turn does not count as "a turn in between".
- A compaction that gives no sign in 10 minutes is considered lost.
- `context_after` in the log is `null` when the app hadn't updated the number yet.

## [0.1.0] - 2026-10-31

First version, in Spanish and private.

### Added

- A mod for the Claude Code desktop app that compacts the session when an answer ends with the marker line, with a context floor, an optional session list, a cancelable delay, a JSONL log and a manual command.
- A light wrap-up skill: when to close, a configurable handoff file, an optional step for your own system, and the marker.
- A PostCompact hook that saves every summary outside your projects, and a SessionStart hook that puts the handoff back after a compaction or a `/clear`.
- A meter that reads local `.jsonl` transcripts and reports how much carrying context costs.
- A Windows installer that copies everything into `~/.claude`, prints the `settings.json` block, and applies it only when asked, after a backup.

### Tested with

- Windows 11, the Claude Code desktop app with engine 2.1.309.
- Python 3.12 and Windows PowerShell 5.1.

[0.5.0]: https://github.com/TrenzDev/cc-autocompact/releases/tag/v0.5.0
[0.4.0]: https://github.com/TrenzDev/cc-autocompact/releases/tag/v0.4.0
[0.3.0]: https://github.com/TrenzDev/claude-context-autopilot/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/TrenzDev/claude-context-autopilot/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/TrenzDev/claude-context-autopilot/releases/tag/v0.1.0
