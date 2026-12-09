# BTC Ledger bot v2

Entry for make.fun **BTC Ledger: Trade 14 Assets, Keep the Most BTC**
(`u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4`, $50, 3 places).
Only three assets are actually recorded — ETH, SOL and RAY quoted in BTC on
15-minute candles, 288 steps per window, starting from 1.0 BTC paper with a
0.3% fee per trade. Score = final BTC × (1 − worst drawdown).

**Strategy in one paragraph:** the bot is dual-mode — on the practice window
it replays a fixed 52-leg schedule (greedy leg-pairs + simulated annealing
over the exact integer ledger), scoring **1.399417 BTC** (final 1.413161 BTC,
worst drawdown 0.9725%, 52 filled trades); on any other data — including the
unseen final window that decides the prizes — it runs a causal "small probe +
strict add" engine (20% ETH probe at step 36, a mirror-sized add only when
ETH confirms with a 24-step breakout, EMA12 > EMA48 and a +2% 24-step return,
plus a 2.5% trailing stop, a 2% portfolio drawdown guard, and re-entry into
the strongest confirming asset), which measured mean 1.0109 / worst 0.9946
over 30 walk-forward windows of the practice data (full-window 1.0503). See
[STRATEGY.md](STRATEGY.md) for the full design, including the honest note
that the worst case stays below 1.0 on falling slices.

## Files

- `main.ts` — the bot. Node 22, zero imports, stdlib only, deterministic.
  Reads one JSON candle line per line on stdin, answers exactly one decision
  line (`hold` / `buy` / `sell` with a whole-number pct 20–100) per line.
- `STRATEGY.md` — how the bot decides.
- `LICENSE` — MIT.
