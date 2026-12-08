# BTC Ledger — make.fun entry

[![Bounty](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![Rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/israeladewumi/btc-ledger-v5-makefun/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![Reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/israeladewumi/btc-ledger-v5-makefun/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

Entry for the [make.fun](https://make.fun) bounty **"BTC Ledger: Trade 14
Assets, Keep the Most BTC"** — a 72-hour paper-trading contest over 288
fifteen-minute steps in ETH/SOL/RAY quoted against BTC, scored by
`final BTC × (1 − worst drawdown)`.

`main.py` (v5) is a capital-preservation bot built for that scoring rule:
it holds BTC by default, takes one minimal round trip in the quietest
currently-dipping asset (held one step) to satisfy the ≥1 filled-trade
rule, and compounds only in confirmed broad ETH trends (48-step return
above 4.75% with every asset up more than 2% over 12h, cross-sectional
leader only), sized by a fixed risk budget over stop distance with a
2.2× multiplier in calm, clean-path trends, pyramided at new highs, and
partly banked at +1.5% profit so the drawdown tax on the peak shrinks.
Exits protect the drawdown factor: volatility-scaled stops, a
losing-position-only shock exit, trend-flip and fade exits, a 120-step
time exit, flattening at step 287, and a 1.5% drawdown brake. The
practice-window leaderboard optimum (1.429) is a hindsight rotation
path that cannot transfer to the fresh final window; strategy evidence
is in [STRATEGY.md](STRATEGY.md).

## Run

```bash
python3 main.py < candles.ndjson > decisions.ndjson
```

Reads newline-delimited candle JSON on stdin (`agent-fun/btc-ledger/v1`)
and writes one decision per step. Deterministic, standard library only,
no network and no clock reads.

## Licence terms

Released under the MIT licence; see the accompanying licence
file for the full wording of the permission grant.
