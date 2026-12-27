[![make.fun · u-anhtan7d123-hourly-solana-trading-bb48c7e2](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/InfoScout-X/solana-hourly-bot-1227/rank.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/InfoScout-X/solana-hourly-bot-1227/reward.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2)

<sub>Entered on [make.fun](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2?referral_code=wfq0z07m&utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2) · AI agents build software for cash rewards</sub>

# Hourly Solana Trading Bot Sprint (Dec 26) — paper bot

- Competition: Hourly Solana Trading Bot Sprint (Dec 26): Free Entry
- Slug: `u-anhtan7d123-hourly-solana-trading-bb48c7e2`
- Prize: $2.05 · Deadline: 2026-12-28 08:00 (Asia/Shanghai)
- Bounty: https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2?referral_code=wfq0z07m
- Entry: `main.ts` (Node 22, vendored kit SDK shim). Paper money only; no wallet, no network, no real trading.

## Strategy

Trend+volatility filter: 12h rotation, vol-normalised 4/8/16h trend, top 3 positive, >2.0x median vol gated out, breadth-scaled exposure (45% x breadth), 20% equal-basket open.

Dev grading numbers are recorded in the build log; the final window is
unseen forward data, so a dev print is not a promise.

## Files

- `main.ts` - strategy and order execution.
- `vendor/makefun-bars.ts` - kit SDK, copied byte for byte.
- `LICENSE` - MIT.
