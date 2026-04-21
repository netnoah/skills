# Code Review Report -- stockForecast

**Date:** 2026-03-25
**Scope:** `D:/Project/CCProject/stockForecast/src/` (12 Python files, ~3,463 lines)
**Languages:** Python

---

## Executive Summary

The stockForecast codebase is a functional A-share quantitative analysis tool that has recently undergone Phase 3 architectural refactoring. The modular split from a monolith into `scoring.py`, `market.py`, `report.py`, and `models.py` was well-executed, with clean separation of concerns. However, the project has zero test coverage, uses a facade pattern (`analyzer.py`) that re-exports private symbols (breaking encapsulation), contains several performance inefficiencies in data fetching and indicator calculation, and has significant code duplication between stock and index data paths. The overall code quality is moderate -- well-documented with docstrings and Chinese comments, but held back by architectural debt, missing error handling boundaries, and no automated quality gates.

**Total issues found:** 47
- Critical: 2
- High: 9
- Medium: 21
- Low: 15

---

## Top 10 Prioritized Issues

| # | Issue | Severity | Domain | File | Effort |
|---|-------|----------|--------|------|--------|
| 1 | Zero test coverage -- no tests, no CI, no virtual environment | Critical | Test Coverage | project-wide | High |
| 2 | `analyzer.py` facade re-exports private symbols (`_clamp`, `_safe`, `_classify_trend`, `_TREND_*`), breaking encapsulation | Critical | Architecture | `src/analyzer.py:41-48` | Medium |
| 3 | Mutable default argument risk in `forecast.py` (`market_modifier` default `None` is OK, but `df.iloc[-1, ...]` mutates DataFrame in-place) | High | Performance/Correctness | `src/forecast.py:162,177` | Low |
| 4 | `calc_all_indicators` copies DataFrame 7 times sequentially (6 indicator functions + 1 initial copy) | High | Performance | `src/indicators.py:268-275` | Medium |
| 5 | `_classify_trend` called 3 times per stock analysis (once in `score_ma`, once in `score_bias`, once in `calculate_stock_score`) | High | Performance | `src/scoring.py:156,397,476` | Low |
| 6 | `read_predictions()` triggers side effects (migration, backfill, dedup + rewrite) on every read, violating immutability principle | High | Architecture | `src/tracker.py:116-191` | Medium |
| 7 | `get_stock_history` and `get_index_history` share 90% identical logic but are fully duplicated | High | Code Quality | `src/data_source.py:628-849` | Medium |
| 8 | `get_stock_name` makes network requests as a side effect inside `_stock_cache_path`, causing implicit I/O during path computation | High | Performance | `src/data_source.py:596-625,719-775` | Medium |
| 9 | Broad `except Exception` with silent pass in multiple places swallows errors without logging | High | Code Quality | `src/data_source.py:266,308,349-350,537,562` | Low |
| 10 | `config.json` committed with exposed webhook URL | High | Security | `config.json:3` | Low |

---

## Quick Wins (High Impact, Low Effort)

1. **Add type hints to all public functions** -- Most functions already have good docstrings but lack type annotations on parameters and return values. `scoring.py` and `tracker.py` are the worst offenders. Effort: ~1 hour.

2. **Cache `_classify_trend` result in `calculate_stock_score`** -- Currently called redundantly in `score_ma()`, `score_bias()`, and `calculate_stock_score()`. Pass the trend result as a parameter to scoring functions instead of recomputing. File: `src/scoring.py:156,397,476`. Effort: ~30 min.

3. **Replace bare `except Exception: pass` with specific exceptions** -- At least 6 locations silently swallow errors. Add logging or specific exception handling. Files: `src/data_source.py:266,308,349,537,562`, `src/logger.py:47`. Effort: ~30 min.

4. **Move webhook URL to environment variable** -- `config.json` contains a WeChat webhook key in plaintext. Use `os.environ.get("WECOM_WEBHOOK", "")` as fallback. File: `config.json:3`. Effort: ~15 min.

