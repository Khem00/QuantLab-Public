# BTC #001 — SMA20/SMA50 Strategy Validation

> **Correction published 2026-12-06:** The original September 2026 buy-and-hold
> comparison used a one-BTC position against $100,000 initial capital. It was
> not a fully invested benchmark. The corrected comparison and audit are
> published in [`evidence/corrections/2026-12-06/`](evidence/corrections/2026-12-06/).
> The original September evidence remains preserved as a historical record.

## Research question

Can a simple, frozen BTC SMA20/SMA50 trend-following rule provide useful
historical risk characteristics when evaluated out of sample?

The evaluation period is 2022-12-23 through 2026-07-09.

## Corrected verdict

**CAUTION — lower historical drawdown and volatility, but no return or Sharpe superiority over fully invested BTC buy-and-hold.**

| Metric | SMA20/SMA50 | Fully invested BTC Buy & Hold |
|---|---:|---:|
| Total return | 42.13% | 272.92% |
| CAGR | 10.43% | 44.96% |
| Sharpe ratio | 0.6455 | 1.0250 |
| Maximum drawdown | -22.21% | -53.06% |
| Volatility | 17.81% | 46.89% |

The fully invested Buy & Hold benchmark enters at the 2022-12-23 OOS boundary close. The SMA20/SMA50 strategy starts the OOS period in cash and first enters long on 2022-12-26 under the one-bar execution convention. The portfolios therefore have different initial market exposure and capital deployment.

### SMA capital allocation and market exposure

The SMA20/SMA50 strategy uses the original QuantLab backtest engine's fixed position-size convention: one BTC when a long position is held, and cash when the strategy is flat. It does not continuously invest the full $100,000 initial capital.

During the 1,295-observation out-of-sample period (23 December 2022 – 9 July 2026), the strategy was invested on 744 observations (57.45%) and flat on 551 observations (42.55%). It completed 17 entry–exit cycles and ended the evaluation period flat.

The corrected Buy & Hold benchmark instead invests the full $100,000 in approximately 5.95346 fractional BTC at the OOS starting close and remains invested throughout the evaluation period.

Both portfolios therefore share the same initial equity and evaluation dates, but they do not have equivalent capital deployment or market exposure. The SMA strategy's lower historical volatility and maximum drawdown must be interpreted in the context of its fixed one-BTC position and intermittent exposure. This comparison does not establish risk superiority at equal exposure or equal capital utilization.

Both portfolios start with $100,000 initial equity. The corrected
benchmark deploys the full initial capital in fractional BTC at the OOS
boundary close, while the SMA strategy follows its fixed one-BTC position
convention. Metrics are calculated from OOS-only equity curves.

The corrected annualization uses 365 periods per year for daily volatility
and Sharpe, with a zero risk-free rate. CAGR uses 365 divided by actual
elapsed calendar days.

## Validation design

- Dataset: `BTC_history.csv`
- Development observations: 3,019
- Development end: 2022-12-22
- OOS observations: 1,295
- OOS period: 2022-12-23 to 2026-07-09
- Development fraction: 70%
- Warm-up: 50 bars
- Strategy: frozen SMA20/SMA50 crossover
- Benchmark: fully invested BTC buy-and-hold at the OOS boundary
- Initial capital: $100,000 for both portfolios

## Interpretation

The strategy reduced historical volatility and maximum drawdown relative to
fully invested BTC buy-and-hold, but materially lagged its cumulative return
and Sharpe ratio. This is evidence of a different historical exposure and
risk profile, not demonstrated return alpha.

## Evidence

The corrected, versioned audit is in
[`evidence/corrections/2026-12-06/`](evidence/corrections/2026-12-06/).

It includes the corrected audit report, machine-readable comparison, both
OOS equity curves and SHA-256 checksums.

The original September evidence pack remains preserved. Its original
benchmark comparison is superseded by the dated correction.

## Research documents

- [Methodology](methodology/strategy_and_validation.md)
- [OOS validation](results/oos_validation.md)
- [Cost stress analysis](results/cost_stress.md)
- [Regime analysis](results/regime_analysis.md)
- [Exposure analysis](results/exposure_analysis.md)

## Limitations

The local BTC dataset's structure and expected endpoints were checked, but
the upstream data provider has not been independently authenticated.
The SMA OOS curve was rerun separately using the available local data and the same QuantLab strategy and backtest implementation. It reproduced exactly. This is a reproducibility check, not validation by an independently implemented engine, and it does not authenticate the upstream data source.

The corrected benchmark assumes fractional BTC and entry at the OOS boundary
close. It excludes fees, slippage, spread, funding, custody and tax. This is
historical research, not investment advice, and does not establish future
performance, live execution performance or cross-asset robustness.
