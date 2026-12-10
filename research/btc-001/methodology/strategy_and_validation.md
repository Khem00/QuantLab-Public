# Strategy and Validation Methodology

## Strategy

BTC daily SMA20/SMA50 crossover:

- Long when SMA20 > SMA50
- Flat when SMA20 < SMA50
- Fast period: 20 days
- Slow period: 50 days
- Parameters frozen before OOS evaluation

No parameter optimization was performed after observing OOS results.

## Strategy backtest assumptions

- Initial capital: $100,000
- Original engine position size: 1 BTC unit when `position_size=1.0`
- Base commission: $0
- Base slippage: 0
- Signal execution follows QuantLab's one-bar execution convention

**Sizing clarification:** `position_size=1.0` represents one BTC unit in the
underlying backtest model. It does not mean 100% of the $100,000 portfolio
capital was invested. The original September benchmark comparison therefore
did not compare like-for-like fully invested portfolios.

## Chronological validation

The dataset was divided chronologically:

- Development: 3,019 observations
- Development end: 2022-12-22
- OOS: 1,295 observations
- OOS start: 2022-12-23
- OOS end: 2026-07-09
- Development fraction: 70%
- Warm-up: 50 bars

Warm-up observations are retained for indicator context. Pre-OOS signals are
neutralized and the OOS strategy portfolio starts fresh at the evaluation
boundary.

The fully invested Buy & Hold benchmark enters at the 2022-12-23 OOS boundary close. The SMA20/SMA50 strategy starts the OOS period in cash and first enters long on 2022-12-26 under the one-bar execution convention. The portfolios therefore have different initial market exposure and capital deployment.

## Benchmark

The corrected Buy & Hold benchmark starts with the same $100,000 initial
capital as the strategy portfolio and purchases fractional BTC at the
first OOS boundary close. It is held through the end of the OOS period.

## Corrected benchmark and metric methodology

Metrics are recalculated from the OOS-only equity curves for both portfolios:

- Total return: final equity divided by initial equity, less one
- CAGR: annualized using 365 days divided by actual elapsed calendar days
- Volatility: sample standard deviation of daily returns multiplied by sqrt(365)
- Sharpe: mean daily return divided by sample standard deviation, multiplied
  by sqrt(365), with a zero risk-free rate
- Maximum drawdown: minimum equity drawdown from the running peak

This BTC-specific annualization does not change QuantLab's generic engine
annualization defaults.

## Evidence chain

The original September evidence is retained as a historical record.
The corrected comparison, audit report, equity curves and SHA-256 checksums
are in `evidence/corrections/2026-12-06/`.

## Limitations

The local BTC dataset's structure and expected endpoints were checked, but
the upstream data provider has not been independently authenticated. The SMA OOS curve was rerun separately using the available local data and the same QuantLab strategy and backtest implementation. It reproduced exactly. This is a reproducibility check, not validation by an independently implemented engine, and it does not authenticate the upstream data source.

The corrected benchmark assumes fractional BTC and entry at the OOS boundary
close. Fees, slippage, spread, funding, custody and tax are excluded. The
evidence is historical only and does not establish future performance, live
execution performance, cross-asset robustness or investment suitability.

## SMA capital allocation and benchmark comparability

The SMA20/SMA50 OOS portfolio uses the engine's fixed one-BTC position-size convention: it holds one BTC when long and remains in cash when flat. It does not continuously deploy the full initial capital.

The corrected Buy & Hold benchmark is fully invested from the OOS starting close, holding approximately 5.95346 fractional BTC against the same $100,000 initial equity. The two portfolios therefore have different capital deployment and market exposure. Their historical return, volatility, Sharpe ratio, and drawdown figures should be interpreted as a comparison of these implemented portfolios, not as an equal-exposure or equal-capital-utilization experiment.

The SMA strategy was invested on 744 of 1,295 OOS observations (57.45%), flat on 551 observations (42.55%), completed 17 entry–exit cycles, and ended the OOS period flat.
