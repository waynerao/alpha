# AlphaFlow — Project Specification

## 1. Vision

AlphaFlow is a Python 3.12 research-to-production framework for quantitative alpha generation across APAC equity markets (Hong Kong, China, Japan, Singapore, Australia, etc.). It samples high-frequency L2 order book data (top 5 levels) and lower-frequency signals into configurable time-based grid snapshots. It features an ML Ensemble tournament, a 5-session VWAP backtester, and a production engine with state warm-up capabilities.

The production output is a trade signal: a float from **-1** (strong sell) to **+1** (strong buy).

---

## 2. Technical Stack

| Layer | Choice |
|---|---|
| Language | Python 3.12 (strict) |
| Configuration | `tomllib` (TOML `.toml` files) |
| Core libraries | pandas, numpy, scikit-learn, xgboost, lightgbm, joblib, plotly |
| Data layer | `desktool` (local internal library, returns DataFrames) |
| Historical data | Adjusted OHLCV + L2 order book (top 5 bid/ask) |
| Real-time data | KDB+ subscription via `desktool` streaming DataFrames |
| Logging | Python `logging` module |
| Testing | pytest |

---

## 3. Configuration & Data Schema

All configuration and universe files reside in `alphaflow/config/` for package-level portability.

### A. Core Environment (`config.toml`)

```toml
[PATHS]
universe = "config/universe.csv"
alpha_config = "config/alpha.toml"
return_config = "config/return.toml"
model_dir = "../models/"

[SAMPLING]
frequency = "1min"
fill_method = "ffill"

[VWAP_SESSIONS]
session_1 = "09:30-11:30"
session_2 = "13:00-15:00"
session_3 = "09:30-15:00"
session_4 = "09:30-10:30"
session_5 = "14:00-15:00"

[PRODUCTION]
warmup_lookback = "1h"
heartbeat_interval = "30s"
alert_email = "user@example.com"

[OUTPUT]
backtest_dir = "output/backtest/"
report_dir = "output/reports/"
```

### B. Alpha Definitions (`alpha.toml`)

Individual sections per signal. Logic is code-driven (no formula field — formulas are discovered through research). Trading hours defined per alpha.

```toml
[ob_imbalance]
type = "orderbook"
data_fields = "bid_price_1,bid_size_1,ask_price_1,ask_size_1,...,bid_price_5,bid_size_5,ask_price_5,ask_size_5"
trading_hours = "09:30-16:00"
params = { depth = 5, decay = 0.95 }

[spread_mean_revert]
type = "orderbook"
data_fields = "bid_price_1,ask_price_1"
trading_hours = "09:30-16:00"
params = { window = 20, threshold = 2.0 }
```

### C. Return Definitions (`return.toml`)

Prediction targets mapped to VWAP sessions.

```toml
[target_next_day]
type = "vwap"
session_id = 1
lag_days = 1

[target_intraday]
type = "close"
session_id = 3
lag_days = 0
```

### D. Universe (`universe.csv`)

| ric | market | orderbook | rebalance | northbound |
|---|---|---|---|---|
| 0005.HK | HK | 1 | 1 | 0 |
| 600519.SS | CN | 1 | 0 | 1 |
| 7203.T | JP | 1 | 1 | 0 |

Boolean columns act as flags — each alpha type filters RICs by its matching column. Hundreds of RICs per country.

---

## 4. Core Modules

### A. Configuration & Utils (`alphaflow.config`)

**`config_helper.py`** — Robust parser that:
- Validates the 3-config setup (`config.toml`, `alpha.toml`, `return.toml`).
- Maps `session_id` to `VWAP_SESSIONS` time ranges.
- Resolves relative paths against the package root.

### B. Data & Snapshot Layer (`alphaflow.data`)

**`universe.py`** — Universe Loader:
- Reads `universe.csv` and dynamically filters RICs by boolean flags.
- Groups RICs by market for session-aware processing.

**`sampler.py`** — Grid Sampler:
- Discretizes `desktool` data into time-based grid snapshots at configured frequency.
- Forward-fills (FFILL) to carry state across missing intervals.
- Handles L2 order book (top 5 levels) and lower-frequency signals uniformly.

### C. Research & ML Ensemble (`alphaflow.research`)

**`features.py`** — Feature Engineering:
- Transforms raw data into alpha features (e.g., order book imbalance, spread stats, rolling aggregations).
- Features are the building blocks that form alphas.

