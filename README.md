# QuantLab

**AI-assisted quantitative research with reproducible, evidence-first validation.**

QuantLab is a Python-based quantitative research and financial analysis platform
designed to turn market data and research ideas into testable, reproducible
evidence.

The project combines quantitative research, financial data validation,
deterministic backtesting, risk analysis, automated testing, and AI-assisted
engineering.

The central principle is:

> **AI can accelerate research and engineering. Verification determines
> whether the resulting financial evidence deserves trust.**

## What QuantLab Demonstrates

QuantLab brings together three connected areas of work:

### 1. Quantitative and Financial Research

- Financial market data loading and normalization
- Data validation and data-trust assessment
- Quantitative experiments
- Rules-based strategy research
- Deterministic backtesting
- Portfolio valuation and performance analysis
- Risk and trade statistics
- Benchmark comparison

### 2. AI-Assisted Reproducible Engineering

AI is used as an engineering and research aid rather than as an authority on
financial results.

Research workflows are built around:

- Explicit data and strategy contracts
- Deterministic execution
- Automated regression testing
- Validation before interpretation
- Reproducible artifacts
- Documented assumptions and limitations
- Human review

The workflow is:

**Define → Implement → Test → Validate → Reproduce → Review**

See [`ai/`](ai/) for the AI-assisted reproducibility approach.

### 3. Evidence-First Strategy Validation

QuantLab treats a backtest as an evidence-generation process rather than simply
a performance number.

Validation can include:

- Chronological development/holdout separation
- Out-of-sample evaluation
- Benchmark comparison
- Execution and cost assumptions
- Cost-stress analysis
- Exposure analysis
- Regime analysis
- Machine-readable evidence artifacts
- SHA-256 integrity checks
- Reproducibility manifests
- Explicit research limitations

## BTC #001 — Reproducible Strategy Validation

[`research/btc-001/`](research/btc-001/) contains a public research example
and a versioned correction to its original September 2026 benchmark comparison.

The study evaluates a frozen **BTC SMA20/SMA50 crossover** against passive
BTC buy-and-hold using chronological out-of-sample validation.

The OOS period runs from **2022-12-23 to 2026-07-09**.

### Corrected headline result

The original September comparison used a one-BTC benchmark position against
$100,000 initial capital. That was not a fully invested buy-and-hold benchmark
and was not directly comparable to the strategy portfolio.

The corrected comparison invests the same $100,000 initial capital in BTC at
the OOS boundary and recalculates both portfolios' metrics from their OOS-only
equity curves.

| Metric | SMA20/SMA50 | Fully invested BTC Buy & Hold |
|---|---:|---:|
| Total return | 42.13% | 272.92% |
| CAGR | 10.43% | 44.96% |
| Sharpe ratio | 0.6455 | 1.0250 |
| Maximum drawdown | -22.21% | -53.06% |
| Volatility | 17.81% | 46.89% |

The fully invested Buy & Hold benchmark enters at the 2022-12-23 OOS boundary close. The SMA20/SMA50 strategy starts the OOS period in cash and first enters long on 2022-12-26 under the one-bar execution convention. The portfolios therefore have different initial market exposure and capital deployment.

The SMA20/SMA50 portfolio holds a fixed one-BTC position when long and remains in cash when flat; it does not continuously deploy the full $100,000. It was invested on 744 of 1,295 OOS observations (57.45%) and flat on 551 (42.55%), completing 17 entry–exit cycles and ending flat. The fully invested benchmark instead holds approximately 5.95346 BTC. Lower historical volatility and drawdown therefore reflect different capital deployment and market exposure; they do not establish risk superiority at equal exposure or capital utilization.

The corrected evidence indicates that the SMA strategy had lower historical
volatility and maximum drawdown, but substantially lower cumulative return
and Sharpe ratio than fully invested BTC buy-and-hold.

**Interpretation: historical exposure and drawdown management, not demonstrated
return alpha or benchmark outperformance.**

The corrected calculations use 365 periods per year for BTC volatility and
Sharpe, and CAGR based on 365 days divided by actual elapsed calendar days.
The risk-free rate for Sharpe is zero.

### Correction and evidence

The dated correction, machine-readable comparison, equity curves and SHA-256
checksums are available in
[`research/btc-001/evidence/corrections/2026-12-06/`](research/btc-001/evidence/corrections/2026-12-06/).

The original September evidence is preserved as a historical record. Its
benchmark comparison and reported metrics are superseded by this correction.

**Data provenance limitation:** the local BTC dataset's structure and expected
endpoints were checked, but its upstream data provider has not been
independently authenticated.

This remains historical research, not investment advice. It does not establish
future performance, live execution performance, cross-asset robustness or
complete real-world trading costs.
## Reproducible Evidence

The BTC #001 evidence directory contains:

- OOS performance summaries
- Strategy and benchmark equity curves
- Exposure diagnostics
- Position events
- Regime summaries
- Regime episodes
- A research report
- A machine-readable manifest
- SHA-256 checksums

The evidence files are designed to make the reported result inspectable and
reproducible rather than dependent on a screenshot or a single performance
number.

## Current Research Infrastructure

QuantLab currently includes:

- Market data ingestion and normalization
- Data validation and trust checks
- Experiment configuration and execution
- Deterministic research workflows
- Rules-based backtesting
- Multi-symbol portfolio valuation
- Commission and slippage handling
- Long-only strategy constraints
- Next-bar execution semantics
- Portfolio returns, risk, and trade statistics
- Strategy and signal input contracts
- Chronological holdout validation
- Evidence-pack generation
- Automated regression and contract tests

The current test suite collects **190 tests**.

## Evidence Pack

QuantLab's first commercial research offer is a fixed-scope:

**Backtest Evidence Pack**

The objective is to provide a reproducible account of what a supplied
strategy and historical dataset actually demonstrate.

A typical pack can contain:

- Strategy specification
- Dataset and data-trust assessment
- Deterministic backtest results
- Benchmark comparison
- Performance and risk metrics
- Execution and cost assumptions
- Reproducibility information
- Machine-readable evidence
- Limitations and a research verdict
- Human review before client-facing use

The Evidence Pack is a **validation and research service, not investment
advice or a promise of future returns**.

See [`docs/BACKTEST_EVIDENCE_PACK_PILOT.md`](docs/BACKTEST_EVIDENCE_PACK_PILOT.md).

## Technology

- **Python 3.11**
- pandas
- NumPy
- pytest
- Ruff
- Black
- Jupyter
- Git
- Local AI development tooling

## Repository Structure

```text
QuantLab/
├── ai/
│   └── README.md
├── docs/
│   ├── ARCHITECTURE.md
│   ├── BACKTEST_EVIDENCE_PACK_PILOT.md
│   └── history/
├── research/
│   └── btc-001/
│       ├── methodology/
│       ├── results/
│       └── evidence/
├── scripts/
├── src/
│   └── quantlab/
│       ├── backtest/
│       ├── data/
│       ├── experiments/
│       ├── features/
│       ├── portfolio/
│       ├── reports/
│       ├── signals/
│       └── strategies/
├── tests/
├── pyproject.toml
├── pytest.ini
├── requirements-dev.txt
├── .gitignore
└── README.md
