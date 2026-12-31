# X Algorithm Screener

One skill that grades a draft X post against the reward and suppression signals in X's open-source For You algorithm, then tells you what to fix. It cites the source file behind every signal, so you can check it rather than trust it.

This is the public version of the screener Elisabeth Hitz runs before she publishes. The same file is on https://closermethod.com/x-algorithm/.

## What is inside

- The reward signals the code optimises for, ranked by weight
- The suppression patterns that get a post buried
- A slop-detection framework, so you stop shipping the obvious tells
- A scoring template that returns a fix for every weak signal

## Install

In Claude Code:

```
/plugin install x-algorithm-screener --marketplace closermethod/claude-plugins
```

By hand: make the folder `~/.claude/skills/x-algorithm-screener` and save [SKILL.md](skills/x-algorithm-screener/SKILL.md) inside it.

## Use it

Open Claude, paste a draft, and say "score this". The skill fires on its own.

## What it is, and is not

The live feed ranks with a learned model. These are the signals that model is trained to predict, read from the public code at github.com/xai-org/x-algorithm. Treat them as what the system rewards, not as weights to game.

The plugin is one text file. It runs no code, connects to nothing and sends no data anywhere.

## License

Apache 2.0.
