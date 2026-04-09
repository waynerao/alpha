# AlphaFlow — Implementation Plan

> Reference spec: `alphaflow.md`
> Created: 2026-03-19

---

## Implementation Phases

```
Phase 1: Project Foundation        ← no dependencies
Phase 2: Configuration Layer       ← depends on Phase 1
Phase 3: Data Layer                ← depends on Phase 2
Phase 4: Research & Features       ← depends on Phase 3
Phase 5: Backtest                  ← depends on Phase 3, 4
Phase 6: Production                ← depends on Phase 3, 4
Phase 7: Integration & main.py     ← depends on all above
```

---

## Phase 1: Project Foundation

### 1.1 Directory & Packaging
- [ ] Create full directory tree (all `__init__.py` files, `models/`, `output/backtest/`, `output/reports/`)
- [ ] Write `pyproject.toml` with dependencies:
  - `pandas`, `numpy`, `scikit-learn`, `xgboost`, `lightgbm`, `joblib`, `plotly`
  - Dev: `pytest`, `pytest-cov`
  - Python `>=3.12`
- [ ] Verify `desktool` is importable from the local environment (no pip install)

### 1.2 Logging (`alphaflow/utils/logger.py`)
- [ ] `setup_logger(name, level)` → returns a configured `logging.Logger`
- [ ] Console handler (StreamHandler) + rotating file handler
- [ ] Format: `%(asctime)s | %(name)s | %(levelname)s | %(message)s`
- [ ] Module-level usage: `logger = setup_logger(__name__)`

### Tests
- [ ] `test_logger.py`: logger creates output, file rotation works

---

## Phase 2: Configuration Layer

### 2.1 Config Files
- [ ] Write `config.toml` with sections: `[PATHS]`, `[SAMPLING]`, `[VWAP_SESSIONS]`, `[PRODUCTION]`, `[OUTPUT]`
- [ ] Write `alpha.toml` with 2-3 example alpha sections (e.g., `[ob_imbalance]`, `[spread_mean_revert]`)
- [ ] Write `return.toml` with 2 example targets
- [ ] Write `universe.csv` with sample RICs across HK, CN, JP, SG, AU

### 2.2 Config Helper (`alphaflow/config/config_helper.py`)

**Design:**

```
class AlphaFlowConfig:
    def __init__(self, config_dir: str = None)

    # Loaded state
    self.main: dict               # config.toml
    self.alpha: dict              # alpha.toml
    self.returns: dict            # return.toml
    self.universe: pd.DataFrame   # universe.csv

    # Parsed properties
    @property sampling_freq -> str
    @property fill_method -> str
    @property vwap_sessions -> dict[int, tuple[time, time]]
    @property model_dir -> Path

    # Methods
    def get_alpha_config(name: str) -> dict
    def get_return_config(name: str) -> dict
    def get_rics_for_alpha_type(alpha_type: str) -> list[str]
    def get_session_times(session_id: int) -> tuple[time, time]
    def validate() -> None  # raises on invalid config
```

**Validation rules:**
- All 3 config files + universe.csv must exist
- `session_id` in `return.toml` must reference a valid `[VWAP_SESSIONS]` key
- Alpha `type` in `alpha.toml` must match a boolean column in `universe.csv`
- `frequency` must be a valid pandas offset alias (e.g., `1min`, `30s`, `10s`)
- `trading_hours` in `alpha.toml` must be parseable as `HH:MM-HH:MM`

