# UC Paper-Trading Live Track

_Last update_: `2026-12-18 01:23 UTC`

## Latest signal

- **As-of close**: `2026-12-17 00:00:00` (close = `6.7110`)
- **Effective trading day**: `2026-12-18 00:00:00`
- **Composite signal**: `+0.7110`
- **Target position**: `+0.6388`  (LONG)
- **In market**: `True`
- **Deadband**: threshold=`0.2`, mode=`soft`

## Live performance

- **Signals recorded**: 130
- **Trading days observed**: 147 (since 2026-05-27)
- **Cumulative return**: `-0.23%`
- **Annualised return**: `-0.40%`
- **Annualised volatility**: `1.19%`
- **Sharpe ratio**: `-0.33`
- **Sortino ratio**: `-0.49`
- **Max drawdown**: `-1.54%`
- **Calmar**: `-0.26`
- **Win rate (non-flat days)**: `33.3%`
- **Best day**: `+0.3339%`
- **Worst day**: `-0.1943%`
- **In-market fraction**: `90.5%`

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