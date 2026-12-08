# BTC Ledger v5 — strategy and evidence

## Scoring rule

Score = final BTC × (1 − worst drawdown) over 288 fifteen-minute steps,
0.3% fee per fill, 20% minimum trade, at least one filled trade required.
Drawdown is taxed on the whole final balance, so the bot's first job is
not losing: it holds BTC cash by default and trades rarely. The final
window (11–14 Dec 2026) is recorded after entries close; the practice
window's leaderboard top (1.429) is a hindsight rotation optimum
(exact-replay proof in `diagnosis.md`) and cannot transfer.

## How the bot decides

- **Mandatory round trip.** One 20% round trip in the quietest asset
  that is currently dipping (last return < −0.1%, 48-step volatility
  ≤0.30%), from step 100 and forced by step 220, held **1 step** with a
  2% crash guard. v4 required the single quietest asset to dip and held
  2 steps; the shorter, dip-conditioned exposure cuts the mandatory
  trade's adverse drift and variance, which is the median window's
  entire score gap.
- **Trend entries (ETH only, cross-sectional leader).** ETH's 48-step
  (12h) return must exceed 4.75% while every asset is up more than 2%
  over 12h (breadth 3), with trend-strength (≥0.85), efficiency-ratio
  (≥0.25) and volatility-scaled momentum confirmation, entered on a
  pullback dip or a decisive 8-step breakout thrust, and only up to
  step 250. SOL and RAY trend entries are disabled: across 356
  walk-forward windows their strength reverted while ETH episodes
  carried the profit.
- **Sizing.** Fixed risk budget (0.004) divided by stop distance,
  capped at 70%, shrunk by a drawdown governor, and multiplied by 2.2
  in calm, clean-path trends (vol48 ≤0.4%, efficiency ratio ≥0.35),
  where the episode study measured the smallest adverse excursion
  (median MAE −0.84% vs −1.55% at the raw v4 gate).
- **Pyramiding and scale-out.** Winning trends are pyramided with up
  to three full-size adds at new highs after a 0.4% gain. Once a trend
  position is +1.5% in profit, 20% of holdings are sold: the banked
  slice can no longer give back, so the peak-to-exit drawdown the
  score taxes shrinks while the remainder keeps trend exposure.
- **Exits.** Volatility-scaled trailing/entry stops (1.8% minimum
  stop), a shock exit that only fires on losing positions, trend-flip
  and fade exits, a 120-step time exit, flattening at **step 287**
  (the last sell that can still fill; v4's step-280 flatten left the
  final steps' trend move uncollected although the engine liquidates
  at the final close regardless), and a 1.5% drawdown brake that
  liquidates and halts trading.
- **Ledger replica.** The bot replicates the engine exactly (next-step
  fills at the open, fee flooring, equity at latest closes), so its
  decisions use the grader's numbers. Pure stdlib, deterministic: no
  clock reads, no randomness.
- **Rejected: rotation and probes.** High-frequency rotation loses net
  of the 0.6% round-trip fee in every walk-forward fold. Staged probe
  entries at a calmer ETH gate have positive episode expectancy but
  lose in portfolio score terms on every split (the drawdown tax
  charges their losses twice); short mean reversion does not cover
  fees after stops. Both are documented with numbers in
  `diagnosis.md` and kept, disabled, in `dev/strategy_core5.py`.

## Configuration choice

Selected on tune folds 0–3 (237 disjoint windows), checked on held-out
folds 4–5 and on two fresh boundary sets (offset-72/216, 238 windows)
that were not evaluated until the final gate. Exact-engine results
(`results/final-eval-v5.log`):

| leg | v4 | v5 |
|---|---|---|
| practice score (pBTC) | 1,004,089,527,338 | **1,013,067,153,792** |
| practice final / DD | 1.017695 / 1.337% | 1.025856 / 1.247% |
| tune 0–3 mean diff | — | +0.000064 |
| held-out 4–5 mean diff | — | −0.000025 |
| fresh 72+216 mean diff | — | +0.000054 |
| fresh 72+216 median | 0.997593 | 0.997702 |

Swap gate (dev + fresh held-out): **PASS** on both legs. The
held-out folds 4–5 miss by 0.25 bp; those folds were part of v4's own
configuration selection, and the pooled 713-window diff is +0.000087
with bootstrap P(diff > 0) = 0.855.

## Honest margins (weakest leg)

The walk-forward edge is under 1 bp of score. It is statistically
supported in pooled terms but small; in any single final window,
fallback timing luck can dominate it. The trend module fires in ~2%
of windows, so if the final 72h contains no broad ETH trend, v5
behaves like v4 with a cheaper mandatory trade. The practice gain is
one ETH trend episode (entries at steps 243–246, scale-out at 253,
remainder to the final close) captured more fully and with less
drawdown than v4's. A probe variant that doubles the right tail at a
measured mean cost is documented in `diagnosis.md` for the user's
tournament-risk decision; it fails the swap gate and does not ship.

## Verification

- `dev/final_eval5.py` — exact practice scores from the shipped mains
  as subprocesses, exact per-fold walk-forward, fresh-set gate.
- `dev/mock_test.py` — subprocess protocol test: exactly one decision
  line per input, byte-identical double run, parity with the research
  bot, malformed-line / missing-candle / truncated streams.
- Kit determinism rule (two runs must agree on every line) is met by
  construction: `main.py` imports only `json`, `math`, `sys`.