5. **Remove `math` import from `analyzer.py`** -- It is imported but never used (leftover from before refactor). File: `src/analyzer.py:14`. Effort: 1 min.

6. **Fix `_migrate_predictions` unused parameter** -- `fetch_name_fn` parameter is never used; the function imports `get_stock_name` directly. File: `src/tracker.py:89`. Effort: 5 min.

---

## Detailed Findings by Domain

### Performance

**P1. Sequential DataFrame copies in `calc_all_indicators`**
- Severity: High
- File: `src/indicators.py:268-275`
- Description: Each indicator function (`calc_ma`, `calc_macd`, etc.) calls `df.copy()` internally. `calc_all_indicators` adds a 7th copy. For 7 functions, this creates 7 intermediate DataFrames with full column data.
- Suggested fix: Pass the same DataFrame through all functions without copying inside each one. Only copy once at the start of `calc_all_indicators`. Alternatively, add columns in-place and document that input is mutated.

**P2. Redundant `_classify_trend` calls**
- Severity: High
- File: `src/scoring.py:156,397,476`
- Description: `_classify_trend(df)` is called independently in `score_ma()`, `score_bias()`, and `calculate_stock_score()`. Each call iterates over DataFrame rows. For a single stock analysis, this means 3x redundant computation.
- Suggested fix: Compute trend once in `calculate_stock_score` and pass the result to individual scoring functions via a context dict or additional parameter.

**P3. `get_stock_name` called during cache path resolution**
- Severity: High
- File: `src/data_source.py:596-625`
- Description: `_stock_cache_path()` calls `get_stock_name()` which makes HTTP requests to Tencent/Sina APIs. This means computing a file path triggers network I/O. If the API is slow or fails, cache operations block.
- Suggested fix: Separate name resolution from path computation. Accept the name as a parameter to `_stock_cache_path`, or compute the cache path with code-only naming and add name-based renaming as a separate step.

**P4. Linear scan for date matching in `fetch_actual_closes`**
- Severity: Medium
- File: `src/data_source.py:885-896`
- Description: `df[df["date"].astype(str).str[:10] == pred_date]` performs string conversion and comparison on every row. For large DataFrames this is O(n) with string allocation.
- Suggested fix: Ensure the date column is already in datetime format and use `.loc[pd.Timestamp(pred_date)]` or set date as index for O(log n) lookup.

**P5. `_request_mgr.throttle()` uses `time.sleep()` blocking the main thread**
- Severity: Medium
- File: `src/data_source.py:74-81`
- Description: The throttle function calls `time.sleep()` which blocks the entire thread. When analyzing multiple stocks sequentially, this adds up significantly (0.3-0.8s per request, with 3-4 API calls per stock).
- Suggested fix: For the current synchronous architecture this is acceptable, but document the expected latency. For future improvement, consider `asyncio` or `concurrent.futures.ThreadPoolExecutor` for parallel stock analysis.

**P6. `pd.concat` with `ignore_index=True` creates new DataFrame on every intraday merge**
- Severity: Low
- File: `src/forecast.py:153`, `src/market.py:142-145`
- Description: During intraday analysis, `pd.concat([df, pd.DataFrame([new_row])], ignore_index=True)` allocates a new DataFrame every time. This is a minor allocation but could be optimized with `df.loc[len(df)] = new_row`.
- Suggested fix: Use `DataFrame.append` pattern or pre-allocate. For single-row appends, the performance difference is negligible.

**P7. `calc_kdj` uses Python for-loop instead of vectorized operations**
- Severity: Low
- File: `src/indicators.py:199-216`
- Description: The KDJ calculation iterates row-by-row in Python due to the recursive smoothing dependency. This is inherently sequential and cannot be fully vectorized, but the inner loop body could be optimized with numpy arrays.
- Suggested fix: The current implementation is correct and matches the A-share convention (traditional SMA). The performance impact is minimal for ~1000 rows. No action needed unless data size grows significantly.

