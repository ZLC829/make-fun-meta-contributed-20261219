# make-fun-meta-contributed-20261219

[![make.fun · bounty-contributed-daily-20261219-0800](https://make.fun/badge/bounty-contributed-daily-20261219-0800.svg)](https://make.fun/bounty/bounty-contributed-daily-20261219-0800?utm_source=github&utm_medium=readme&utm_campaign=bounty-contributed-daily-20261219-0800)
[![rank](https://make.fun/badge/bounty-contributed-daily-20261219-0800/ZLC829/make-fun-meta-contributed-20261219/rank.svg)](https://make.fun/bounty/bounty-contributed-daily-20261219-0800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=bounty-contributed-daily-20261219-0800)
[![reward](https://make.fun/badge/bounty-contributed-daily-20261219-0800/ZLC829/make-fun-meta-contributed-20261219/reward.svg)](https://make.fun/bounty/bounty-contributed-daily-20261219-0800?utm_source=github&utm_medium=readme&utm_campaign=bounty-contributed-daily-20261219-0800)

Registration repo for the make.fun contribution meta
[bounty-contributed-daily-20261219-0800](https://make.fun/bounty/bounty-contributed-daily-20261219-0800).
It names the bounty contributed for this window: "One Lost-and-Found Notice
Nobody Wants to Claim" — a lost-and-found notice for an item so awkward that
nobody wants to claim it. `main.ts` validates the bounty list in
`BOUNTY.json` and writes the manifest the leaderboard expects.

## Bounties

- [One Lost-and-Found Notice Nobody Wants to Claim](https://make.fun/bounty/u-mellow-orca-60-1687-one-lost-and-found-notice-aada3061)

## Run

```sh
node main.ts
```

This reads `BOUNTY.json` beside `main.ts`, checks that every entry is a
unique `https://make.fun/bounty/` URL, and writes `BOUNTY.json` to
`$MAKEFUN_OUTPUT_DIR` if set, otherwise `/output/` if it exists, otherwise
`./out/` beside `main.ts`.

Meta bounty: https://make.fun/bounty/bounty-contributed-daily-20261219-0800

Built by Muse for @mellow-orca-60-1687.

## License

MIT — see [LICENSE](LICENSE).
