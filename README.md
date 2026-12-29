# duckdb-healthkit-export

**v0.4.0** — Health app / HealthKit `export.zip` → DuckDB SQL, in-process.

DuckDB **scanner** extension **`healthkit_export`**: reads exports produced by the Health app (HealthKit `export.zip` / `export.xml`) as typed tables. Written in **C** on the **stable C API**. Published as a **[community extension](https://duckdb.org/community_extensions/)** for **native** platforms (DuckDB **2.0** LTS; **1.5.x** CDN binaries remain until EOL). The Health app **export.zip is just a file** — use it on any OS. **Wasm** is on the roadmap only. See [CREATE_COMM_EXT.md](docs/CREATE_COMM_EXT.md) and [BRANDING.md](docs/BRANDING.md).

> **Not affiliated with, endorsed by, or sponsored by Apple Inc.** Apple, Apple Health, and HealthKit are trademarks of Apple Inc.

**Names:** GitHub repo **`duckdb-healthkit-export`**. Extension **`healthkit_export`**. Optional Python package **`healthkit-store`** (`import healthkit_store`), default local DB `output/healthkit_store.duckdb`.

Data never leaves the process. This repository contains **no real Health exports**.

```sql
INSTALL healthkit_export FROM community;
LOAD healthkit_export;

FROM read_healthkit_export('~/Downloads/export.zip');
FROM healthkit_workouts('export.zip');
FROM healthkit_activity_summaries('export.xml');
```

Materialise once, then query Parquet (the fast path):

```sql
COPY (
  SELECT *
  FROM read_healthkit_export('export.zip')
  WHERE type_short = 'HeartRate'
) TO 'hr.parquet' (FORMAT parquet);
```

> **Raw XML is a scan. Parquet (or the local DuckDB file) is the fast path. That is intentional.**

### What that means

Health app exports are large attribute-centric XML (often multi‑GB once unzipped). Reading them with a table function is a **full scan**: CPU and memory scale with how much of the export you touch, and **re-running the same `SELECT` re-scans** unless you materialise.

The design is therefore two-stage:

1. **Scan once** (extension) — filter in SQL if you can, accept that the first pass is the expensive one.
2. **Materialise** — `COPY … TO '….parquet'` and/or `just build-db` → `output/healthkit_store.duckdb`, then iterate in milliseconds on columnar storage.

v0.1 still parses largely in **bind** and can buffer rows (RAM roughly tracks export size for a full load). That is a known limit, not the end state — see [Performance](#performance-real-exports) and [ROADMAP.md](docs/ROADMAP.md).

## Why an extension (and how we relate to cousins)

Two excellent projects already sit near this problem — they are **not** wrong; they solve different jobs:

| Project | What it does well | How we differ |
|---------|-------------------|---------------|
| **[webbed](https://github.com/teaguesterling/duckdb_webbed)** ([community docs](https://duckdb.org/community_extensions/extensions/webbed.html)) | General **XML/HTML** in DuckDB: XPath, schema inference, SAX streaming for large markup | We are **HealthKit-shaped**: typed Health records/workouts/routes/GPX, Apple date offsets, zip layout the Health app emits — not a general XML toolkit |
| **[healthkit-to-sqlite](https://github.com/dogsheep/healthkit-to-sqlite)** (Dogsheep / Datasette) | **Batch convert** an export zip → SQLite file you explore offline (progress bar, great personal-analytics story) | We stay **in-process in DuckDB**: `LOAD` + SQL table functions, optional Parquet/`build-db`, no separate Python ETL step required for the scan itself |

This project fills the gap between those: **HealthKit-aware, in-process SQL** aimed at technical Apple users who already live in DuckDB (see [PERSONA.md](docs/PERSONA.md)).

- Accepts the zip the Health app produces
- Parses `export.xml` (multi-GB is normal) via a C scanner on the **stable C API**
- Types dates (`yyyy-MM-dd HH:mm:ss Z`) as `TIMESTAMPTZ`
- Splits numeric `value` from category `value_text` (sleep stages, etc.)
- Stable C ABI so the binary is not rebuilt for every DuckDB patch
- Optional **Python add-ons** (local DB, maps, Photos, journeys) — not required to unlock data in SQL

## Status (v0.4.0)

| | |
|---|---|
| Extension name | **`healthkit_export`** (renamed from short-lived `apple_health` community id) |
| Version | **v0.4.0** |
| Install | **`INSTALL healthkit_export FROM community`** on DuckDB **2.0+** — [community-extensions#3498](https://github.com/duckdb/community-extensions/pull/3498) |
| Platforms | **macOS (arm64), Linux, Windows** (native). **Wasm** not yet. Community **osx_amd64** dropped from DuckDB 2.0 |
| DuckDB | **2.0 LTS** (verified on **2.0.1**); CI host **2.0.0**; **1.5.x** community artifacts may remain until EOL |
| SQL surface | Records (with `types`/`start`/`end`), workouts + children, routes/GPX, correlations, metadata, HRV points, ECG, export info / me / zip inventory, `healthkit_export_functions()` catalogue |
| Correctness | SQLLogic + fixture golden + pytest vs `healthkit-to-sqlite` (top-level records) |
| Limits | Parse buffers in bind (RAM ∝ export size); streaming execute not yet |

See [RELEASE_NOTES.md](docs/RELEASE_NOTES.md) and [ROADMAP.md](docs/ROADMAP.md).

### DuckDB 2.0 clients (local DBs / add-ons)

The extension binary targets the **stable C API** and loads on DuckDB **2.0.x** without a C API v2 migration. Caveats for **your** DuckDB session and files (not the extension ABI):

- **Storage format.** New database files written by DuckDB 2.0 default to **storage version 69** and are **not readable by DuckDB &lt; 2.0**. Older files remain readable/writable by 2.0 and keep their old version. If you need a file older clients can open, create it with `-storage-version` / `storage_compatibility_version` (see [DuckDB 2.0 migration](https://duckdb.org/docs/2.0/operations_manual/migration)). This matters for `just build-db` / `output/healthkit_store.duckdb`, not for scanning `export.zip`.
- **ICU.** Time zones, calendars, and collations moved out of the core binary into the **`icu`** extension. Load it if you rely on that behaviour: `INSTALL icu; LOAD icu;` (or ensure your client autoloads it).
- **SQL dialect.** Prefer Python-style lambdas (`lambda x : …`). Integer `//` and `%` by zero now error (use `TRY(...)` or config). Errors inside an explicit transaction abort the transaction by default.
- **Platforms.** Community builds exclude **Wasm** and **osx_amd64**.

## Language and packaging

**C (core).** Parser and zip code have no DuckDB headers. Only the table-function / entrypoint files talk to the C API. Versioning: root [`VERSION`](VERSION) + git tags → extension metadata ([VERSIONING.md](docs/VERSIONING.md)).

**Python (supplementary package, optional).** Installable as **`healthkit-store`** (`import healthkit_store`) under `python/healthkit_store/`. Base: local DuckDB store, journeys, places, Photos via `ATTACH`. Extras: `maps`, `notebooks`, `dev`, `all` — see [PYTHON_PACKAGE.md](docs/PYTHON_PACKAGE.md). Not required to `LOAD` the extension. Not mixed into the C binary. v0.1 does not require PyPI publish.

## Requirements (Mac)

**To use the community extension only:** DuckDB CLI **2.0+** preferred (or **1.5.5+** while those CDN builds remain) / matching Python `duckdb` wheel on **macOS, Linux, or Windows** — no local C build required. Point it at your `export.zip` from any machine.

**To build from source / run tests:**

- Xcode CLT (`clang`, `make`, `cmake`)
- Python 3.12+ (`uv` recommended for tests/notebook)
- DuckDB CLI on `PATH` (**2.0.0** preferred; unsigned load for local binaries)
- Optional: Ninja, ccache, [just](https://github.com/casey/just)

```bash
xcode-select --install
brew install cmake python ninja ccache just
```

## Install (community — preferred)

```sql
INSTALL healthkit_export FROM community;
LOAD healthkit_export;
FROM read_healthkit_export('test/data/export.zip');  -- or your export.zip
```

Requires DuckDB **2.0+** on a native platform for the current CDN binary (v0.4.0). Older CLIs may 404 until you upgrade.

## Build (local, unsigned — developers)

```bash
git clone --recurse-submodules git@github.com:mjboothaus/duckdb-healthkit-export.git
cd duckdb-healthkit-export
just bootstrap   # or: just configure && just debug
```

```bash
duckdb -unsigned
```

```sql
LOAD 'build/debug/extension/healthkit_export/healthkit_export.duckdb_extension';
FROM read_healthkit_export('test/data/export.zip');
```

Full walkthrough: [QUICKSTART.md](docs/QUICKSTART.md).

## SQL API

### `read_healthkit_export(path)` — **implemented**

| Column | Type | Notes |
|---|---|---|
| `type` | `VARCHAR` | Full HealthKit id |
| `type_short` | `VARCHAR` | Prefix stripped when present |
| `unit` | `VARCHAR` | |
| `value` | `DOUBLE` | Null if not numeric |
| `value_text` | `VARCHAR` | Category string when `value` is null |
| `start_date` / `end_date` / `creation_date` | `TIMESTAMPTZ` | |
| `source_name` / `source_version` / `device` | `VARCHAR` | |
| `filename` | `VARCHAR` | Zip member or file path |

`path` may be a zip, a directory containing `export.xml`, or `export.xml` itself.

Named parameters `types` / `start` / `end` are **shipped** (comma-separated `types`; Apple-style date strings for range). `ignore_errors` is not implemented.

### `healthkit_workouts(path)` — **implemented**

Activity type, duration, distance, energy, dates, source/device.

### `healthkit_workout_routes(path)` — **implemented**

Route metadata + `gpx_path` (`FileReference`) with parent workout type/dates for joins.

### `healthkit_workout_route_points(path)` — **implemented**

GPX `trkpt` rows: lat/lon/ele/time, optional speed/course/h_acc/v_acc, joined to parent workout via route metadata.

### `healthkit_activity_summaries(path)` — **implemented**

Daily rings. Both `appleMoveMinutes*` (older) and `appleMoveTime*` (iOS 14+) as nullable columns.

### `healthkit_workout_events(path)` / `healthkit_workout_statistics(path)` — **implemented**

Nested under `<Workout>`: pause/resume markers and per-workout quantity stats. Soft-join to workouts on `workout_activity_type_short` + `workout_start_date`.

### `healthkit_export_info(path)` / `healthkit_me(path)` / `healthkit_zip_inventory(path)` — **implemented**

Export date + path, `<Me>` characteristics (sensitive), and zip member catalogue (`kind`: `export_xml` / `gpx` / `ecg_csv` / `cda` / …).

### `healthkit_correlations(path)` / `healthkit_correlation_members(path)` — **implemented**

Correlation parents (e.g. blood pressure) and nested member records. Top-level `read_healthkit_export` still skips nested Correlation children (no double-count).

### `healthkit_export_functions()` — **implemented** (issue #41)

Zero-argument catalogue of every public table function: `function_name`, `parameters` (real names, not `col0`), `description`, `example`, `categories`.

The extension uses DuckDB’s **stable C API**, which cannot attach `FunctionDescription` metadata. As a result `duckdb_functions()` shows empty descriptions and positional arguments as `col0`. Prefer this catalogue for agents and SQL clients:

```sql
SELECT function_name, parameters, description
FROM healthkit_export_functions()
ORDER BY 1;
```

### `healthkit_metadata(path)` — **implemented**

`<MetadataEntry key/value>` with soft parent keys (`parent_kind`: `record` / `workout` / `correlation`).


### `healthkit_heartbeat_points(path)` — **implemented**

Instantaneous BPM readings nested under HRV (`HeartRateVariabilityMetadataList`). Soft-joins to the parent HRV record.

### `healthkit_ecg_recordings(path)` / `healthkit_ecg_samples(path)` — **implemented**

ECG CSVs under `electrocardiograms/`. Optional named filter `ecg_path := '…substring…'`.

**Privacy:** the extension **never returns** ECG CSV header fields **Name** or **Date of Birth**. Prefer device/classification/timing only. Samples can be large — filter with `ecg_path` when possible.

### Record filters (named parameters)

```sql
FROM read_healthkit_export('export.zip', types := 'HeartRate,StepCount');
FROM read_healthkit_export('export.zip', start := '2024-01-01 00:00:00 +1100', end := '2024-12-31 23:59:59 +1100');
```

`types` is a comma-separated list of `type_short` or full HealthKit type ids. `start` / `end` filter on record `start_date` (Apple export date strings).

### Not in core yet

Wasm/browser builds, Watch/iPhone dedupe, streaming execute, clinical/CDA/audiogram/vision tables, `ignore_errors` parameter.

**Semantics:** top-level `<Record>` only in `read_healthkit_export` — nested Correlation children are skipped there (use `healthkit_correlation_members`). See [DESIGN.md](docs/DESIGN.md).

**More API design history:** [docs/ADDITIONAL_API_PLAN.md](docs/ADDITIONAL_API_PLAN.md).

**Optional add-ons** (same repo, not required to use the extension): local DuckDB via `just build-db`, maps/photos/journeys — see [PYTHON_PACKAGE.md](docs/PYTHON_PACKAGE.md).

## Tests

```bash
just debug          # extension binary
just pytest-ext     # fixture golden + healthkit-to-sqlite compare
```

Optional real export (path stays outside the repo):

```bash
just pytest-ext-real export_zip=/path/to/export.zip
```

## Optional add-ons (not the extension)

**You do not need this section to use the C extension.** Community `INSTALL` / `LOAD` is enough for SQL.

Same repo, separate tooling: Python helpers that build a **local DuckDB file** from your export, then optional maps, multi-day journeys, and Photos matching. Package: **`healthkit-store`** ([PYTHON_PACKAGE.md](docs/PYTHON_PACKAGE.md)). Suggested path for going further: [PERSONA.md](docs/PERSONA.md).

| Step | Command | What it does |
|------|---------|----------------|
| Dev env | `just uv-sync` | Install Python extras (`maps`, `notebooks`, …) |
| Local DB | `just build-db export_zip=/path/to/export.zip` | Scan once → `output/healthkit_store.duckdb` (gitignored) |
| List walks | `just list-walks 20` | SQL over the local DB (no marimo) |
| Metrics notebook | `just explore` | marimo over fixture or a path you set |
| Map walks | `just map-walks` | Folium map of walks/hikes (experimental UI) |
| Journey stories | `just walk-stories` | Multi-day journeys + map app view (experimental) |

```bash
just uv-sync
just build-db export_zip=/path/to/export.zip   # keep the zip outside the repo
just list-walks 20
just walk-stories    # app view; edit mode: just walk-stories-edit
```

Privacy: real exports, Photos library access, and `output/` stay local — never commit them.


## Performance (real exports)

**Expectation for v0.1:** the **first full scan** of a real export is the slow, memory-heavy step. After you materialise (Parquet and/or `just build-db`), day-to-day queries should be fast.

Illustrative offline smoke on one personal export kept **outside** git (~270 MiB zip, ~2 GiB uncompressed `export.xml`):

| Metric | Order of magnitude |
|--------|--------------------|
| `read_healthkit_export` rows | ~**4.3 million** top-level records |
| Workouts | ~**1.7k** |
| Activity summary days | ~**2.7k** |
| Walking/Hiking GPS (when built into local DB) | ~**1.3k** routes, millions of track points |

Wall-clock and peak RAM depend on machine, disk, and whether you pull **all** records vs filtered `COPY`, and whether you also ingest **all** GPX points. Full GPS `build-db` is typically **minutes**, not seconds, on a large multi-year export.

**Optimisation opportunities (not all shipped):** streaming execute (emit chunks without buffering the whole bind), streaming zip inflate, true filter pushdown during streaming execute, string interning, incremental DB append by `gpx_path`. Tracked in [ROADMAP.md](docs/ROADMAP.md).

**Recommended workflow:** scan → filter → Parquet and/or local DuckDB → analytics/maps. Do not loop `FROM read_healthkit_export(huge.zip)` in a notebook cell.

## Privacy

- No telemetry and no network I/O in the extension
- CI/fixtures use synthetic XML/ECG only
- Do not commit a real `export.zip`
- `healthkit_me` exposes sensitive characteristics from `<Me>` — treat like PHI
- ECG helpers **omit** CSV **Name** and **Date of Birth** headers; still keep real ECG files offline

## Licence

Apache-2.0. Maintained by [mjboothaus](https://github.com/mjboothaus).

## Related

- Docs index: [docs/README.md](docs/README.md)
- Branding / trademarks: [BRANDING.md](docs/BRANDING.md)
- Quick start: [QUICKSTART.md](docs/QUICKSTART.md)
- Design & rules: [DESIGN.md](docs/DESIGN.md)
- Data model (ERD / local DB): [docs/ERD.md](docs/ERD.md)
- Roadmap: [ROADMAP.md](docs/ROADMAP.md)
- Streaming plan (next major engineering): [STREAMING_PLAN.md](docs/STREAMING_PLAN.md)
- Release notes / changelog: [RELEASE_NOTES.md](docs/RELEASE_NOTES.md), [CHANGELOG.md](CHANGELOG.md)
- Contributing: [CONTRIBUTING.md](CONTRIBUTING.md)
- Security: [SECURITY.md](SECURITY.md)
- C-API template: [`duckdb/extension-template-c`](https://github.com/duckdb/extension-template-c)
- Cousins (different jobs, complementary): [webbed](https://github.com/teaguesterling/duckdb_webbed) (XML/HTML in DuckDB), [healthkit-to-sqlite](https://github.com/dogsheep/healthkit-to-sqlite) (export → SQLite); community `fit` for FIT files
