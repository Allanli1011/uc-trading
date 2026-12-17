# UC Paper-Trading Live Track

_Last update_: `2026-12-17 02:13 UTC`

## Latest signal

- **As-of close**: `2026-12-16 00:00:00` (close = `6.7004`)
- **Effective trading day**: `2026-12-17 00:00:00`
- **Composite signal**: `+1.2757`
- **Target position**: `+1.0000`  (LONG)
- **In market**: `True`
- **Deadband**: threshold=`0.2`, mode=`soft`

## Live performance

- **Signals recorded**: 129
- **Trading days observed**: 146 (since 2026-05-27)
- **Cumulative return**: `-0.39%`
- **Annualised return**: `-0.67%`
- **Annualised volatility**: `1.18%`
- **Sharpe ratio**: `-0.57`
- **Sortino ratio**: `-0.84`
- **Max drawdown**: `-1.54%`
- **Calmar**: `-0.44`
- **Win rate (non-flat days)**: `32.8%`
- **Best day**: `+0.3339%`
- **Worst day**: `-0.1943%`
- **In-market fraction**: `90.4%`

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