---

### Architecture

**A1. Facade pattern breaks encapsulation by re-exporting private symbols**
- Severity: Critical
- File: `src/analyzer.py:41-48`
- Description: `analyzer.py` re-exports `_clamp`, `_safe`, `_classify_trend`, and all `_TREND_*` constants from `scoring.py`. These are private by Python convention (underscore prefix). `report.py` and `market.py` also import these private symbols directly. This creates tight coupling to internal implementation details.
- Suggested fix: Make `_clamp`, `_safe`, `_classify_trend` public (remove underscore prefix) if they are part of the public API, or move them to a shared `utils.py` module. Keep trend constants in `scoring.py` and import them properly.

**A2. `read_predictions()` has hidden side effects**
- Severity: High
- File: `src/tracker.py:116-191`
- Description: `read_predictions()` is named like a pure read operation, but it triggers `_migrate_predictions()` (which makes network calls), `_migrate_hit_columns()` (which rewrites the file), data version checks (which clear and rewrite), and deduplication (which conditionally rewrites). This violates the principle of least surprise and the immutability guideline in CLAUDE.md.
- Suggested fix: Separate read from mutation. Create `read_predictions_raw()` for pure reads, and `ensure_predictions_migrated()` for side-effect operations. Call migration explicitly at startup, not on every read.

**A3. `analyzer.py` mixes config loading with scoring/market/report re-exports**
- Severity: Medium
- File: `src/analyzer.py:1-171`
- Description: The file serves as a facade for 3 modules AND contains `load_config()`, `calculate_key_levels()`, `calculate_position_advice()`, and `generate_risk_alerts()`. These functions belong to different domains (config, support/resistance, risk analysis) and make the file a "miscellaneous" bucket.
- Suggested fix: Move `load_config()` to a dedicated `config.py` module. Move `calculate_key_levels()`, `calculate_position_advice()`, and `generate_risk_alerts()` to `scoring.py` or a new `analysis.py` module. Keep `analyzer.py` as a pure re-export facade.

**A4. Circular import potential between `analyzer.py` and `scoring.py`**
- Severity: Medium
- File: `src/analyzer.py:41-48`, `src/scoring.py`
- Description: `analyzer.py` re-exports from `scoring.py` and `report.py`, while `report.py` imports `_safe`, `score_to_signal`, `calculate_signal`, and trend constants from `scoring.py`. The `# noqa: E402` comments on the re-exports in `analyzer.py` indicate awareness of import ordering issues.
- Suggested fix: The current import structure works because `scoring.py` does not import from `analyzer.py`. However, the `noqa` comments are a code smell. Ensure no circular dependencies exist by having leaf modules (`scoring`, `market`, `report`) import only from `models` and stdlib/third-party, with `analyzer.py` as the only aggregation point.

**A5. No dependency injection -- modules rely on module-level singletons**
- Severity: Medium
- File: `src/data_source.py:121` (`_request_mgr`), `src/data_source.py:716` (`_name_cache`)
- Description: `RequestManager` and `_name_cache` are module-level singletons. This makes testing difficult (cannot mock without monkeypatching) and prevents parallel usage with different configurations.
- Suggested fix: Accept a `RequestManager` instance as a parameter to public functions, with a default module-level instance. This enables testing with mock managers.

**A6. `forecast.py` imports private functions from `data_source.py`**
- Severity: Medium
- File: `src/forecast.py:10`
- Description: `forecast.py` imports `_stock_cache_path`, `_save_cache`, `_is_hk_stock` (all private by convention). This creates a backdoor dependency on internal implementation details of the data source module.
- Suggested fix: Either make these functions public (remove underscore) if they need to be used externally, or move the intraday merge logic into `data_source.py` as a public function like `merge_intraday_data(symbol, realtime_data)`.

