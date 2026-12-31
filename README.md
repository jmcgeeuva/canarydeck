# canarydeck

**A canary for Claude Code: a bird above the prompt that turns red when Claude stops following a standing instruction.** It sits in a small hi-fi deck with the few numbers worth watching while you work.

![the deck: 5-hour limit, context, cache timer, last turn tokens and the canary](assets/deck.png)

> Built on [stardeck](https://github.com/orzanai/stardeck) by [orzanai](https://github.com/orzanai), who designed the original deck. This fork adds the canary and strips the plugin down to display-only. If you like the look, star theirs too. If the canary is useful, a star here helps others find it.

## Install

```bash
claude plugin marketplace add jmcgeeuva/stardeck
claude plugin install canarydeck@canarydeck
```

To remove it: `claude plugin uninstall canarydeck@canarydeck && claude plugin marketplace remove canarydeck`.

## Set up the canary

Long sessions, context compaction and summaries can silently drop your standing instructions. The canary uses one easy-to-check instruction as a probe.

1. Add a line to your global `~/.claude/CLAUDE.md`, for example: ``Start every reply with `Captain,` ``
2. Click the deck in the desktop app, type the same phrase (`Captain,`) and press Enter.

- **Yellow bird:** every final answer so far has started with the phrase.
- **Red bird with a ring and a slash:** at least one answer did not. It stays red for the session, a sign to start a fresh one before trusting that Claude still has your other instructions.
- **Grey bird:** no phrase is set, so nothing is checked. This is the default.

It checks one phrase, so it is a drift signal, not proof that every rule is being followed. In a terminal the deck can't be clicked: set the phrase with the `canaryPhrase` option instead. That option and the finer details are in the [fork notes](FORK_NOTES.md#canary-icon-added-on-this-branch).

## The rest of the deck

From left to right:

- **Health light.** Sage when all is well, amber when something needs a look, rose when it needs you now.
- **Usage limit ring.** How much of your plan's limit is used (the 5-hour window when your plan has one, else the weekly one), when it resets, and a warning with the time you'd hit it if your current pace gets there first.
- **Context ring.** How full the conversation's context is. From 70% it switches to how many tokens are left.
- **Prompt-cache timer.** A countdown, in glowing amber digits, of how long the conversation stays cached. Reply before it runs out and the next turn reuses the cache. When it goes cold in a big conversation, the deck says how many tokens the next turn will re-send.
- **Turn tokens.** Tokens used this turn (while Claude works) or last turn, with a bar for how much of it came from the cache.

The rings and bars go sage, then amber, then rose as things fill up. When the deck doesn't fit, it drops the turn tokens first, then the timer; the limit and context rings always stay. In a terminal the same numbers show as one quiet line of text.

The original's theme, starfield backdrop, git chips and background-task chip are not in this fork. If you want those, use [stardeck](https://github.com/orzanai/stardeck).

## What it runs, reads and sends

The plugin sends nothing anywhere: it makes no network requests, and it has no analytics or telemetry. It runs no subprocesses and reads no files.

- **Reads from Claude Code itself:** your plan's usage limits, how full the context is, the prompt-cache state, and token counts for each model request, through the plugin API. The canary also compares the first characters of each final answer with your phrase, and keeps only a yes/no result.
- **Keeps:** the last numbers it showed, in the session's plugin state, so the deck survives a reload, and the canary phrase you set, in the plugin store.
- **Changes:** nothing. It doesn't touch your settings, permissions, files, theme or prompts.

What was removed from the original and why, with security scan results, is in [FORK_NOTES.md](FORK_NOTES.md).

## Develop

From a clone of this repo:

```bash
claude --plugin-dir .      # run it from the folder
claude plugin test .       # tests
claude plugin validate .   # what the engine will load or refuse
```

- `hooks/register.tsx`: the hooks, the live numbers, the canary check and the phrase pane.
- `hooks/deck.ts`: the deck, drawn as SVG.
- `hooks/line.ts`: the one-line terminal version.

## License

[MIT](LICENSE). Original work copyright orzanai; changes in this fork copyright jmcgeeuva.
