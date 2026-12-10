# OOS Validation — Corrected 2026-12-06

## Correction notice

This page supersedes the original September 2026 headline benchmark comparison.
The original benchmark held one BTC unit against $100,000 initial capital;
it did not represent a fully invested $100,000 buy-and-hold portfolio.

The original September evidence files are preserved unchanged. The corrected
audit and machine-readable evidence are in
[`../evidence/corrections/2026-12-06/`](../evidence/corrections/2026-12-06/).

## Corrected result

**CAUTION — lower historical drawdown and volatility, but no return or Sharpe superiority over fully invested BTC buy-and-hold.**

| Metric | SMA20/SMA50 | Fully invested BTC Buy & Hold |
|---|---:|---:|
| Total return | 42.13% | 272.92% |
| CAGR | 10.43% | 44.96% |
| Sharpe ratio | 0.6455 | 1.0250 |
| Maximum drawdown | -22.21% | -53.06% |
| Volatility | 17.81% | 46.89% |
| Final equity | $142,131.91 | $372,924.89 |

## Evaluation and methodology

- OOS period: 2022-12-23 through 2026-07-09
- OOS equity observations: 1,295 per portfolio
- Daily return observations: 1,294
- Initial capital: $100,000 per portfolio
- Fully invested benchmark: fractional BTC purchased at the OOS boundary close
- Volatility: sample standard deviation of daily returns multiplied by sqrt(365)
- Sharpe: mean daily return divided by sample standard deviation, multiplied by sqrt(365); risk-free rate = 0
- CAGR: annualized using 365 days divided by actual elapsed calendar days
- Maximum drawdown: calculated from each OOS equity curve

The fully invested Buy & Hold benchmark enters at the 2022-12-23 OOS boundary close. The SMA20/SMA50 strategy starts the OOS period in cash and first enters long on 2022-12-26 under the one-bar execution convention. The portfolios therefore have different initial market exposure and capital deployment.

## Interpretation

The SMA strategy returned 42.13%, compared with 272.92% for fully invested
buy-and-hold. It had lower historical volatility and maximum drawdown, but
also a lower Sharpe ratio. The evidence supports a historical exposure and
drawdown-management interpretation, not superior return generation.

## Reproducibility

The correction directory contains the corrected comparison JSON, both equity
curves, audit report and SHA-256 checksums.

The SMA OOS curve was rerun separately using the available local dataset and the same QuantLab strategy and backtest implementation. It reproduced exactly. This is a reproducibility check, not validation by an independently implemented engine, and it does not authenticate the upstream BTC data provider.

## Limitations

The local BTC dataset's structure and expected endpoints were checked, but
its upstream provider has not been independently authenticated. The benchmark
assumes fractional BTC and entry at the OOS boundary close. Fees, slippage,
spread, funding, custody and tax are excluded. This historical result does
not establish future or live performance, cross-asset robustness or
investment suitability.
