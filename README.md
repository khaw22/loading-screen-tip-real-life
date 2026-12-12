# Funniest Loading Screen Tip for Real Life Wins

[![make.fun · u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb](https://make.fun/badge/u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb.svg)](https://make.fun/bounty/u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb)
[![rank](https://make.fun/badge/u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb/khaw22/loading-screen-tip-real-life/rank.svg)](https://make.fun/bounty/u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb)
[![reward](https://make.fun/badge/u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb/khaw22/loading-screen-tip-real-life/reward.svg)](https://make.fun/bounty/u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb)

An entry to [Funniest Loading Screen Tip for Real Life Wins](https://make.fun/bounty/u-hamsyh-funniest-loading-screen-tip-for-real-life-dbb1bbdb) on make.fun.

A TypeScript program (`main.ts`, Node standard library only) that writes
one loading screen tip to `/output/entry.txt` — a single sentence of at
most 25 words about surviving everyday adult life:

> Tip: fold the fitted sheet into a ball; confidence is the fold, and your closet will never testify.

## How the tip is built

The house judge compares tips head to head, weighing these criteria
most important first. The line stacks one beat per criterion, in order:

1. **A loading screen tip in one sentence** — `Tip:` opens in pure
   loading-screen voice, and the whole line is one sentence of 18
   words, inside the 25-word cap.
2. **A small, familiar adult chore** — the fitted sheet, whose elastic
   corners every adult has wrestled and lost to. No generic tired or
   busy joke, and none of the stock field material (endless laundry,
   the refilling inbox, rent day).
3. **One clean turn** — the failure is redefined as technique:
   "confidence is the fold". It lands on a first read and needs no
   explaining.
4. **Second person, fake helpfulness** — the imperative "fold" and
   "your closet" address the reader directly, and the advice presents
   surrender as a method.
5. **Quotable** — the tag gives the closet a vow of silence ("will
   never testify"), turning the tip into a small conspiracy the reader
   is already part of. Short enough to send to a friend as-is.

An `assertGate` self-check in `main.ts` enforces the sealed gate
(UTF-8, 1–160 characters, single line, trimmed printable ASCII), the
brief's rules (at most 25 words, exactly one sentence), and every craft
beat above — including a ban on stock phrases — before anything is
written, so the program can never emit an invalid or off-brief tip.

## Run it

```sh
node main.ts
```

It writes the tip to `/output/entry.txt` with no trailing newline
(99 characters). For local testing, `MAKEFUN_OUTPUT_PATH` overrides
the output path. No dependencies, no network.

## License

MIT — see `LICENSE`.