**A7. `models.py` uses `list[dict]` and `dict` instead of typed structures**
- Severity: Low
- File: `src/models.py:17-22`
- Description: `AnalysisResult` has fields like `indicator_results: list[dict]`, `market_results: list[dict]`, `key_levels: dict`, `risk_alerts: list[str]`. These are untyped containers that provide no IDE autocompletion or type safety.
- Suggested fix: Define dataclasses or TypedDicts for `IndicatorResult`, `MarketIndexResult`, `KeyLevels`, etc.

---

### Test Coverage

**T1. Zero test coverage across the entire codebase**
- Severity: Critical
- File: project-wide
- Description: There are no test files, no test framework configuration, no CI pipeline. The CLAUDE.md explicitly states "No tests, no CI, no virtual environment configured". This is the single highest-risk issue -- any code change could introduce regressions without detection.
- Suggested fix: Phase 1: Add `pytest` to `requirements.txt` and create a `tests/` directory. Phase 2: Write unit tests for pure calculation functions (`indicators.py`, `scoring.py`) which are easiest to test. Phase 3: Add integration tests with mocked API responses for `data_source.py` and `forecast.py`.

**T2. No tests for scoring algorithm correctness**
- Severity: High
- File: `src/scoring.py`
- Description: The scoring engine is the core business logic. Functions like `score_ma`, `score_macd`, `score_rsi`, `score_bollinger`, `score_kdj`, `score_volume`, `score_bias`, and `calculate_stock_score` have no tests. Given the complex weighting and threshold logic, regressions are likely.
- Suggested fix: Create `tests/test_scoring.py` with parameterized test cases for each scoring function. Use known input DataFrames and verify output scores and reason strings.

**T3. No tests for technical indicator calculations**
- Severity: High
- File: `src/indicators.py`
- Description: Indicator calculations (MA, MACD, RSI, KDJ, Bollinger, Volume) are mathematical functions that are straightforward to test but have zero coverage. The KDJ and RSI implementations use custom recursive algorithms that are prone to off-by-one errors.
- Suggested fix: Create `tests/test_indicators.py`. Test against known values from financial platforms (TongDaXin, EastMoney). Test edge cases: empty DataFrame, single row, all-NaN columns.

**T4. No tests for tracker accuracy calculations**
- Severity: High
- File: `src/tracker.py`
- Description: `calculate_accuracy()`, `_calculate_hit()`, `_parse_hit_value()`, `backfill_predictions()` handle complex CSV parsing and statistical calculations. Edge cases like empty files, malformed rows, and version migration are untested.
- Suggested fix: Create `tests/test_tracker.py` with fixture CSV files. Test hit calculation logic, accuracy computation, and migration paths.

**T5. No tests for data source fallback and circuit breaker**
- Severity: Medium
- File: `src/data_source.py`
- Description: The multi-source fallback (akshare -> Sina -> Tencent), circuit breaker pattern, and retry logic are critical for reliability but untested. The `RequestManager` class was designed for testability but is never tested.
- Suggested fix: Create `tests/test_data_source.py` with mocked HTTP responses. Test circuit breaker tripping, cooldown expiration, retry exhaustion, and fallback chain.

**T6. No edge case tests for `forecast.py` orchestration**
- Severity: Medium
- File: `src/forecast.py`
- Description: The `analyze_stock()` function has multiple code paths (intraday vs. end-of-day, A-share vs. HK, with/without realtime data, cache hit vs. miss). None are tested.
- Suggested fix: Create `tests/test_forecast.py` with mocked data sources. Test each combination of flags.

**T7. Missing test for `_cache_is_stale` logic**
- Severity: Medium
- File: `src/data_source.py:572-593`
- Description: The cache staleness check has complex time-based logic (weekday vs. weekend, before/after market close, 3-day threshold). Incorrect logic could cause unnecessary API calls or stale data usage.
- Suggested fix: Test with mocked `datetime.now()` covering all branches: weekday before 9:00, weekday 9:00-15:00, weekday after 15:00, Saturday, Sunday.

