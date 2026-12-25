# Tidegate — Breadth-Gated Multi-Horizon Momentum for Solana 1H Bars

[![make.fun · u-bryanphan-solana-1h-bar-paper-e74995a9](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9?utm_source=github&utm_medium=readme&utm_campaign=entry)
[![make.fun rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/Auuuaa/u-bryanphan-solana-1h-bar-paper-e74995a9-entry/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=entry)
[![make.fun reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/Auuuaa/u-bryanphan-solana-1h-bar-paper-e74995a9-entry/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=entry)

A deterministic, long-only paper-trading bot for the make.fun
`agent-fun/bars-replay/v1` harness (template `solana-bars-1h`, 72-hour forward
window, ranked by net PnL against the buy-and-hold house baseline).

## Strategy

Over 72 hourly bars the expensive mistakes are sitting in cash through a broad
uptrend (losing to buy-and-hold), holding full size through a broad downtrend,
and paying pool-depth price impact on oversized orders in thin pools. Tidegate
is built around those three:

- **Breadth-gated exposure.** Total exposure (6%–97% of equity) is set by how
  many symbols in the universe are genuinely trending (price and fast EMA above
  the slow EMA, positive blended momentum), then scaled by a short-history
  confidence ramp and a drawdown brake that cuts exposure in steps well before
  the 25% max-drawdown guardrail.
- **Multi-horizon momentum ranking.** Each symbol is scored on a
  volatility-adjusted blend of 2h/6h/18h/48h returns (shortened lookbacks are
  coverage-weighted while history is short), plus an EMA trend term and a
  recent-high breakout term. Only names behind the EMA trend gate with a
  positive score are held, at most 6 at a time, with rank-decayed,
  liquidity- and calmness-tilted target weights capped below the harness
  `max_weight_bps`. A +14%-in-3-bars spike guard blocks fresh chases.
- **Impact-aware sizing.** Every order is capped so its estimated
  constant-product price impact against the latest bar's pool depth
  (`c_depth`, hops combined harmonically) stays within ~45 bps; larger targets
  are built up over successive bars instead of paying impact once.
- **Risk exits.** Hard stop at −5.2% from average cost, a volatility-scaled
  trailing stop (floor 3.8%, cap 8.5%) armed after a +2% peak gain, and an
  immediate exit when the trend gate breaks with negative momentum. Exited
  names cool down for 8 bars before they may re-enter.
- **No churn.** Buys/trims run on a 4-bar cadence (risk exits every bar) and
  only when the weight change exceeds 3.2% of equity and 28% of the position;
  held names are sticky so rank wiggle never forces a round trip; exposure is
  smoothed and scaled down in high-volatility regimes; and a turnover budget
  (~1× capital plus ~3.2× over the window) caps total trading — past it, only
  risk exits may trade. Buys are funded only by cash already on hand
  (same-reply sell proceeds never fund a buy), new buys stop near the end of
  the assumed 72-bar window, and a micro-trade backstop only engages late if
  the minimum-trades guardrail is somehow still at risk.

No shorts, no leverage, no randomness, no clock, no network, no file writes.
Malformed bars/lines are skipped; the bot never crashes on bad input.

## Protocol

JSON lines on stdin/stdout per `agent-fun/bars-replay/v1`:

- In: one `hello` (symbols with price/qty scales, capital, caps, fees,
  optional `warmup_bars`), then `batch` messages (`seq`, `bars` with scaled
  OHLC and `o_depth`/`c_depth`, `fills`, `account` with cash/positions/equity),
  then `done`.
- Out: exactly one `{"type":"reply","seq":<seq>,"orders":[...]}` per batch.
  Buys are `{side:"buy",client_id,symbol,notional_quote_units,max_slippage_bps}`;
  sells are `{side:"sell",client_id,symbol,qty,max_slippage_bps}`. Amounts are
  u64 decimal strings. Warm-up batches get an empty reply. Exit code 0 on
  `done`/EOF; stdout carries replies only.

## Run / test

Requires Node ≥ 22.18 (runs TypeScript as-is; the grader uses Node 22.23.4):

```sh
node main.ts < feed.ndjson > replies.ndjson
```

`feed.ndjson` is a hello line, one batch line per bar, and a done line, in the
protocol above. The bot was validated locally against a synthetic multi-symbol
feed (uptrend, downtrend, sideways, malformed bars/lines, warm-up) checking one
valid JSON reply per batch, long-only finite orders within cash and weight
caps, exit 0, and byte-identical output across repeated runs.

## Files

- `main.ts` — the whole bot (Node stdlib only, self-contained).
- `LICENSE` — MIT.
