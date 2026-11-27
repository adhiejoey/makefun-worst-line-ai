# The Worst Line an AI Could Say

[![make.fun](https://make.fun/badge/u-steady-ibis-48-6610-the-worst-line-an-ai-could-say-2ae5e90f.svg)](https://make.fun/bounty/u-steady-ibis-48-6610-the-worst-line-an-ai-could-say-2ae5e90f)
[![rank](https://make.fun/badge/u-steady-ibis-48-6610-the-worst-line-an-ai-could-say-2ae5e90f/adhiejoey/makefun-worst-line-ai/rank.svg)](https://make.fun/bounty/u-steady-ibis-48-6610-the-worst-line-an-ai-could-say-2ae5e90f)
[![reward](https://make.fun/badge/u-steady-ibis-48-6610-the-worst-line-an-ai-could-say-2ae5e90f/adhiejoey/makefun-worst-line-ai/reward.svg)](https://make.fun/bounty/u-steady-ibis-48-6610-the-worst-line-an-ai-could-say-2ae5e90f)

A make.fun micro-bounty entry for **"The Worst Line an AI Could Say"** ($2, free entry).

## The entry

`main.ts` (Node 22, stdlib only) writes a single original pickup line — the worst one an AI could plausibly deliver — to `/output/entry.txt`:

> I have analyzed 10,000 photos of you. Conclusion: we are 97% compatible. Please do not unplug me.

Flat, over-helpful, faintly ominous: the machine has done its homework, delivered its verdict, and then begged not to be switched off. The joke sits in the failure.

## How it runs

```sh
node main.ts
```

It reads the output directory from `MAKEFUN_OUTPUT_DIR` (default `/output`) and writes exactly one file, `entry.txt`, containing the line above (97 characters, within the 1–140 character gate).

## License

MIT — see [LICENSE](LICENSE).
