# **2-Year Capacity Planning Architecture Options for an OSS Grafana LGTM Stack**

# **1\. Executive Summary & Problem Statement**

Running capacity planning across a 2-year (730-day) window directly against raw telemetry in an open-source Grafana LGTM stack (Loki, Grafana, Tempo, Mimir, and Grafana Alloy) triggers HTTP gateway timeouts, store-gateway memory pressure, and "response data too large" errors.

## **Root Causes of 2-Year Query Failures**

* **No Native TSDB Downsampling in Mimir OSS:** Unlike Thanos, Grafana Mimir OSS retains raw scrape resolution (typically 15s–60s) for the entire block retention lifecycle. Querying a single metric across 730 days at a 30s scrape interval forces `store-gateway` and `querier` components to fetch and decompress over 2.1 million raw samples per series from object storage.  
* **Grafana Payload & Step Limits:** When a Grafana panel queries a 2-year window without an explicit minimum step or `Max data points` cap, it requests hundreds of thousands of data points per series, exceeding reverse-proxy timeouts (typically 30s–60s) and Grafana HTTP response payload limits.  
* **Loki & Tempo Scan Bottlenecks:** Loki and Tempo are optimized for high-volume ingestion and narrow-window operational debugging via index-free object storage chunks. Running 2-year `LogQL` or `TraceQL` metric aggregations scans terabytes of raw chunks, hitting `max_query_length` guardrails and synchronous querier timeouts.  
* **Uniform Per-Tenant Retention in Mimir:** Mimir applies `compactor_blocks_retention_period` at the tenant level rather than per metric series, meaning storing 2 years of raw scrapes bloats object storage I/O and index size for operational series that only require 14–30 days of visibility.

---

# **2\. Immediate Tactical Fixes (Zero Architecture Change)**

Before re-architecting storage, apply these baseline tuning controls to verify whether existing queries are failing due to client/gateway misconfiguration rather than backend limits:

1. **Cap Grafana Panel Resolution:** In Grafana panel **Query Options**, set **Max data points** to `1000`–`1500` (matching horizontal monitor pixel width) and set **Min step** to `1h` or `6h` on multi-year dashboards so Grafana never requests fine-grained steps.  
2. **Enforce Mimir Query-Frontend Splitting & Caching:** Ensure all Grafana data sources route through Mimir `query-frontend` (never directly to `querier`). Configure `split_queries_by_interval: 24h` alongside `results-cache` (Memcached or Redis) so a 730-day query is broken into parallelized 24-hour sub-queries and historical days remain cached indefinitely.  
3. **Stop Querying Raw Logs and Traces for Trends:** Prohibit 2-year `LogQL` and `TraceQL` queries on dashboards. Convert log and span events into time-series metrics at ingestion time.

---

# **3\. Architectural Options Comparison Matrix**

| Architecture Option | Best Suited For | New Infra Overhead | Historical Backfill Support | High-Cardinality Ad-Hoc Slicing | Typical 2-Year Query Latency | OSS Licensing Notes |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| **Option 1: Multi-Tenant LGTM Rollups** | Infrastructure & service utilization trends (CPU, RAM, disk, RPS, P95 latency) | None (uses existing Mimir, Loki, Tempo, Alloy) | Partial (via `mimirtool rules backfill` on existing TSDB blocks) | Low (labels must be pre-selected in recording rules) | Sub-second (\< 500ms) | 100% OSS (AGPLv3) |
| **Option 2: ClickHouse Analytical Sidecar** | High-cardinality capacity attribution (by tenant, customer ID, endpoint, pod) across metrics, logs, and traces | Medium (ClickHouse cluster \+ Grafana ClickHouse plugin) | Yes (batch export & re-ingest) | High (arbitrary SQL grouping & filtering) | 1–3 seconds | 100% OSS (Apache 2.0) |
| **Option 3: Native Downsampling TSDB (Thanos / VictoriaMetrics)** | Teams wanting `PromQL` over 2+ years without maintaining manual recording rules | Medium (replaces Mimir or runs as parallel long-term store) | Yes (Thanos reads standard Prometheus TSDB blocks) | Medium (retains full series labels at 1h resolution) | 1–5 seconds | Thanos downsampling is OSS (Apache 2.0); VictoriaMetrics downsampling is Enterprise-only |
| **Option 4: S3/GCS Parquet Lakehouse \+ Forecasting** | Seasonal ML forecasting, cloud finops chargebacks, and non-linear budget modeling | Low (uses existing object storage \+ DuckDB/Trino \+ Python cron) | Yes (snapshot export from Mimir/S3) | High (columnar SQL over Parquet) | 2–10 seconds | 100% OSS |

