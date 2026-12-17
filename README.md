# Pump.fun 6H Paper Sprint — Momentum-Gated Launch Flip

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911/kkker-yeran/makefun-pump-dec17/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911/kkker-yeran/makefun-pump-dec17/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911)

Entry for make.fun competition
`u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911`
(harness `pumpfun-replay/v2`, protocol `agent-fun/replay/v2`).

## Run

```sh
PYTHONHASHSEED=0 python3 -P -s main.py
```

`main.py` is self-contained (Python standard library only, no network, no
files) and deterministic — no clock, environment, or randomness, so both
verification executions produce identical action logs. It speaks
newline-delimited JSON on stdin/stdout: one `hello`, then `batch` messages
(events / marks / fills / account; u64 values as decimal strings), exactly
one `{"type":"reply","seq":<batch seq>,"orders":[...]}` line per batch, and
stops on `done`. Buy orders carry `quote_lamports`, sell orders carry
`token_amount`; both carry a unique `client_id` and `max_slippage_bps`.

## Strategy

**Main flip (tight, fast).** Buy only launches created ≤ 3 slots ago with
real quote reserves ≥ 10 SOL, creator not sold, ≤ 3 non-creator wallets in
the creation slot (bundle filter), ≥ 4 trades seen, and sell flow ≤ 20% of
buy flow. Candidates are ranked by reserve velocity (real reserves per slot
of age); size is 1.2% of real reserves clamped to [0.08, 0.18] SOL and
capped by the harness per-order cap (`max_order_bps_of_real_reserve`),
skipped below 0.04 SOL. Total exposure ≤ 0.60 SOL, ≤ 5 open positions.
Full-position exits at +22% take profit (decaying to +8% late in the
window), −12% stop, creator sell, 4 slots of dead tape, or 8 slots max
hold from the buy decision. Buy slippage 1200 bps, sell 3000 bps.

**Probe trades (guardrail insurance).** The minimum bar needs a round trip
of ≥ 0.01 SOL on ≥ 20 distinct coins. While fewer than 28 distinct mints
have been bought, up to two 0.015 SOL probes run at a time on launches past
the main window (age 4–24 slots, real reserves ≥ 2.5 SOL, ≤ 6 bundled
wallets, sell flow ≤ 35%), always leaving one slot free for a main flip.
Probe exits: +15% / −10% / creator sell / dead tape / 8 slots.

**Risk controls.** A mint is never rebought. New main flips stop if marked
equity falls below 94% of starting capital; with ≤ 0.60 SOL exposure on
10 SOL capital, drawdown stays far below the 50% guardrail. Completed
curves are left to the harness to close.

## License

MIT — see `LICENSE`.
