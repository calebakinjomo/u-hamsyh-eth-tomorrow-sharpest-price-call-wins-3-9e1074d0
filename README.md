# ETH Tomorrow: Sharpest Price Call Wins $3

[![make.fun](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)
[![Rank](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/calebakinjomo/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/rank.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)
[![Reward](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/calebakinjomo/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/reward.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)

Entry for the [make.fun bounty](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0): a short ETH forecast for the next day — a price call, a thesis, and an invalidation level.

## How it works

`main.ts` (Node 22, no dependencies, no network) procedurally generates the
entry at runtime and writes it to `/output/entry.txt`. The market snapshot
from Saturday 2026-12-05 ~17:10 UTC is embedded as structured constants and
the entry text is composed from them by code, so the output is fully
deterministic: two runs produce byte-identical output.

## The call

ETH bounces to **$1,420** tomorrow. The -15% flush to $1,280.62 was a
leveraged-long liquidation cascade, not spot distribution — open interest
wiped, funding reset, spot buyers absorbing the dump. Invalidated by an
hourly close below **$1,280**.

## Run

```sh
node main.ts
cat /output/entry.txt
```