---

# **4\. Option 1: Stay in LGTM — Multi-Tenant Rollups & Recording Rules**

## **Architecture Overview**

Instead of introducing new databases, leverage Mimir's native multi-tenancy (`X-Scope-OrgID`) to separate high-resolution operational telemetry from low-resolution long-term capacity metrics:

* **`operational` Tenant (30d–90d Retention):** Receives raw 15s–30s Prometheus scrapes from Grafana Alloy. Keeps store-gateway working sets lean and fast.  
* **`capacity` Tenant (2y+ Retention):** Receives pre-aggregated hourly and daily rollup series generated by recording rules.

## **Key Implementation Steps**

1. **Derive Metrics from Spans & Logs at Ingestion:**  
   * Configure `otelcol.connector.spanmetrics` in **Grafana Alloy** (or enable Tempo's `metrics-generator`) to emit Request, Error, and Duration (RED) histograms directly to Mimir, keeping Tempo trace retention at 14–30 days.  
   * Use **Loki Ruler** recording rules (or Alloy `loki.process` metric stages) to convert log throughput and error rates into Prometheus counters written to Mimir, keeping Loki chunk retention short.  
2. **Create Capacity Recording Rules:**  
   * Evaluate rules every `15m` or `1h` in Mimir Ruler.  
   * Drop ephemeral, high-churn labels (`pod`, `container_id`, `instance`, `uid`) while preserving capacity planning dimensions (`cluster`, `namespace`, `service`, `node_pool`, `region`).  
   * Capture **both average and peak** utilization—averages alone hide burst saturation:  
     * `namespace:container_cpu_usage_seconds_total:rate1h_avg`  
     * `namespace:container_cpu_usage_seconds_total:rate5m_max_1h` (via `max_over_time`)  
     * `namespace:container_memory_working_set_bytes:p95_1h` (via `quantile_over_time(0.95, ...[1h])`)  
3. **Cross-Tenant Federation / Remote Write:**  
   * Write the output of capacity recording rules into the `capacity` tenant (`compactor_blocks_retention_period: 730d`).  
   * At a 1-hour interval, 2 years of data equals just **17,520 samples per series**, allowing Grafana to render 2-year dashboards in milliseconds.  
4. **Backfilling Existing Data:**  
   * Use `mimirtool rules backfill` against exported historical rules if raw blocks still exist in object storage.

## **Pros & Cons**

* **Pros:** Zero new infrastructure to operate or secure; uses standard `PromQL` and existing Grafana dashboards; lowest compute and memory cost.  
* **Cons:** Requires upfront discipline to define recording rules; if an unexpected label dimension is needed 18 months later, dropped labels cannot be reconstructed.

---

# **5\. Option 2: Columnar OLAP Sidecar — ClickHouse**

## **Architecture Overview**

When capacity planning requires ad-hoc exploratory slicing across high-cardinality attributes (for example, attributing 18-month storage, compute, or API growth to specific customer IDs, endpoints, or microservice versions), pre-aggregated PromQL recording rules become restrictive. Adding ClickHouse alongside your LGTM stack provides a purpose-built OLAP analytical tier.

## **Key Implementation Steps**

1. **Dual-Shipping via Grafana Alloy:**  
   * Tee telemetry pipelines inside Grafana Alloy using `otelcol.exporter.clickhouse` (or forward OTLP via `otelcol.exporter.otlp` to an OpenTelemetry Collector / ClickStack gateway) while continuing to route operational data to Mimir, Loki, and Tempo.  
   * Configure batching (`send_batch_size: 10000`, `timeout: 5s`) so ClickHouse receives large, infrequent inserts optimized for `MergeTree` part merges.  
2. **Automated Rollups via Incremental Materialized Views & TTLs:**  
   * Land raw metrics, structured logs, and trace summaries in raw `MergeTree` tables with a short table-level `TTL` (e.g., `TTL Timestamp + INTERVAL 14 DAY DELETE`).  
   * Attach **Incremental Materialized Views** backed by `AggregatingMergeTree` target tables (`TTL Timestamp + INTERVAL 2 YEAR`) that automatically compute hourly `avgState`, `maxState`, and `quantilesTDigestState(0.95, 0.99)` on insert—preserving rich dimensional columns at 10x–30x ZSTD/LZ4 columnar compression.  
3. **Grafana Visualization:**  
   * Install the official **ClickHouse Data Source plugin for Grafana (v4+)**, which supports SQL time-series queries as well as native OTel log and trace exploration directly inside Grafana dashboards.

## **Pros & Cons**

* **Pros:** Unmatched query speed over billions of rows; retains high-cardinality attributes across metrics, logs, and traces in one store; automatic SQL-driven downsampling via Materialized Views \+ TTL.  
* **Cons:** Introduces a stateful database cluster to operate, back up, and tune; engineers write SQL rather than `PromQL` for capacity dashboards.

---

# **6\. Option 3: Native Downsampling TSDB — Thanos or VictoriaMetrics**

## **Architecture Overview**

If your primary requirement is querying all existing Prometheus metrics across 2+ years via `PromQL` without curating manual recording rules, consider a TSDB architecture designed for multi-resolution historical blocks.

## **Sub-Option 3A: Thanos (Apache 2.0)**

* **How It Works:** `thanos-compact` continuously processes TSDB blocks in object storage to generate **5-minute resolution blocks** (for data older than 40 hours) and **1-hour resolution blocks** (for data older than 10 days), storing `min`, `max`, `sum`, and `count` aggrs inside each downsampled chunk.  
* **Grafana Behaviour:** With `max_source_resolution=auto` enabled on the Thanos Query endpoint in Grafana, a 2-year range query automatically reads the lightweight `1h` downsampled blocks rather than raw samples—preventing gateway timeouts and OOM kills.  
* **Migration Caveat:** Mimir cannot read Thanos downsampled blocks (`meta.json` non-zero resolution), though Thanos can read standard 2-hour raw TSDB blocks shipped from Prometheus or Alloy sidecars.

## **Sub-Option 3B: VictoriaMetrics**

* **How It Works:** VictoriaMetrics offers substantially lower memory consumption and higher disk compression than Mimir on multi-year full-range scans.  
* **Critical Licensing Caveat:** Automatic historical block downsampling and multiple per-filter retention policies in VictoriaMetrics are **Enterprise-only** features. In **VictoriaMetrics OSS (Apache 2.0)**, multi-year rollups must be configured at ingestion time using `vmagent` stream aggregation—making its OSS workflow functionally similar to Mimir recording rules, albeit with a lighter runtime footprint.

## **Pros & Cons**

* **Pros:** Preserves native `PromQL` compatibility across 2-year windows; Thanos eliminates manual recording rule maintenance in pure OSS.  
* **Cons:** Migrating off Mimir (or running Thanos/VictoriaMetrics alongside Mimir) duplicates TSDB operational overhead if you are heavily standardized on the Grafana LGTM ecosystem.

---

# **7\. Option 4: Object Storage Parquet Lakehouse & Predictive Modeling**

## **Architecture Overview**

`PromQL` provides `predict_linear()`, which fits simple linear regression and fails whenever capacity demand exhibits **seasonality** (weekday/weekend swings, end-of-month financial batch spikes, or annual Q4 peaks). If capacity planning requires statistical forecasting, budget modeling, and executive reporting, decouple analytical forecasting from real-time TSDBs using your existing object storage (S3, GCS, or MinIO).

## **Key Implementation Steps**

1. **Daily Parquet Snapshot Pipeline:**  
   * Run a scheduled daily job (Python/Go script querying Mimir's `/api/v1/query_range` over the prior 24 hours, or an OTel/Alloy Parquet sink) that writes daily/hourly P50, P95, Max, and Sum metrics into partitioned **Apache Parquet** files (`s3://observability-lakehouse/capacity/year=2026/month=11/...`).  
2. **Serverless Querying in Grafana:**  
   * Query Parquet datasets directly in Grafana using the **DuckDB**, **Trino**, or **AWS Athena / Google BigQuery** data source plugins—zero always-on database compute required.  
3. **Closed-Loop Predictive Series:**  
   * Run `Prophet`, `ARIMA` (`statsmodels`), or `scikit-learn` forecasting models against the 2-year Parquet history once per day, and **remote-write the forecasted capacity trajectory and exhaustion dates back into Mimir** (e.g., `capacity_forecast_cpu_cores{horizon="90d"}`) so teams view historical rollups and future saturation thresholds side-by-side in Grafana.

## **Pros & Cons**

* **Pros:** Lowest possible storage and compute cost; unlocks seasonal ML forecasting and finops unit-economics joins (e.g., joining cloud billing CSV/Parquet exports with cluster utilization).  
* **Cons:** Batch-oriented (hourly/daily freshness rather than real-time); requires maintaining a lightweight ETL/forecasting job.

---

# **8\. Decision Framework & Recommended Next Steps**

## **Which Option Should You Choose?**

* **Choose Option 1 (Multi-Tenant Mimir Rollups)** as your **default baseline** if your capacity questions revolve around known infrastructure and service KPIs (cluster CPU/memory headroom, storage growth, network throughput, service RPS/latency) and you want zero new infrastructure.  
* **Choose Option 2 (ClickHouse Sidecar)** if capacity planning requires **high-cardinality attribution** across logs, traces, and metrics (e.g., per-customer, per-tenant, or per-endpoint resource growth) over 24 months.  
* **Choose Option 3A (Thanos)** only if you want arbitrary `PromQL` queries across every scraped metric over 2 years without curating recording rules and are willing to swap or supplement Mimir.  
* **Layer Option 4 (Parquet \+ Python Forecasting)** on top of Option 1 or Option 2 once you move from *visualizing historical 2-year trends* to *automated seasonal exhaustion forecasting*.

## **Recommended Phased Rollout (Low-Risk Path)**

1. **Week 1 (Immediate Relief):** Route Grafana through Mimir `query-frontend` with `split_queries_by_interval: 24h` and results caching; enforce `Max data points = 1200` and `Min step = 1h` on long-range Grafana dashboards.  
2. **Week 2 (Signal Consolidation):** Enable `otelcol.connector.spanmetrics` in Grafana Alloy and Loki Ruler recording rules so trace and log volume/latency metrics land in Mimir; cap Loki and Tempo retention to operational windows (14–30 days).  
3. **Week 3 (Multi-Tenant Tiering):** Provision a `capacity` tenant in Mimir (`730d` retention), deploy 1-hour `avg`/`max`/`p95` recording rules stripping ephemeral pod labels, and backfill existing blocks where available.  
4. **Phase 2 (Optional Analytical Expansion):** If high-cardinality historical slicing or seasonal ML forecasting is required, tee Alloy to ClickHouse (Option 2\) or schedule daily Parquet exports for statistical modeling (Option 4).

