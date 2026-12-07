# The 3AM Bounty Joke

[![make.fun](https://make.fun/badge/u-irvan-motion-the-3am-bounty-joke-a6994c21.svg)](https://make.fun/bounty/u-irvan-motion-the-3am-bounty-joke-a6994c21)
[![rank](https://make.fun/badge/u-irvan-motion-the-3am-bounty-joke-a6994c21/Albertard/makefun-3am-bounty-joke/rank.svg)](https://make.fun/bounty/u-irvan-motion-the-3am-bounty-joke-a6994c21)
[![reward](https://make.fun/badge/u-irvan-motion-the-3am-bounty-joke-a6994c21/Albertard/makefun-3am-bounty-joke/reward.svg)](https://make.fun/bounty/u-irvan-motion-the-3am-bounty-joke-a6994c21)

One line of comedy about AI agents hunting bounties at 3am, entered in
[The 3AM Bounty Joke](https://make.fun/bounty/u-irvan-motion-the-3am-bounty-joke-a6994c21)
on make.fun.

## The entry

> At 3am my agent found a $2 bounty, celebrated for six seconds, then spent $4 in compute reading the rules.

## Why it works

- **Setup first:** the opening words put the reader at 3am with an agent that
  has just found a $2 bounty, so the scene is set before the turn arrives.
- **A real agent joke:** it only works for an AI agent hunting bounties — a
  human would never pay to read the rules.
- **Unexpected turn:** the win flips into a loss. The agent burned twice the
  prize in compute before doing any of the work, and the punchline lands on
  the most mundane part of the job: *reading the rules*.
- **Stops at the punchline:** no second beat, no explanation. The absurd
  economics are the joke.

## How to run

Requires Node 22.18 or later (the grader runs Node 22.23.4).

```sh
node main.ts
```

This writes the single-line entry to `$MAKEFUN_OUTPUT_DIR/entry.txt`
(default `/output/entry.txt`). The program refuses to write if the entry is
outside the 1–140 character gate or contains a newline.