**`ensemble.py`** — ML Tournament:
- Models: XGBoost, LightGBM, Random Forest, Ridge Regression, ElasticNet, SVR.
- Cross-validation: User picks Date-Splits or Rolling Windows.
- Runs periodically (manually triggered) to find/refresh the champion model.
- Ensemble engine merges predictions from top-N models.
- Outputs Plotly HTML performance report: Sharpe, IR, Hit Rate, turnover.

### D. Backtest & VWAP Labeler (`alphaflow.backtest`)

**`labeler.py`** — VWAP Return Labeler:
- Calculates return labels using the 5 user-defined VWAP windows.
- All sessions are intraday (single trading day).

**`engine.py`** — Vectorized Backtest Engine:
- Portfolio-level PnL and metrics from alpha signals.
- No slippage for V1 (simple and clean).
- Results saved to CSV.

### E. Production Engine (`alphaflow.production`)

**`state.py`** — State Warm-up:
- On boot, fetches 1 hour of historical data from `desktool`.
- Populates rolling feature windows (e.g., 20-min moving averages) before live processing begins.

**`generator.py`** — Live Signal Generator:
- Consumes real-time KDB+ stream via `desktool`.
- Applies champion model to produce alpha signal (-1 to +1).
- Pushes signals to an output queue.
- Manual start (not daemon/cron).

**Heartbeat Monitor:**
- Monitors KDB+ latency and stream health at configured interval.
- On failure: log warning + send email alert.

### F. Utils (`alphaflow.utils`)

- Logging setup (Python `logging`).
- General helper functions.

---

## 5. Directory Structure

```
alphaflow/
├── alphaflow/
│   ├── __init__.py
│   ├── config/
│   │   ├── __init__.py
│   │   ├── config_helper.py
│   │   ├── config.toml
│   │   ├── alpha.toml
│   │   ├── return.toml
│   │   └── universe.csv
│   ├── data/
│   │   ├── __init__.py
│   │   ├── sampler.py
│   │   └── universe.py
│   ├── research/
│   │   ├── __init__.py
│   │   ├── ensemble.py
│   │   └── features.py
│   ├── backtest/
│   │   ├── __init__.py
│   │   ├── engine.py
│   │   └── labeler.py
│   ├── production/
│   │   ├── __init__.py
│   │   ├── generator.py
│   │   └── state.py
│   └── utils/
│       ├── __init__.py
│       └── logger.py
├── models/                  # Production .pkl files
├── output/
│   ├── backtest/            # Backtest CSV results
│   └── reports/             # Plotly HTML reports
├── tests/
│   ├── __init__.py
│   ├── test_config.py
│   ├── test_sampler.py
│   ├── test_universe.py
│   ├── test_features.py
│   ├── test_ensemble.py
│   ├── test_engine.py
│   ├── test_labeler.py
│   └── test_production.py
├── main.py                  # Entry point
├── pyproject.toml           # Python 3.12 dependencies
├── alphaflow.md             # This spec
└── PLAN.md                  # Implementation progress tracker
```

---

## 6. Data Flow

```
desktool (historical/live)
    │
    ▼
Grid Sampler (time-based snapshots, FFILL)
    │
    ▼
Feature Engineering (raw → alpha features)
    │
    ├──► ML Tournament (research, manual rerun)
    │        │
    │        ▼
    │    Champion Model (.pkl)
    │
    ├──► VWAP Labeler (5-session returns)
    │        │
    │        ▼
    │    Backtest Engine → CSV results + HTML report
    │
    └──► Production Generator (live)
             │ warm-up (1h history)
             │ heartbeat monitor
             ▼
         Alpha Signal (-1 to +1) → Output Queue
```

---

## 7. Key Design Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Order book depth | Top 5 levels | Balance between signal richness and data volume |
| Snapshot grid | Time-based only | Simpler, deterministic alignment across instruments |
| Alpha formulas | Code-driven, no config DSL | Discovered through research, not predefined |
| Slippage | None (V1) | Keep backtest simple; add in V2 |
| Production output | Signal to queue (not orders) | Decoupled from execution layer |
| Model versioning | Stable single version | No complex version management for V1 |
| Markets | APAC (HK, CN, JP, SG, AU) | Primary focus, extensible to others |
| Alert mechanism | Log warning + email | Lightweight, sufficient for manual-start production |
