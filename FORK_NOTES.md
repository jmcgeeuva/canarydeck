# Fork notes

What canarydeck changed from [orzanai/stardeck](https://github.com/orzanai/stardeck), why, and the scan results. For what it does and how to install it, see the [README](README.md).

Fork of `orzanai/stardeck` v0.1.3 at commit `75ecca26a82fe00becda345552d07433a90c4c40`. The first local review and edits are in commit `dd72932`. The fork was called `stardeck` until it was renamed `canarydeck`, so that the two plugins have different ids.

## SkillSpector report on the original (before)

`skillspector scan <repo> --no-llm` (v2.13.9) on `75ecca2`:

- Score 34/100, severity MEDIUM, recommendation CAUTION.
- 14 issues, all HIGH, all rule SC3 "Obfuscated Code" at 60% confidence, in seven places in `hooks/make-colors.js` (lines 618, 620, 701-705).
- Two analyzers degraded (`bundled_execution_surface`, `static_patterns_tool_misuse`), plus parser-limit notices.

## Changes

- Removed `hooks/make-colors.js` and `hooks/make-colors.d.ts` (vendored theme helper) and the theme override that used it.
- Removed `hooks/scene.ts` and the desktop starfield backdrop.
- Removed the welcome-line and placeholder text rewrites.
- Removed the `git` subprocess calls (status, remote, symbolic-ref, for-each-ref, rev-list) and the agent list polling.
- Removed the `tool.call` hooks (Edit/Write/Bash/TaskStop) and the `prompt.submit` hook that tracked background shells.
- Removed `assets/preview.gif` and the scene-size test; updated the `plugin.json` description.
- Kept: the usage, context and prompt-cache gauges, turn tokens, and the `session.start`, `session.measure`, `turn.*` and `ui.render` (AbovePrompt) hooks, with a 1s countdown timer and a 30s usage refresh.
- Added placeholder slots in `hooks/deck.ts`, so a new tab's deck is the same size before the first reply (it otherwise grows when the first data arrives). Gauges that have no data yet show as empty slots.
- The git and running-count display code in `hooks/line.ts` and `hooks/deck.ts` is dead, because those fields are now always empty.

## Why

- The SC3 findings were in the vendored color tables, long hex strings that read as encoded payloads. Most likely false positives, but they can't be cleared without reading them, and they only served the theme override. Removing the theme removed the file and the findings.
- The other removals are not SkillSpector fixes. They make the plugin display-only: no theme, backdrop or text changes, no subprocesses, and no hooks on tool calls or prompts.

## SkillSpector report on this branch (after)

`skillspector scan . --no-llm`: score 0/100, severity LOW, recommendation CAUTION. No SC3 findings. The same two analyzers are still degraded. It was tested live against `/usage` and `/context`.

## SkillSpector report after the canary changes

`skillspector scan <export of HEAD> --no-llm` (v2.13.9), on `ac75190`: score 22/100, severity MEDIUM, recommendation CAUTION. One finding: HIGH AS1 "Agent Config Directory Access" at `README.md:130`, a false positive, because that line only names `~/.claude/settings.json` as the place for the optional `canaryPhrase` option; the plugin never reads or writes it. No findings in the plugin code. Four analyzers degraded, plus parse-limit notices for `hooks/deck.ts`, `hooks/line.ts` and `hooks/register.tsx`.

## SkillSpector report after the rename to canarydeck

`skillspector scan <export> --no-llm` (v2.13.9), 2026-12-31: score 33/100, severity MEDIUM, recommendation CAUTION. Two findings, both HIGH AS1 "Agent Config Directory Access" and both in this file: the section above and the `canaryPhrase` option under "Canary icon" name the Claude Code settings file. They are documentation, not access, so both are false positives. No findings in the plugin code. Two analyzers degraded, plus parse-limit notices for `hooks/deck.ts`, `hooks/line.ts` and `hooks/register.tsx`.

`claude plugin test` passes (9 tests) and `claude plugin validate` passes, on Claude Code 2.1.358.

Scan an export (`git archive HEAD`), not the working folder: the engine writes `.claude-plugin/types/` there (git-ignored, not part of the repo), and scanning it scores 100/100 CRITICAL from the engine's own type files.

## Updates

Upstream changes do not arrive by themselves. They must be merged into this fork, reviewed and rescanned.

## Canary icon (added on this branch)

A bird icon at the end of the deck (and a short mark in the terminal line). Yellow while the session is following the rule that every final answer starts with the phrase set by the user: clicking the deck opens a small pane to type it, or it comes from the plugin's `canaryPhrase` setting. When a main-loop `turn.complete` has a non-empty answer that does not start with it, the icon turns red with a ring and a slash, the LED turns red, and it stays that way for the session (start a new tab).

Data access note: this reads the final answer text of each turn in the `turn.complete` hook, only to compare its first characters. Only a true/false flag is kept; the text is not stored, logged or sent anywhere. Aborted, error and refused turns and empty answers are ignored, and subagent turns are skipped.

### What the canary is for

It is a drift detector, named after the canary in a coal mine. Long sessions, context compaction and summaries can silently drop standing instructions. This fork uses one such instruction as the probe: the user's global `CLAUDE.md` tells the model to start every reply with a fixed phrase, and the canary checks that it still does. If the phrase disappears, the model has probably lost that file's instructions, which is a signal to start a fresh session before trusting anything else it says it is following.

- **Yellow bird:** every main-loop final answer so far has started with the phrase.
- **Red ringed and struck-through bird, red LED:** at least one answer did not. It stays red for the rest of the session, because one miss is enough to show the instructions were lost at some point.
- **Grey bird (terminal: `🐤 off`):** no canary is declared, so nothing is checked.
- **Setting the phrase:** click the deck (desktop), type a phrase in the pane and press Enter. **Turn off** clears it and resets the text box to its empty default. The phrase is kept in the plugin store, so it persists across sessions and takes precedence over the setting below. Saving shows a toast: reload plugins or start a new session to be sure it applies (the phrase already applies in the current session). Put a matching instruction in your global `~/.claude/CLAUDE.md` so the model uses it (for example, "Start every reply with `Jonathan,`").
- **Default:** off. A new user sees the grey bird until a phrase is added. The plugin's `canaryPhrase` option (empty by default) can supply one instead, in `~/.claude/settings.json`:

  ```json
  "pluginConfigs": { "canarydeck@canarydeck": { "options": { "canaryPhrase": "Jonathan," } } }
  ```

- **No file reads:** the plugin never reads `CLAUDE.md`. A hooks module may not use Node modules, and reading the file through `$.fs` stopped the deck from showing in the desktop app. A reload of the plugin clears a red state, so the check starts again with whatever phrase is set.
- **Terminal:** the `🐤 off` mark is text only and cannot be clicked; set the phrase from the desktop deck or the option.
- **Not possible:** a plugin cannot run `/reload-plugins` for you; the desktop app refuses it ("isn't available over a remote connection").
- **Tested live:** the red state was confirmed by sending one reply that deliberately did not start with the phrase.
- **Limits:** it checks one phrase, so it shows that one rule is being followed, not that all rules are. Turns with an empty answer, or that were aborted, errored or refused, are ignored, and so are subagent turns. A user-requested one-off exception, like the test above, trips it too.