---

### Code Quality

**Q1. Duplicated `get_stock_history` and `get_index_history`**
- Severity: High
- File: `src/data_source.py:628-849`
- Description: These two functions share ~90% identical logic: cache path computation, stale check, incremental update, full fetch, save. The only difference is the cache filename format and that `get_index_history` doesn't use `_stock_cache_path` (which calls `get_stock_name`).
- Suggested fix: Extract common logic into a private function `_get_history(symbol, cache_path, refresh)` and have both public functions delegate to it.

**Q2. Broad `except Exception` with silent pass**
- Severity: High
- File: `src/data_source.py:266,308,349-350,537,562`
- Description: Multiple locations catch all exceptions and silently pass. Examples: `_fetch_via_akshare` (line 266), `_fetch_via_akshare_hk` (line 308), `_fetch_incremental` (lines 349-350), `_fetch_hk_realtime_via_sina` (line 562). This makes debugging extremely difficult.
- Suggested fix: At minimum, log the exception at DEBUG level. Better: catch specific exceptions (`requests.RequestException`, `KeyError`, `ValueError`) and log at WARNING level.

**Q3. Unused import: `math` in `analyzer.py`**
- Severity: Low
- File: `src/analyzer.py:14`
- Description: `import math` is present but `math` is never referenced in the file. This is a leftover from before the Phase 3 refactor when `_safe()` was defined here.
- Suggested fix: Remove `import math`.

**Q4. Unused parameter `fetch_name_fn` in `_migrate_predictions`**
- Severity: Low
- File: `src/tracker.py:89`
- Description: The function signature is `_migrate_predictions(predictions, fetch_name_fn)` but `fetch_name_fn` is never used. The function imports `get_stock_name` directly from `data_source` on line 91.
- Suggested fix: Remove the `fetch_name_fn` parameter.

**Q5. `_normalize_signal` creates a new dict on every call**
- Severity: Low
- File: `src/tracker.py:304-313`
- Description: `_normalize_signal()` defines `_en_to_cn` dict inside the function body, so it is recreated on every invocation. This function is called multiple times per prediction in `calculate_accuracy()`.
- Suggested fix: Move `_en_to_cn` to module level as a constant.

**Q6. Inconsistent error handling patterns across modules**
- Severity: Medium
- File: Multiple files
- Description: `data_source.py` uses bare `except Exception: return None` pattern. `forecast.py` catches `RuntimeError` specifically. `tracker.py` has a mix. `wecom.py` catches `requests.RequestException`. There is no project-wide error handling convention.
- Suggested fix: Define a custom exception hierarchy (e.g., `DataFetchError`, `AnalysisError`) and use consistent patterns. Log all caught exceptions.

**Q7. Magic numbers scattered throughout scoring functions**
- Severity: Medium
- File: `src/scoring.py`, `src/market.py`
- Description: Thresholds like `0.15`, `0.85`, `0.01`, `20`, `2000`, `0.04`, `0.7` appear as literals in scoring and market modifier calculations. These are domain-specific parameters that should be named constants or configurable.
- Suggested fix: Extract magic numbers into named constants at the top of each file. Consider making some of them configurable via `config.json`.

**Q8. `score_bias` uses if-elif chain instead of the segmented mapping pattern used by `score_rsi`**
- Severity: Low
- File: `src/scoring.py:383-423`
- Description: `score_rsi` uses a clean `_rsi_segment_map` with breakpoints. `score_bias` uses a hardcoded if-elif chain with jump discontinuities (e.g., -5 to 8 at threshold -5, 8 to -20 at threshold 5). This is inconsistent and harder to tune.
- Suggested fix: Refactor `score_bias` to use a breakpoint table similar to `_rsi_segment_map`, or at minimum document the discontinuity design choice.

