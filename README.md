# Crypto Quantitative Research & Backtesting

> Python-based quantitative research experiments for learning market-data pipelines, signal processing, state machines and performance evaluation. Not a production trading system.

## Project overview | 项目简介

本项目记录从历史行情采集、双均线策略、绩效分析到事件驱动回测的学习与实践。重点是数据处理和软件实现，不承诺投资收益。

| Directory | Contents |
| --- | --- |
| `4.1/` | Dual moving average crossover experiment |
| `4.4/` | Real-time signal monitoring experiment |
| `4.7/` | Strategy performance evaluation and visualization |
| `4.16/` | WebSocket and demo API experiments (not required for backtesting) |
| `4.17/` | Historical market data ingestion and state-machine backtest |

## Architecture | 系统流程

```mermaid
flowchart LR
  A[Market data REST API] --> B[Pagination and cleaning]
  B --> C[OHLCV CSV]
  C --> D[Signal rules]
  D --> E[Position state machine]
  E --> F[Trade ledger and metrics]
```

## Quick start | 快速开始

Python 3.9+ is recommended. Install dependencies in a virtual environment.

```bash
python -m venv .venv
# macOS / Linux
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
cd 4.17
python get_history_data.py
python backtest_engine.py
```

The downloader requires network access to the public market data API and creates a local CSV. The backtest reads that CSV; it does not submit orders. Older experiments may require adapting proxy settings to the local network.

## Technical features | 技术要点

- Paginated REST data acquisition, timestamp sorting and CSV serialization.
- Rolling moving-average signals; prior-period signal alignment in the dual-MA return calculation.
- Position-state logic, simplified fee/slippage modeling and trade logging.
- Cumulative returns, annualized return, drawdown and Sharpe ratio in the dual-MA experiment.
- Historical learning scripts retained for traceability.

## Scope and limitations | 局限性

- These are research prototypes; historical performance is not evidence of future returns.
- OHLC bars do not specify intrabar price ordering. The state-machine backtest uses simplified stop execution, which can bias results.
- Network retries, input validation, modularization, and automated tests remain improvement areas.
- No independently verified performance results or production deployment are claimed.
- Live/demo execution is not necessary for portfolio evaluation. Do not commit credentials; order-related scripts default to disabled without explicit configuration.

## Security

Use local environment variables for credentials; never commit secrets or private datasets. See [SECURITY.md](SECURITY.md).

## Roadmap

- [ ] Separate reusable data, strategy, execution-simulation and reporting modules
- [ ] Add deterministic synthetic OHLCV test fixtures
- [ ] Specify conservative intrabar fill assumptions
- [ ] Add reproducible offline tests and benchmark plots
