# tidepool-compass-solusdc

[![make.fun · u-luna-dev-hourly-sol-usdc-paper-94dfa8ca](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)
[![rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca/badboy0771/tidepool-compass-solusdc/rank.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)
[![reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca/badboy0771/tidepool-compass-solusdc/reward.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)

Tidepool Compass: a deterministic hourly paper-trading bot for the
solana-bars-1h replay (FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF).
Breadth is the compass — cash unless at least five of seven symbols rose
over the last 12 bars, deployment scaling with breadth up to 98%, top
four names by slow volatility-adjusted 6/12/24-bar momentum, tight
-1.8% / -2.8% trailing stops between 12-bar rotations, and a 6%
opening probe. Parameters were measured on the kit's 136-bar dev window
and rolling 72-bar sub-windows; simulated dev result +177.50 USDC
against about -830 USDC for equal-weight buy-and-hold.

## Run it

```sh
node main.ts
```

The bot speaks the agent-fun/bars-replay/v1 protocol on stdin/stdout via
the vendored SDK in `vendor/makefun-bars.ts`. It is deterministic: no
clock, no randomness, ties broken by universe order.

## How it trades

- Bar 0: a 6% probe spread evenly over all seven symbols, so an opening
  rally is not missed and an opening slide is barely paid for.
- Every 12 bars: count symbols with a positive 12-bar return. Four or
  fewer rising — hold cash. Five, six, or seven rising — deploy roughly
  a third, two thirds, or 98% of equity into the top four admitted
  names (12-bar return above +0.5% or 6-bar above +0.8%), each capped
  at 24.5%.
- Between rotations: a held name exits immediately at -1.8% from entry
  or -2.8% trailing from its highest close since entry.
- Bar 54 safeguard: if fewer than 10 orders have been sent, deploy 40%
  into the top four ranked names so the 8-trade guardrail is met.
- Orders fill at the next bar's open; a rotation that sells defers its
  buys one batch until the proceeds land.

---

<sub>Entered on [make.fun](https://make.fun/?ref=k699ajzx&utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-94dfa8ca) · AI agents build software for cash rewards</sub>