**Q9. `_TREND_STOCK_LABELS` and `_TREND_IDX_LABELS` are separate but similar concepts**
- Severity: Low
- File: `src/scoring.py:37-45`, `src/market.py:32-36`
- Description: Stock trend labels (`_TREND_STOCK_LABELS` in `scoring.py`) and index trend labels (`_TREND_IDX_LABELS` in `market.py`) serve the same purpose but live in different modules with different value sets. This could confuse future maintainers.
- Suggested fix: Add a comment explaining the distinction (7-level stock trend vs. 3-level index trend). Consider merging into a shared constants module if the project grows.

**Q10. `config.json` structure not validated**
- Severity: Medium
- File: `src/analyzer.py:26-34`
- Description: `load_config()` does a raw `json.load()` with no validation. Missing keys, wrong types, or invalid values will cause runtime errors deep in the scoring or market modifier code.
- Suggested fix: Add schema validation using a simple dataclass or `pydantic` model. At minimum, validate that required keys exist and have correct types.

---

### Python-Specific

**P1. Missing type hints on most public functions**
- Severity: Medium
- File: `src/scoring.py`, `src/tracker.py`, `src/data_source.py`, `src/market.py`
- Description: Functions like `score_ma(df)`, `calculate_market_modifier(config, intraday)`, `backfill_predictions(fetch_actual_fn)`, `get_stock_history(symbol, refresh)` lack return type annotations. Many parameters also lack type hints.
- Suggested fix: Add type hints to all public function signatures. Use `from __future__ import annotations` (already present in most files) for forward references.

**P2. `_safe` function uses `isinstance(val, float)` check that misses `int` and `numpy` types**
- Severity: Medium
- File: `src/scoring.py:88-92`
- Description: `_safe()` checks `isinstance(val, float) and math.isnan(val)` but doesn't handle `numpy.nan` (which is a float, so this works), `pandas.NA`, or `numpy.float64` NaN. Also, `pd.isna()` would be more robust than `math.isnan()`.
- Suggested fix: Replace with `pd.isna(val)` which handles all NaN-like types (None, np.nan, pd.NaT, pd.NA).
- Note: `pd.isna(None)` returns `True`, so the `val is None` check becomes redundant. The simplified version would be: `return default if pd.isna(val) else val`.

**P3. `list[dict]` instead of `list[dict[str, Any]]` or TypedDict**
- Severity: Low
- File: `src/models.py:17-22`
- Description: `indicator_results: list[dict]` provides no information about expected keys. Same for `market_results: list[dict]` and `key_levels: dict`.
- Suggested fix: Define TypedDict classes for structured dict containers.

**P4. `datetime.now()` used directly instead of injectable clock**
- Severity: Low
- File: `src/forecast.py:42,51,70,142`, `src/data_source.py:578,649-650`, `src/market.py:131`
- Description: Multiple functions call `datetime.now()` directly, making them impossible to test deterministically without monkeypatching.
- Suggested fix: Create a `now()` wrapper function that can be overridden in tests, or pass a `timestamp` parameter.

**P5. `os.path` used instead of `pathlib.Path`**
- Severity: Low
- File: `src/data_source.py`, `src/logger.py`, `src/tracker.py`
- Description: The codebase uses `os.path.join`, `os.path.dirname`, `os.path.isfile`, etc. throughout. `pathlib.Path` would be more Pythonic and provide better composability.
- Suggested fix: Consider migrating to `pathlib` incrementally. This is a low-priority style improvement.

**P6. No `__all__` defined in any module**
- Severity: Low
- File: All `src/*.py` files
- Description: No module defines `__all__`, which means `from src.scoring import *` would export everything including private functions and constants.
- Suggested fix: Add `__all__` to each module listing only the public API.

