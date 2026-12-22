# UC Paper-Trading Live Track

_Last update_: `2026-12-22 03:15 UTC`

## Latest signal

- **As-of close**: `2026-12-21 00:00:00` (close = `6.7052`)
- **Effective trading day**: `2026-12-22 00:00:00`
- **Composite signal**: `+0.6035`
- **Target position**: `+0.5044`  (LONG)
- **In market**: `True`
- **Deadband**: threshold=`0.2`, mode=`soft`

## Live performance

- **Signals recorded**: 132
- **Trading days observed**: 149 (since 2026-05-27)
- **Cumulative return**: `-0.29%`
- **Annualised return**: `-0.49%`
- **Annualised volatility**: `1.19%`
- **Sharpe ratio**: `-0.41`
- **Sortino ratio**: `-0.62`
- **Max drawdown**: `-1.54%`
- **Calmar**: `-0.32`
- **Win rate (non-flat days)**: `32.8%`
- **Best day**: `+0.3339%`
- **Worst day**: `-0.1943%`
- **In-market fraction**: `90.6%`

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