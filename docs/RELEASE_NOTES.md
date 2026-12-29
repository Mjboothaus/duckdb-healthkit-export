# Release notes

## v0.4.0 — expanded SQL API + DuckDB 2.0 (2026-11-01)

**Bigger Health export surface in SQL**, built for **DuckDB 2.0 LTS**, still on the **stable C extension API**.

### Install

```sql
INSTALL healthkit_export FROM community;
LOAD healthkit_export;
-- or FORCE INSTALL healthkit_export FROM community; LOAD healthkit_export;
```

Requires DuckDB **2.0+** on a **native** platform (macOS arm64, Linux, Windows). **Wasm** and **osx_amd64** remain excluded.

Community listing: [community-extensions#3498](https://github.com/duckdb/community-extensions/pull/3498) (merged). Smoke-tested on DuckDB **2.0.1** (`FORCE INSTALL` / `LOAD`, catalogue + fixture scans).

### Discoverability (agents / SQL clients)

Stable C API cannot populate `duckdb_functions()` descriptions or rename positional `col0`. Use:

```sql
SELECT function_name, parameters, description, example, categories
FROM healthkit_export_functions()
ORDER BY 1;
```

### New / expanded table functions

| Function | Role |
|----------|------|
| `read_healthkit_export(path, types/start/end := …)` | Top-level records + optional named filters |
| `healthkit_workout_events` / `healthkit_workout_statistics` | Workout children |
| `healthkit_export_info` / `healthkit_me` / `healthkit_zip_inventory` | Export catalogue / Me / zip members |
| `healthkit_correlations` / `healthkit_correlation_members` / `healthkit_metadata` | Correlations + metadata |
| `healthkit_heartbeat_points` | HRV IBPM points |
| `healthkit_ecg_recordings` / `healthkit_ecg_samples` | ECG CSV sidecars (**no Name/DOB**) |
| `healthkit_export_functions()` | Extension catalogue |

Plus existing workouts, activity summaries, routes, and route points.

### Privacy

- `healthkit_me` exposes characteristics — treat as sensitive.
- ECG parsers never return CSV **Name** or **Date of Birth** header fields.

### DuckDB 2.0 client notes

These affect **your** DuckDB process and database files, not the extension C ABI:

- New DuckDB files default to **storage v69** (unreadable by DuckDB &lt; 2.0). Use compatibility settings if you must share DBs with 1.x.
- Load **`icu`** when you need ICU time zones / calendars / collations (`INSTALL icu; LOAD icu;`).
- Prefer Python-style lambdas; `//` and `%` by zero error by default; binder/parser errors abort open transactions by default.

### Still deferred

- Streaming execute (bind still buffers; large exports use more RAM)
- Clinical / CDA / audiogram / vision first-class table functions
- Wasm

### Source pin

Git tag **v0.4.0** (`f60af11…`).

---

## v0.3.0 — multi-platform native builds (2026-09-19)

**Platforms.** `healthkit_export` builds for **macOS, Linux, and Windows**. A Health app `export.zip` is just a file — it does not require macOS to analyse.

### Install

```sql
INSTALL healthkit_export FROM community;
LOAD healthkit_export;
```

Requires DuckDB **1.5.5+** on a **native** platform (not Wasm).

### Explicitly not in v0.3.0

- **Wasm / in-browser** DuckDB — deferred. Full exports are large and the scanner still buffers in bind (high peak RAM). Tracked on the [ROADMAP](ROADMAP.md).

### Unchanged

- SQL API (`read_healthkit_export`, `healthkit_*`)
- C API stamp **v1.2.0**
- Branding / trademark policy ([BRANDING.md](BRANDING.md))

---


## v0.2.0 — rename to `healthkit_export` (2026-09-12)

**Breaking rename** of the extension id and SQL table functions (no aliases).

| Before (≤24h community preview) | After |
|--|--|
| `INSTALL apple_health FROM community` | `INSTALL healthkit_export FROM community` |
| `read_apple_health` | `read_healthkit_export` |
| `apple_health_workouts` | `healthkit_workouts` |
| `apple_health_activity_summaries` | `healthkit_activity_summaries` |
| `apple_health_workout_routes` | `healthkit_workout_routes` |
| `apple_health_workout_route_points` | `healthkit_workout_route_points` |

Scanner behaviour and column schemas are unchanged. Local optional DB path remains `output/healthkit_store.duckdb`.

Trademark: not affiliated with Apple Inc.

---

## v0.1.1 — community extension (2026-09-10)

**Community publish.** `healthkit_export` is installable from DuckDB community on **macOS**.

### Install

```sql
INSTALL healthkit_export FROM community;
LOAD healthkit_export;
```

- DuckDB **1.5.5+**, platforms **`osx_arm64`** / **`osx_amd64`**
- Merged listing: [duckdb/community-extensions#2653](https://github.com/duckdb/community-extensions/pull/2653)
- Source pin: tag **v0.1.1** (`TARGET_DUCKDB_VERSION=v1.2.0` stable C extension ABI)

### Fix vs v0.1.0 packaging attempt

v0.1.0 mistakenly stamped extension metadata as C API **v1.5.6** (DuckDB release conflated with C ABI). Hosts only load C-API extensions built for **≤ v1.2.0**. v0.1.1 corrects the stamp so community CI and `LOAD` succeed.

### Still local-only

Linux/Windows/Wasm community binaries, streaming execute, named scan filters — see [ROADMAP.md](ROADMAP.md).

---

## v0.1.0 — core extension (2026-09-06)

**Layer A freeze.** First numbered core release of the DuckDB HealthKit-export **scanner** (C, stable C API).

### Table functions

| Function | Role |
|----------|------|
| `read_healthkit_export(path)` | Top-level Health records |
| `healthkit_workouts(path)` | Workouts |
| `healthkit_activity_summaries(path)` | Daily activity rings |
| `healthkit_workout_routes(path)` | WorkoutRoute + FileReference (`gpx_path`) |
| `healthkit_workout_route_points(path)` | GPX track points |

`path` may be `export.zip`, a directory containing `export.xml`, or `export.xml`.

### Install / load

```bash
just bootstrap   # or: just configure && just debug && just fixture
duckdb -unsigned
```

```sql
LOAD 'build/debug/extension/healthkit_export/healthkit_export.duckdb_extension';
FROM read_healthkit_export('test/data/export.zip');
```

Community install landed in **v0.1.1** — see above and [CREATE_COMM_EXT.md](CREATE_COMM_EXT.md).

### Correctness (freeze)

- SQLLogic: `test/sql/apple_health.test`, `workouts.test`, `activity_summaries.test` — **PASS**
- pytest: `tests/test_extension_smoke.py`, `tests/test_compare_healthkit_to_sqlite.py` — **17 passed, 1 skipped** (real-export optional)
- Semantics: top-level `<Record>` only; nested Correlation children skipped

### Limits (intentional for v0.1.0)

- Parse largely in **bind**; RAM can track export size on full loads
- Prefer materialise: `COPY … TO parquet` or optional `just build-db` (Python add-on)
- No named `types` / `start` / `end` parameters yet
- Platforms proven: macOS Apple Silicon; multi-arch CI artifacts optional
- DuckDB **1.5.x** unsigned C-API load; **2.0** remains strategic

### Not this release (add-ons)

Optional same-repo Python package **`healthkit-store`**, maps, Photos, journeys, marimo walk-stories — **not** part of the extension binary. See [PYTHON_PACKAGE.md](PYTHON_PACKAGE.md), [PERSONA.md](PERSONA.md).

### Upgrade from v0.1.0-beta

Same SQL surface plus routes/route_points already on main before tag. Tag **v0.1.0** pins extension metadata via git tag ([VERSIONING.md](VERSIONING.md)).

---

## v0.1.0-beta (2026-08-29)

Developer preview: records, workouts, activity summaries; fixture golden; unsigned load. Superseded by **v0.1.0**.