**Edge cases:**
- Config paths are relative to the `config/` directory, not CWD
- Empty universe after filtering (warn, don't crash)
- Duplicate section names in `.toml` files (tomllib natively raises `TOMLDecodeError`)

### Tests
- [ ] `test_config.py`: valid config loads, missing file raises, bad session_id raises, type-column mismatch raises, frequency validation, path resolution

---

## Phase 3: Data Layer

### 3.1 Universe Loader (`alphaflow/data/universe.py`)

**Design:**

```
class UniverseLoader:
    def __init__(self, config: AlphaFlowConfig)

    def get_rics(alpha_type: str) -> list[str]
        # Filter universe.csv where the alpha_type column == 1

    def get_rics_by_market(alpha_type: str) -> dict[str, list[str]]
        # Group filtered RICs by 'market' column
        # e.g., {"HK": ["0005.HK", ...], "CN": ["600519.SS", ...]}

    def get_all_rics() -> list[str]
```

### 3.2 Grid Sampler (`alphaflow/data/sampler.py`)

This is the most technically challenging module. Key concerns:

**A. Market-Aware Trading Hours**

APAC markets have different sessions and lunch breaks:

| Market | Morning | Afternoon | Lunch Break |
|--------|---------|-----------|-------------|
| HK     | 09:30-12:00 | 13:00-16:00 | Yes |
| CN     | 09:30-11:30 | 13:00-15:00 | Yes |
| JP     | 09:00-11:30 | 12:30-15:00 | Yes |
| SG     | 09:00-17:00 | — | No |
| AU     | 10:00-16:00 | — | No |

Trading hours are defined per-alpha in `alpha.toml` (`trading_hours` field), so the sampler receives them as parameters rather than hardcoding market schedules.

**B. FFILL Must NOT Cross Session Boundaries**

Critical rule: forward-fill within a continuous session, but NOT across:
- Lunch breaks (e.g., 11:30→13:00 for CN)
- Overnight gaps
- Weekends/holidays

Implementation approach:
1. Generate a complete time grid at the configured frequency for each trading session
2. Reindex the raw data onto this grid
3. FFILL only within each continuous session block
4. NaN remains for cross-boundary gaps (or drop them)

**C. Multi-RIC Alignment**

All RICs must be aligned to the same time grid for cross-sectional features and portfolio-level operations.

Approach:
- Build a unified time index (union of all RIC timestamps snapped to grid)
- Reindex each RIC to this unified index
- FFILL per session rules still apply

**Design:**

```
class GridSampler:
    def __init__(self, config: AlphaFlowConfig)

    def sample(
        self,
        raw_data: pd.DataFrame,      # desktool output (timestamp, ric, fields...)
        trading_hours: str,           # e.g., "09:30-16:00" from alpha.toml
        date: datetime.date           # trading date
    ) -> pd.DataFrame:
        # Returns: DataFrame indexed by (timestamp, ric) at grid frequency
        # Columns: all data_fields from the alpha config

    def _build_time_grid(
        self,
        trading_hours: str,
        date: datetime.date,
        freq: str
    ) -> pd.DatetimeIndex:
        # Parses "09:30-11:30,13:00-15:00" or "09:30-16:00"
        # Returns a DatetimeIndex with gaps for lunch breaks

    def _ffill_within_sessions(
        self,
        df: pd.DataFrame,
        session_boundaries: list[tuple[datetime, datetime]]
    ) -> pd.DataFrame:
        # Groups by session, ffills within each, leaves NaN across gaps

    def _align_rics(
        self,
        sampled: dict[str, pd.DataFrame]
    ) -> pd.DataFrame:
        # Aligns multiple RICs to a common time grid
        # Returns MultiIndex DataFrame (timestamp, ric)
```

**Edge cases:**
- RIC has zero data for a session (entire session is NaN after grid creation — keep as NaN, log warning)
- Data arrives before market open or after close (clip to trading hours)
- Irregular timestamps from desktool (snap to nearest grid point)
- Half-day trading (e.g., HK Christmas Eve 09:30-12:00) — handled by `trading_hours` param
- L2 data has 20 columns per RIC (5 levels × 2 sides × 2 fields) — no special handling needed, just more columns

**L2 Column Convention:**
```
bid_price_1, bid_size_1, ask_price_1, ask_size_1,
bid_price_2, bid_size_2, ask_price_2, ask_size_2,
...
bid_price_5, bid_size_5, ask_price_5, ask_size_5
```

### Tests
- [ ] `test_universe.py`: filter by type, group by market, empty filter warning
- [ ] `test_sampler.py`: grid generation with/without lunch break, FFILL within session only, multi-RIC alignment, edge cases (no data, out-of-hours data, snap to grid)

---

## Phase 4: Research & Features

### 4.1 Feature Engineering (`alphaflow/research/features.py`)

**Design — Registry Pattern:**

Each feature is a standalone function registered via decorator. This makes adding new features trivial — just write a function and decorate it.

```
# Registry
_FEATURE_REGISTRY: dict[str, Callable] = {}

def register_feature(name: str):
    """Decorator to register a feature function."""
    def decorator(func):
        _FEATURE_REGISTRY[name] = func
        return func
    return decorator

def get_feature(name: str) -> Callable:
    return _FEATURE_REGISTRY[name]

def list_features() -> list[str]:
    return list(_FEATURE_REGISTRY.keys())

def compute_features(
    data: pd.DataFrame,          # Grid-sampled data (timestamp, ric, fields)
    feature_names: list[str],    # Which features to compute
    params: dict                 # From alpha.toml params field
) -> pd.DataFrame:
    """Compute selected features and return as new columns."""
    results = {}
    for name in feature_names:
        func = get_feature(name)
        results[name] = func(data, **params)
    return pd.DataFrame(results, index=data.index)
```

**Initial Feature Set:**

```
@register_feature("ob_imbalance")
def ob_imbalance(data, depth=5, **kw):
    # (sum bid_size_1..N - sum ask_size_1..N) / (sum bid_size_1..N + sum ask_size_1..N)

@register_feature("ob_imbalance_weighted")
def ob_imbalance_weighted(data, depth=5, decay=0.95, **kw):
    # Weighted version: closer levels get higher weight (decay^level)

@register_feature("spread")
def spread(data, **kw):
    # ask_price_1 - bid_price_1

@register_feature("spread_bps")
def spread_bps(data, **kw):
    # spread / mid_price * 10000

@register_feature("mid_price")
def mid_price(data, **kw):
    # (bid_price_1 + ask_price_1) / 2

@register_feature("mid_price_return")
def mid_price_return(data, window=1, **kw):
    # mid_price.pct_change(window)

@register_feature("mid_price_ma")
def mid_price_ma(data, window=20, **kw):
    # mid_price.rolling(window).mean()

@register_feature("mid_price_std")
def mid_price_std(data, window=20, **kw):
    # mid_price.rolling(window).std()

@register_feature("depth_ratio")
def depth_ratio(data, depth=5, **kw):
    # total_bid_size / total_ask_size across N levels

@register_feature("price_impact_bid")
def price_impact_bid(data, depth=5, **kw):
    # (mid - bid_price_N) / mid — how far the book extends

@register_feature("price_impact_ask")
def price_impact_ask(data, depth=5, **kw):
    # (ask_price_N - mid) / mid

@register_feature("volume_concentration")
def volume_concentration(data, depth=5, **kw):
    # bid_size_1 / sum(bid_size_1..N) — how much volume is at best bid
```

**Edge cases:**
- Division by zero in imbalance (both sides zero) → return 0.0
- NaN propagation from grid gaps → features inherit NaN, handled downstream
- Rolling windows at start of day → NaN for first `window` rows, expected behavior

### 4.2 ML Tournament (`alphaflow/research/ensemble.py`)

**Design:**

```
class MLTournament:
    def __init__(self, config: AlphaFlowConfig)

    # Model registry
    self.models: dict[str, BaseEstimator] = {
        "xgboost": XGBRegressor(n_estimators=100, max_depth=6, ...),
        "lightgbm": LGBMRegressor(n_estimators=100, num_leaves=31, ...),
        "random_forest": RandomForestRegressor(n_estimators=100, ...),
        "ridge": Ridge(alpha=1.0),
        "elasticnet": ElasticNet(alpha=1.0, l1_ratio=0.5),
        "svr": SVR(kernel="rbf"),
    }

    def run_tournament(
        self,
        features: pd.DataFrame,       # (timestamp, ric) → feature columns
        labels: pd.DataFrame,          # (timestamp, ric) → return label
        cv_method: str,                # "date_split" or "rolling_window"
        cv_params: dict                # n_splits, window_size, etc.
    ) -> TournamentResult:
        # Trains all models under chosen CV, returns ranked results

    def _date_split_cv(self, dates, n_splits) -> list[tuple[idx, idx]]:
        # Sort unique dates, split into n_splits chunks
        # Train on first K chunks, test on chunk K+1
        # e.g., 3 splits on 12 months: train=[M1-4], test=[M5-8], etc.
        # Progressive: train=[M1-4] test=[M5-8], train=[M1-8] test=[M9-12]

    def _rolling_window_cv(self, dates, train_window, test_window, step) -> list[tuple[idx, idx]]:
        # Fixed-size rolling window
        # train=[D1..D60], test=[D61..D70], then train=[D11..D70], test=[D71..D80]

    def _evaluate(self, y_true, y_pred) -> dict:
        # Returns: {sharpe, ir, hit_rate, ic, turnover, max_drawdown}

class TournamentResult:
    rankings: pd.DataFrame          # model → metrics, sorted by primary metric
    predictions: dict[str, pd.Series]  # model_name → out-of-sample predictions
    best_model_name: str
    best_model: BaseEstimator

class EnsembleEngine:
    def __init__(self, models: dict[str, BaseEstimator], weights: dict[str, float])

    def predict(self, features: pd.DataFrame) -> pd.Series:
        # Weighted average of model predictions
        # Output clipped to [-1, 1]

    def save(self, path: Path):
        # joblib.dump — single .pkl with all models + weights + metadata

    @classmethod
    def load(cls, path: Path) -> "EnsembleEngine":
        # joblib.load
```

**Report Generation:**

```
def generate_report(result: TournamentResult, output_path: Path):
    # Plotly HTML with:
    # 1. Model comparison bar chart (Sharpe, IR, Hit Rate per model)
    # 2. Cumulative return curves per model (out-of-sample)
    # 3. IC time series per model
    # 4. Hit rate over time
    # 5. Summary statistics table
```

**Key decisions:**
- CV splits are always by DATE, never random — prevents lookahead bias
- All models are trained on the same features and labels for fair comparison
- Out-of-sample predictions are concatenated across CV folds for evaluation
- User selects champion manually after reviewing the HTML report
- Ensemble weights default to equal, but can be adjusted

**Edge cases:**
- Model fails to converge (catch exception, log, skip, mark as failed in results)
- Very few dates for CV (warn if < 3 folds possible)
- All-NaN feature columns (drop before training, log warning)
- Label imbalance (more useful for classification — for regression, check for extreme skew)

### Tests
- [ ] `test_features.py`: each registered feature returns correct shape, handles NaN, division-by-zero
- [ ] `test_ensemble.py`: tournament runs with synthetic data, CV splits are date-ordered, ensemble predict clips to [-1,1], save/load roundtrip

---

## Phase 5: Backtest

### 5.1 VWAP Labeler (`alphaflow/backtest/labeler.py`)

**Design:**

```
class VWAPLabeler:
    def __init__(self, config: AlphaFlowConfig)

    def compute_session_vwap(
        self,
        intraday_data: pd.DataFrame,   # (timestamp, ric) → price, volume
        session_id: int                  # maps to VWAP_SESSIONS
    ) -> pd.DataFrame:
        # For each (date, ric):
        #   Filter rows within session time window
        #   VWAP = sum(price * volume) / sum(volume)
        # Returns: DataFrame indexed by (date, ric) with column 'vwap'

    def compute_labels(
        self,
        intraday_data: pd.DataFrame,
        return_config_name: str          # section name in return.toml
    ) -> pd.DataFrame:
        # 1. Parse return config → type, session_id, lag_days
        # 2. Compute VWAP (or close/open) for the session
        # 3. Compute forward return: value(t + lag_days) / value(t) - 1
        # Returns: DataFrame indexed by (date, ric) with column 'label'
```

**VWAP Computation Detail:**
```
For session_id=1 (09:30-11:30) on date 2026-03-19:
  1. Filter intraday_data where timestamp in [2026-03-19 09:30, 2026-03-19 11:30]
  2. Per RIC: VWAP = Σ(price_i × volume_i) / Σ(volume_i)
  3. If lag_days=1: forward_return = VWAP(2026-03-20) / VWAP(2026-03-19) - 1
```

**Edge cases:**
- Zero volume in session → VWAP is undefined → NaN
- Missing trading day (holiday) for lag calculation → skip to next valid trading day
- Session spans lunch break (e.g., session_3 = 09:30-15:00 for CN) → include all trading minutes within range, exclude lunch break automatically (data simply doesn't exist during lunch)

### 5.2 Vectorized Backtest Engine (`alphaflow/backtest/engine.py`)

**Design:**

```
class BacktestEngine:
    def __init__(self, config: AlphaFlowConfig)

    def run(
        self,
        signals: pd.DataFrame,     # (date, ric) → alpha signal [-1, 1]
        labels: pd.DataFrame,      # (date, ric) → forward return
    ) -> BacktestResult:
        # PnL per period = signal * forward_return (vectorized, no slippage)
        # Aggregate across RICs (equal weight or signal-weight)

    def _compute_metrics(self, pnl_series: pd.Series) -> dict:
        # annualized_return
        # annualized_sharpe (assume 252 trading days)
        # max_drawdown
        # hit_rate (% of positive PnL days)
        # information_ratio
        # avg_turnover
        # calmar_ratio

class BacktestResult:
    daily_pnl: pd.Series
    cumulative_pnl: pd.Series
    metrics: dict
    per_ric_metrics: pd.DataFrame    # breakdown by RIC

    def to_csv(self, path: Path):
        # Save daily PnL + metrics summary

    def to_html_report(self, path: Path):
        # Plotly HTML:
        # 1. Cumulative PnL curve
        # 2. Drawdown chart
        # 3. Monthly return heatmap
        # 4. Per-RIC contribution bar chart
        # 5. Metrics summary table
```

**No slippage for V1:** PnL = signal × return. Simple multiplication, fully vectorized.

**Edge cases:**
- Signals and labels have different RIC coverage → inner join
- NaN signals or labels → exclude from PnL, don't count as zero
- Single RIC has extreme return → cap individual returns at configurable percentile? (optional, keep simple for V1)

### Tests
- [ ] `test_labeler.py`: VWAP computation with known inputs, forward return lag, zero-volume handling, holiday skipping
- [ ] `test_engine.py`: PnL calculation correctness, metrics formulas, NaN handling, CSV output format

---

## Phase 6: Production

### 6.1 State Warm-up (`alphaflow/production/state.py`)

**Design:**

```
class StateManager:
    def __init__(self, config: AlphaFlowConfig):
        self.warmup_lookback = config.main["PRODUCTION"]["warmup_lookback"]  # "1h"
        self.feature_state: dict[str, pd.DataFrame] = {}  # per-RIC rolling state

    def warmup(self, rics: list[str]):
        """Fetch 1h of historical data from desktool, run through sampler + features."""
        # 1. For each RIC, call desktool to fetch last 1h of data
        # 2. Run through GridSampler.sample() — SAME code path as research
        # 3. Run through compute_features() — SAME code path as research
        # 4. Store the tail of the feature DataFrame as rolling state
        # This ensures rolling windows (e.g., 20-period MA) are warm

    def update(self, new_data: pd.DataFrame) -> pd.DataFrame:
        """Append new snapshot, recompute features, return latest feature row."""
        # 1. Append to rolling state
        # 2. Trim to max lookback needed
        # 3. Recompute features on the tail
        # 4. Return the last row (current features)
```

**Critical design: same pipeline for research and production.**
- `GridSampler` and `compute_features` are reused identically
- No separate "live" feature code — eliminates train/serve skew

### 6.2 Live Signal Generator (`alphaflow/production/generator.py`)

**Design:**

```
class SignalGenerator:
    def __init__(self, config: AlphaFlowConfig):
        self.config = config
        self.model: EnsembleEngine = EnsembleEngine.load(config.model_dir / "champion.pkl")
        self.state: StateManager = StateManager(config)
        self.sampler: GridSampler = GridSampler(config)
        self.output_queue: queue.Queue = queue.Queue()
        self._running: bool = False

    def start(self):
        """Manual start: warm up, then subscribe to live stream."""
        # 1. Load universe
        rics = UniverseLoader(self.config).get_all_rics()
        # 2. Warm up state
        self.state.warmup(rics)
        # 3. Subscribe to desktool KDB+ stream
        # 4. Start heartbeat monitor thread
        # 5. Enter main loop
        self._running = True
        self._run_loop()

    def _run_loop(self):
        """Main loop: on each new data frame from desktool."""
        # desktool callback delivers a DataFrame
        # 1. Pass through sampler (snap to grid)
        # 2. state.update(sampled) → current features
        # 3. model.predict(features) → alpha signal [-1, 1]
        # 4. self.output_queue.put(SignalOutput(ric, timestamp, signal))
        # 5. Log signal

    def stop(self):
        self._running = False

class SignalOutput:
    ric: str
    timestamp: datetime
    signal: float          # -1 to 1
    model_version: str
```

### 6.3 Heartbeat Monitor

```
class HeartbeatMonitor:
    def __init__(self, interval: int, alert_email: str):
        self._thread: threading.Thread
        self._last_data_time: datetime = None

    def update_heartbeat(self):
        """Called each time new data arrives from KDB+."""
        self._last_data_time = datetime.now()

    def _monitor_loop(self):
        """Runs in background thread."""
        while self._running:
            if self._last_data_time is None:
                continue
            latency = (datetime.now() - self._last_data_time).total_seconds()
            if latency > self._max_latency:
                logger.warning(f"KDB+ stream latency: {latency:.1f}s")
                self._send_alert(latency)
            time.sleep(self._interval)

    def _send_alert(self, latency: float):
        """Send email alert via smtplib."""
        # Simple plaintext email
        # Subject: "[AlphaFlow ALERT] KDB+ stream latency {latency}s"
```

**Queue design:**
- Use Python `queue.Queue` (thread-safe, in-process)
- Downstream consumer (execution layer, dashboard, etc.) reads from queue
- For V1, this is sufficient. V2 could use Redis/ZMQ if needed.

### Tests
- [ ] `test_production.py`: warm-up with mock desktool, state update produces correct feature shape, signal output is clipped [-1,1], heartbeat detects latency

---

## Phase 7: Integration & main.py

### 7.1 CLI Entry Point (`main.py`)

**Design — subcommand-based CLI using argparse:**

```
python main.py research   --alpha ob_imbalance --start 2025-01-01 --end 2025-12-31
python main.py backtest   --alpha ob_imbalance --target target_next_day --start ... --end ...
python main.py tournament --alpha ob_imbalance --cv date_split --n-splits 5
python main.py production --alpha ob_imbalance
```

**Subcommands:**

| Command | What it does |
|---------|-------------|
| `research` | Fetch data → sample → compute features → save to CSV |
| `backtest` | Load features + compute labels → run backtest → CSV + HTML report |
| `tournament` | Load features + labels → run ML tournament → HTML report + save champion .pkl |
| `production` | Load champion model → warm up → start live signal generation |

### 7.2 End-to-End Flow

```
1. research:
   desktool.fetch(rics, start, end)
   → GridSampler.sample()
   → compute_features()
   → save features.csv to output/

2. backtest:
   load features.csv
   → VWAPLabeler.compute_labels()
   → BacktestEngine.run(signals=features, labels=labels)
   → save results CSV + HTML report

3. tournament:
   load features.csv + labels
   → MLTournament.run_tournament()
   → generate HTML report
   → user reviews, confirms champion
   → EnsembleEngine.save(champion.pkl)

4. production:
   EnsembleEngine.load(champion.pkl)
   → StateManager.warmup()
   → SignalGenerator.start()
   → signals pushed to output_queue
```

### Tests
- [ ] Integration test: mock desktool, run research → tournament → backtest end-to-end with synthetic data

---

## Testing Strategy

| Module | Test Type | Mock desktool? | Key assertions |
|--------|-----------|----------------|----------------|
| config | Unit | No | Validation, parsing, path resolution |
| universe | Unit | No | Filtering, grouping |
| sampler | Unit | No | Grid generation, FFILL boundaries, alignment |
| features | Unit | No | Correctness, NaN handling, registry |
| ensemble | Unit | No | CV splits ordered by date, predict shape, save/load |
| labeler | Unit | No | VWAP formula, lag, edge cases |
| engine | Unit | No | PnL = signal × return, metrics formulas |
| production | Integration | Yes (mock) | Warm-up flow, signal output |
| main.py | Integration | Yes (mock) | End-to-end pipeline |

All tests use synthetic DataFrames with known values for deterministic assertions.

---

## Open Questions / Future (V2)

- [ ] Slippage model for backtester
- [ ] Redis/ZMQ queue for production signals (replace in-process queue)
- [ ] Scheduled tournament reruns (cron/scheduler)
- [ ] Multi-asset class support beyond equities
- [ ] Web dashboard for monitoring production signals
- [ ] Feature importance tracking across tournament runs

---

## Progress Tracker

| Phase | Module | Status |
|-------|--------|--------|
| 1 | Directory & pyproject.toml | ⬜ Not started |
| 1 | Logger | ⬜ Not started |
| 2 | Config files (.toml, .csv) | ⬜ Not started |
| 2 | config_helper.py | ⬜ Not started |
| 3 | universe.py | ⬜ Not started |
| 3 | sampler.py | ⬜ Not started |
| 4 | features.py | ⬜ Not started |
| 4 | ensemble.py | ⬜ Not started |
| 5 | labeler.py | ⬜ Not started |
| 5 | engine.py | ⬜ Not started |
| 6 | state.py | ⬜ Not started |
| 6 | generator.py | ⬜ Not started |
| 6 | heartbeat | ⬜ Not started |
| 7 | main.py | ⬜ Not started |
| 7 | Integration tests | ⬜ Not started |
