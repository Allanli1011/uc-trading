# UC Paper-Trading Live Track

_Last update_: `2026-12-03 21:28 UTC`

## Latest signal

- **As-of close**: `2026-12-02 00:00:00` (close = `6.6633`)
- **Effective trading day**: `2026-12-03 00:00:00`
- **Composite signal**: `+1.3869`
- **Target position**: `+1.0000`  (LONG)
- **In market**: `True`
- **Deadband**: threshold=`0.2`, mode=`soft`

## Live performance

- **Signals recorded**: 119
- **Trading days observed**: 136 (since 2026-05-27)
- **Cumulative return**: `-0.94%`
- **Annualised return**: `-1.74%`
- **Annualised volatility**: `1.09%`
- **Sharpe ratio**: `-1.61`
- **Sortino ratio**: `-2.14`
- **Max drawdown**: `-1.54%`
- **Calmar**: `-1.13`
- **Win rate (non-flat days)**: `31.5%`
- **Best day**: `+0.2917%`
- **Worst day**: `-0.1943%`
- **In-market fraction**: `89.7%`

## Active factor set

`bitcoin_momentum`, `copper_momentum`, `dxy_momentum`, `gold_momentum`, `rate_diff_level`, `vix_change`

## Track-record chart

![Live track](track.png)

## Files

- `signals/history.csv` — append-only signal log
- `signals/latest.json` — latest signal in pretty form
- `signals/paper_pnl.csv` — realised daily PnL series
- `signals/stats.json` — machine-readable performance metrics
- `signals/track.png` — live equity / drawdown / position chart

---

_Paper-trading only. Uses `CNY=X` (in-shore) as a proxy for SGX UC futures; real-life UC PnL will differ by the CNY/CNH basis._