# QuantLab BTC #001 — Corrected OOS Audit

**Audit ID:** BTC-001-CORRECTED-OOS-2026-12-06

## Scope and execution convention

- OOS period: 2022-12-23 through 2026-07-09
- Initial capital: $100,000.00
- Benchmark entry: 2022-12-23 BTC close at $16,796.95312500
- Benchmark exit: 2026-07-09 BTC close at $62,640.01953125
- BTC quantity: 5.953460681578 (fractional units)
- Fees and slippage: zero
- Both equity curves use the same OOS dates.
- CAGR uses actual elapsed calendar days; volatility and Sharpe use 365 periods/year.
- Sharpe assumes a zero risk-free rate.

**OOS entry timing and exposure comparability**

The fully invested Buy & Hold benchmark enters at the 2022-12-23 OOS boundary close, deploying the full initial capital of $100,000. The SMA20/SMA50 strategy begins the OOS period in cash and enters its first long position on 2022-12-26, following the strategy's signal and one-bar execution convention. Consequently, the two approaches have different initial market exposure and capital deployment. This is an intentional difference between the fully invested benchmark and the rules-based strategy, and should be considered when interpreting their relative performance.

## Corrected comparison

| Metric | SMA20/SMA50 | Fully invested Buy & Hold |
|---|---:|---:|
| Total return | 42.131914% | 272.924893% |
| CAGR | 10.425631% | 44.956558% |
| Annualized volatility (√365) | 17.810019% | 46.890095% |
| Sharpe (√365, RF=0) | 0.645536 | 1.024988 |
| Maximum drawdown | -22.212482% | -53.059983% |

## Why the legacy benchmark was misleading

The original validation passed `position_size=1.0` to an engine where position size represents a fixed asset quantity. This purchased one BTC, not a BTC position funded with the full $100,000. The original summary also read metrics from the full engine equity curve, including warm-up observations, rather than recalculating them from the saved OOS-only curve.

The original September artifacts are retained and not overwritten.

## Limitations

- The audit checks the local source file for duplicate dates, valid positive closes, and expected OOS endpoints. It does not independently authenticate the upstream provider.
- The SMA OOS curve is reused from the original run, not independently rerun here.
- No fees, slippage, spread, funding, custody costs, or taxes are modeled.
- The benchmark permits fractional BTC and assumes execution at the OOS boundary close.

## Inputs

- `BTC_history.csv` SHA-256: `2654bd2c015657927cb8b3422f6839c7e79c6040269ec0217b64ddd3bc2110c5`
- `sma_cross_oos_equity_curve.csv` SHA-256: `dcc0739f7c325c5516f8391650feef65c7c8f005db824fc4c1ce5e10e8d2758d`

## Independent SMA curve reproduction — subsequent verification

After this audit was generated, the SMA OOS validation was independently
rerun against the available local dataset using a separate output directory.
The rerun produced 1,295 OOS observations and matched the original SMA OOS
equity curve row by row. Both files had the same SHA-256:

`dcc0739f7c325c5516f8391650feef65c7c8f005db824fc4c1ce5e10e8d2758d`

This is a separate reproduction check, not a rerun performed by the corrected
audit script. It confirms reproducibility against the available local inputs;
it does not authenticate the upstream BTC data provider.
