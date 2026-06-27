# Multi-Asset Trading System Architecture

Public architecture map for a modular algorithmic trading stack connecting MetaTrader execution, Python-based research, machine-learning experimentation, signal orchestration, risk policy, portfolio monitoring, and operator-facing dashboards.

> **Status:** Portfolio / architecture repository  
> **Access:** Publicly viewable, proprietary system design  
> **Scope:** Architecture, responsibilities, data flow, integration boundaries, and public documentation. Private production code, datasets, broker credentials, model artifacts, and execution secrets are intentionally excluded.

---

## Purpose

This repository documents how the public portfolio repositories connect into a single research-to-execution workflow. The goal is to show the engineering structure of the trading system without exposing proprietary strategy logic or sensitive deployment details.

The system is designed around separation of responsibility:

- research is separated from execution;
- signal generation is separated from policy and risk decisions;
- execution agents are separated from monitoring dashboards;
- private data, model artifacts, broker configuration, and live credentials are excluded from public repositories.

---

## Repository Map

| Repository | Layer | Responsibility |
|---|---|---|
| [SMC-Pro-for-MetaTrader](https://github.com/smcalgotrading/SMC-Pro-for-MetaTrader) | MetaTrader analysis and execution | SMC-style chart analysis, timing filters, operator panels, and configurable MetaTrader workflows. |
| [SignalFileTrader-PRO-for-MetaTrader](https://github.com/smcalgotrading/SignalFileTrader-PRO-for-MetaTrader) | Execution bridge | CSV-driven MT4 execution agent, PM command handling, risk controls, and runtime feedback. |
| [quant-research-workstation](https://github.com/smcalgotrading/quant-research-workstation) | Offline research | Setup discovery, feature engineering, ML experiments, time-aware validation, and forward testing. |
| [hybrid-setup-comparison-dashboard](https://github.com/smcalgotrading/hybrid-setup-comparison-dashboard) | Research decision review | Rule-based + ML setup comparison, hybrid scoring, gating, backtest review, and debug inspection. |
| [Currency-Strength-Position-Management-Dashboard](https://github.com/smcalgotrading/Currency-Strength-Position-Management-Dashboard) | Operational monitoring | Currency strength, ATR context, Top Picks, PM routing, Telegram alerts, and bridge-state tracking. |

---

## High-Level Flow

```text
Market Data / CSV Exports
        |
        v
Python Research Workstation
        |
        +--> Feature Engineering
        +--> Setup Discovery
        +--> ML Experiments
        +--> Forward Testing
        |
        v
Hybrid Setup Comparison Dashboard
        |
        +--> Rule-Based Setup Match
        +--> ML Forecast / Classification
        +--> Confidence Gates
        +--> Backtest Review
        |
        v
Signal / Policy Output Files
        |
        v
SignalFileTrader PRO for MetaTrader
        |
        +--> Signal Ingestion
        +--> Risk Validation
        +--> Order Handling
        +--> Position Snapshot Export
        |
        v
Currency Strength & Position Management Dashboard
        |
        +--> Exposure Review
        +--> PM Commands
        +--> Runtime Monitoring
        +--> Telegram Notifications
```

---

## Core Design Layers

### 1. Research Layer

Responsible for offline experimentation, feature engineering, setup discovery, model training, validation, and forward testing. This layer does not place live orders and does not require broker credentials.

### 2. Decision Review Layer

Responsible for comparing rule-based setup logic with machine-learning outputs, backtest summaries, confidence gates, and debug decision tables. This layer is used to inspect why a setup was accepted, rejected, or downgraded.

### 3. Signal / Policy Layer

Responsible for converting research or dashboard output into structured signal records and management commands. The public repositories describe the workflow but do not expose private production schemas or proprietary decision rules in full.

### 4. Execution Layer

Responsible for terminal-side order handling through MetaTrader. Execution logic is isolated from research code so that signals, risk rules, and broker-side actions can be tested and monitored separately.

### 5. Monitoring and Position Management Layer

Responsible for currency-strength views, ATR context, Top Picks, PM commands, execution-bridge tracking, logs, and notification workflows.

---

## Public / Private Boundary

Public repositories may include:

- architecture documentation;
- screenshots;
- workflow descriptions;
- non-sensitive sample outputs;
- high-level integration notes;
- selected portfolio documentation.

Private material intentionally excluded:

- broker logins and account identifiers;
- Telegram bot tokens and chat IDs;
- private datasets;
- production model artifacts;
- proprietary strategy parameters;
- compiled binaries and paid distribution packages;
- live deployment configuration.

---

## Author

Maintained by **Hamid Haddadian**  
GitHub: [@smcalgotrading](https://github.com/smcalgotrading)