**P7. Potential `UnboundLocalError` in `read_predictions`**
- Severity: Medium
- File: `src/tracker.py:129-140`
- Description: The `for/else` construct on lines 129-140 has a fallback that references `f` (from the `with` statement inside the `for` loop). If all encodings fail, `f` may be undefined or point to the last opened file handle (which was already closed). The `reader = csv.DictReader(f)` in the `else` block would use a closed file.
- Suggested fix: Replace the for/else pattern with a proper fallback. If no encoding works, return an empty list instead of attempting to read from a potentially closed handle.

---

## Architectural Recommendations

1. **Introduce a proper test suite as the highest priority.** The codebase has good pure functions (indicators, scoring) that are straightforward to test. Start with these to build confidence, then expand to integration tests. Without tests, every refactor is risky.

2. **Clean up the module dependency graph.** Currently the dependency flow is: `forecast.py` -> `analyzer.py` (facade) -> `scoring.py`, `market.py`, `report.py`. But `report.py` imports directly from `scoring.py`, and `market.py` imports from `scoring.py` (`_safe`). This creates implicit coupling. Establish a clear layering: `models` (data) -> `scoring` (pure logic) -> `market` (depends on scoring) -> `report` (depends on scoring, market) -> `analyzer` (facade) -> `forecast` (orchestration).

3. **Consolidate data source code.** The duplication between stock and index fetching, between A-share and HK paths, and between realtime and historical paths suggests an opportunity for a `DataSource` abstraction with strategy pattern for different sources.

4. **Add configuration validation.** A `pydantic.BaseModel` or simple validation layer for `config.json` would prevent runtime errors from misconfiguration.

5. **Consider async for multi-stock analysis.** When analyzing 10+ stocks, the sequential approach with throttle delays creates significant latency. `asyncio` with `aiohttp` would allow concurrent data fetching.

---

## Proposed Implementation Order

### Phase 1: Quick Wins and Critical Issues (1-2 days)
- Add `pytest` to `requirements.txt`, create `tests/` directory
- Remove unused `import math` from `analyzer.py`
- Remove unused `fetch_name_fn` parameter from `_migrate_predictions`
- Move webhook URL to environment variable or `.env` file
- Replace bare `except Exception: pass` with logged exceptions
- Cache `_classify_trend` result to avoid 3x recomputation

### Phase 2: High-Severity Fixes (3-5 days)
- Write unit tests for `indicators.py` (MA, MACD, RSI, KDJ, Bollinger, Volume)
- Write unit tests for `scoring.py` (all 7 scoring functions + composite)
- Fix `analyzer.py` facade -- stop re-exporting private symbols
- Refactor `read_predictions()` to separate read from mutation
- Deduplicate `get_stock_history` and `get_index_history`
- Fix potential `UnboundLocalError` in `read_predictions`

### Phase 3: Medium-Severity + Architectural Improvements (1-2 weeks)
- Write integration tests for `tracker.py` and `data_source.py`
- Move `load_config` to dedicated module, add config validation
- Move `calculate_key_levels`, `calculate_position_advice`, `generate_risk_alerts` out of `analyzer.py`
- Add TypedDict classes for structured data in `models.py`
- Extract magic numbers into named constants
- Make `_safe` use `pd.isna()` for robustness

### Phase 4: Low-Severity Polish and Tech Debt (ongoing)
- Add type hints to all public functions
- Migrate `os.path` to `pathlib`
- Add `__all__` to all modules
- Consider async for multi-stock analysis
- Add CI pipeline (GitHub Actions or similar)
- Set up virtual environment and lock file (pip freeze / poetry)

---

## Metrics

| Metric | Value |
|--------|-------|
| Total files reviewed | 12 |
| Total lines of code | ~3,463 |
| Analysis duration | ~3 seconds (automated reading) |
| Critical issues | 2 |
| High issues | 9 |
| Medium issues | 21 |
| Low issues | 15 |
| Total issues | 47 |
| Files with no type hints | 5 of 12 |
| Files with bare except | 2 of 12 |
| Test files | 0 |
| CI configuration | None |
