# Roadmap

Last updated: 2026-12-29.

Living product direction for [duckdb-healthkit-export](https://github.com/Mjboothaus/duckdb-healthkit-export).  
Operational checklist: [RELEASE_PLAN.md](RELEASE_PLAN.md). Audience: [PERSONA.md](PERSONA.md).  
Versioning: [VERSIONING.md](VERSIONING.md). SQL surface detail: [ADDITIONAL_API_PLAN.md](ADDITIONAL_API_PLAN.md) · [RELEASE_NOTES.md](RELEASE_NOTES.md).

## Product layers

| Layer | What | Ships when |
|-------|------|------------|
| **A — Core extension** | C + stable C API: zip/XML → typed table functions | **v0.1.0** first release; **v0.4.0** current |
| **B — Enriched local store** | Optional Python: `build-db`, Parquet, `HealthkitStore`, views | usable now; package polish optional |
| **C — Experience add-ons** | Photos ATTACH, journeys YAML, Folium maps, marimo walk-stories | optional; not required for extension release |

Core first. Add-ons must not block the extension binary or community-extension path.

## Cousins (positioning)

- **[webbed](https://github.com/teaguesterling/duckdb_webbed)** — generic XML/HTML in DuckDB ([docs](https://duckdb.org/community_extensions/extensions/webbed.html)). We specialise for HealthKit exports.
- **[healthkit-to-sqlite](https://github.com/dogsheep/healthkit-to-sqlite)** — zip → SQLite batch tool. We keep analysis **in DuckDB** with SQL table functions.

## Performance stance

Raw XML scan is intentionally the **slow path**; Parquet / local DuckDB is the **fast path** (see README).

**Honesty (still true at v0.4.0):** bind-time parse + buffering can use large RAM on multi‑GB exports; full GPS ingest is minutes-scale. Documented so users materialise early. Named filters `types` / `start` / `end` reduce work at collect time but are not streaming pushdown.

**Performance backlog (priority order):**

1. Stream rows in **execute** (chunked emission; lower peak RAM) — see [STREAMING_PLAN.md](STREAMING_PLAN.md)
2. Streaming inflate from zip (avoid full XML extract when possible)
3. True filter **pushdown** during streaming
4. String interning for repeated type/source strings
5. Incremental `build-db` (skip GPX already present by path)
6. Optional progress / estimated row counts for long scans

## Shipped

### Core baseline (v0.1 → v0.3)

- [x] Core freeze — tag **v0.1.0**
- [x] Community extension branding **`healthkit_export`** ([#2685](https://github.com/duckdb/community-extensions/pull/2685), earlier [#2653](https://github.com/duckdb/community-extensions/pull/2653))
- [x] Linux / Windows / macOS arm64 community + CI — **v0.3.0**; DuckDB **2.0** host ([#3397](https://github.com/duckdb/community-extensions/pull/3397))
- [x] Fixture zip + `just` / `uv` developer path; SQLLogic + pytest
- [x] Optional Python tree **`healthkit-store`** (local DB, maps, Photos, journeys, marimo)

### Expanded SQL API + catalogue (v0.4.0)

Tag **[v0.4.0](https://github.com/Mjboothaus/duckdb-healthkit-export/releases/tag/v0.4.0)** · community [#3498](https://github.com/duckdb/community-extensions/pull/3498) · smoke-tested on DuckDB **2.0.1**.

- [x] Workout events + statistics
- [x] `healthkit_export_info` / `healthkit_me` / `healthkit_zip_inventory`
- [x] Named record filters `types` / `start` / `end` on `read_healthkit_export`
- [x] Correlations + correlation members + metadata
- [x] Heartbeat points (HRV IBPM) + ECG recordings/samples (Name/DOB omitted)
- [x] `healthkit_export_functions()` catalogue ([#41](https://github.com/Mjboothaus/duckdb-healthkit-export/issues/41)) — stable C API cannot populate `duckdb_functions()` descriptions
- [x] Docs: DuckDB 2.0 client notes (storage v69, ICU, dialect) ([#46](https://github.com/Mjboothaus/duckdb-healthkit-export/pull/46))

## Near-term

- [ ] Community **windows_arm64** opt-in ([community-extensions#4141](https://github.com/duckdb/community-extensions/pull/4141)) — merge + CDN
- [ ] Optional CI hygiene: pin distribution host to DuckDB **2.0.1** (still on stable C ABI `v1.2.0`)
- [ ] **Marimo** `map_walks` / `walk_stories`: smoke-test or mark experimental in docs (library Folium path is source of truth)
- [ ] Keep Python package optional; no PyPI required yet

## Deferred (not scheduled)

- Clinical / CDA / audiogram / vision table functions — wait for fixtures + clear demand
- **Streaming execute** and related performance items (list above / [STREAMING_PLAN.md](STREAMING_PLAN.md))
- Workout route ↔ workout join helpers (SQL examples / optional view)
- Optional: publish supplementary Python package to PyPI
- Upstream / DuckDB **2.1+**: stable C API v2 and/or `FunctionDescription` so `duckdb_functions()` can match the catalogue TF
- **Wasm / browser** — large exports + bind RAM; revisit after streaming. Fixture-only Wasm may come first

## Platforms

| Platform | Community | Notes |
|----------|-----------|--------|
| macOS arm64 | **yes** | Primary Apple-user path |
| Linux amd64 / arm64 | **yes** | Servers / CI |
| Windows amd64 | **yes** | export.zip is OS-agnostic |
| Windows arm64 | **pending** | `opt_in_platforms` — [#4141](https://github.com/duckdb/community-extensions/pull/4141) |
| macOS amd64 | **no** | Dropped for DuckDB 2.0 community; sunsetting toward 2.1 |
| Wasm | **no** | Deferred (see above) |
| Linux musl | **no** | Opt-in only if a concrete Alpine/container need appears |

DuckDB **2.0 LTS** is the supported host line (verified **2.0.1**). Extension ABI remains **stable C API** (`TARGET_DUCKDB_VERSION=v1.2.0`). Do **not** migrate to C API v2 until it is marked stable (~2.1).

## Explicit non-goals (for now)

- Replacing the Health app or clinical decision support
- Shipping personal exports, Photos libraries, or map HTML with PII in git
- Supporting every HealthKit type edge-case before 1.0
- Requiring Python to use the extension

## Open product questions

- Default recommended path for newcomers: SQL-only vs `build-db` first?
- PyPI name and scope for the supplementary package (helpers only vs maps too)?
- How aggressive to be on breaking SQL column names before 1.0 (see VERSIONING)?
