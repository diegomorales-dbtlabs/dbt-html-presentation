# dbt Cloud Platform Knowledge

Reference for generating accurate, production-quality code examples and architecture slides in SA workshop decks. Use this whenever your slides touch a specific dbt Cloud feature.

---

## Table of Contents

1. [dbt Cloud Overview](#1-dbt-cloud-overview)
2. [dbt Cloud IDE](#2-dbt-cloud-ide)
3. [Jobs and Scheduling](#3-jobs-and-scheduling)
4. [CI/CD and Slim CI](#4-cicd-and-slim-ci)
5. [Environments](#5-environments)
6. [dbt Semantic Layer](#6-dbt-semantic-layer)
7. [dbt Explorer and Discovery API](#7-dbt-explorer-and-discovery-api)
8. [dbt Mesh and Cross-Project Refs](#8-dbt-mesh-and-cross-project-refs)
9. [Model Materialization Strategies](#9-model-materialization-strategies)
10. [Testing and Data Quality](#10-testing-and-data-quality)
11. [Documentation and Governance](#11-documentation-and-governance)
12. [Macros and Jinja](#12-macros-and-jinja)
13. [Source Freshness](#13-source-freshness)
14. [Project Structure Conventions](#14-project-structure-conventions)
15. [Common Stack Integrations](#15-common-stack-integrations)

---

## 1. dbt Cloud Overview

dbt Cloud is the managed platform for running dbt. Key differentiators vs dbt Core:

- Managed environments and credentials (no infra to manage)
- Browser-based IDE with git integration, auto-complete, lineage preview
- Job scheduler with triggers, notifications, SLAs
- Semantic Layer (MetricFlow) with JDBC endpoint
- dbt Explorer for cross-project lineage, column-level lineage, freshness
- dbt Mesh for multi-project architectures
- Role-based access control (RBAC), SSO, audit logs
- dbt Cloud CLI for local dev against cloud environments

**Pricing tiers:** Developer (free), Team, Enterprise. Mesh and Semantic Layer are Enterprise features.

---

## 2. dbt Cloud IDE

The browser-based development experience. No local setup required.

**Features:**
- Full git workflow: branch, commit, PR from browser
- Auto-complete for model names, column names, macros
- Lineage panel (DAG view, filter by node type)
- SQL preview: compile → run → results inline
- Format on save (sqlfmt)
- File tree, version history

**Development workflow:**
```
Create branch → edit models → dbt build (in IDE) → review results → commit → open PR → CI runs → merge
```

**Key difference for demos:** The IDE uses a personal development environment backed by a dedicated schema (e.g., `dbt_jsmith`). Production runs in a separate environment on a separate schema/database.

---

## 3. Jobs and Scheduling

Jobs are the unit of orchestration in dbt Cloud. Each job runs a set of dbt commands against a target environment.

**Job types:**
- **Deploy Job** — production runs on a schedule or triggered via API/webhook
- **CI Job** — triggered by pull request, runs against a temporary schema
- **Merge Job** — runs after PR merge (optional, for cache warming etc.)

**Common deploy job command sequence:**
```bash
dbt source freshness
dbt build --select state:modified+
dbt test --select source:*
```

**Job configuration (relevant fields):**
```yaml
# Set in dbt Cloud UI — not a file, but useful to know for architecture slides
environment: production
target_name: prod
dbt_version: "1.8"
threads: 4
commands:
  - dbt build
run_generate_sources: true
generate_docs: true
```

**Triggering options:**
- Cron schedule (e.g., `0 6 * * *` = 6am daily)
- API trigger (POST `/api/v2/accounts/{account_id}/jobs/{job_id}/run/`)
- After another job completes (job chaining)
- Webhooks from Fivetran, Airflow, Prefect, etc.

**Notifications:** Email, Slack webhook on job start/success/failure/warning.

---

## 4. CI/CD and Slim CI

**Slim CI** is the pattern of running only the models that changed in a PR, using `state:modified+`.

**How it works:**
1. PR opened → CI job triggered via webhook from GitHub/GitLab/ADO
2. dbt Cloud clones the branch
3. dbt compiles against a **deferred environment** (typically production) — uses prod's `manifest.json` to know what "current state" looks like
4. Only models modified in the PR (and their downstream descendants) are built into a temporary schema
5. Tests run on those models
6. Job result is posted back to the PR as a status check

**The key command:**
```bash
dbt build \
  --select state:modified+ \
  --defer \
  --state /path/to/prod/manifest
```

**Deferral:** When a model is NOT in scope for this CI run, dbt reads its data from the production schema instead of rebuilding it. This means CI tests can still join against full production data without rebuilding everything.

**Temporary schemas:** CI runs land in schemas like `dbt_cloud_pr_123_456` (auto-cleaned after merge/close).

**Architecture slide talking points:**
- Before Slim CI: every PR rebuilds everything → 45 min CI runs
- After Slim CI: only changed models → 3–8 min CI runs
- Deferred state means no data quality gap in CI testing

---

## 5. Environments

Environments define *where* dbt runs (warehouse credentials, schema, target name).

**Typical setup:**
```
Development env  → personal schemas (dbt_<name>), used by IDE
Staging/QA env   → shared staging schema, used by PR/CI jobs
Production env   → production schema/database, used by deploy jobs
```

**Environment-level configs:**
```yaml
# profiles.yml (Core) equivalent — in dbt Cloud this is configured in the UI
# but code can reference {{ target.name }} to branch behavior

{% if target.name == 'prod' %}
  database: analytics_prod
  schema: marts
{% else %}
  database: analytics_dev
  schema: dbt_{{ env_var('DBT_USER', 'unknown') }}
{% endif %}
```

**Custom environment variables:** Set at environment level, job level, or runtime. Referenced in code as `{{ env_var('MY_VAR') }}`.

---

## 6. dbt Semantic Layer

The Semantic Layer lets you define metrics once in dbt and query them from any BI tool via JDBC/ADBC or the GraphQL API.

**MetricFlow** is the underlying engine (open source, ships with dbt 1.6+).

**Semantic model definition:**
```yaml
# models/semantics/orders.yml
semantic_models:
  - name: orders
    description: "One row per order"
    model: ref('fct_orders')
    defaults:
      agg_time_dimension: ordered_at

    entities:
      - name: order
        type: primary
        expr: order_id
      - name: customer
        type: foreign
        expr: customer_id

    dimensions:
      - name: ordered_at
        type: time
        type_params:
          time_granularity: day
      - name: order_status
        type: categorical

    measures:
      - name: order_count
        agg: count
        expr: order_id
      - name: revenue
        agg: sum
        expr: order_total
```

**Metric definition:**
```yaml
metrics:
  - name: revenue
    label: Revenue
    type: simple
    type_params:
      measure: revenue

  - name: revenue_mom
    label: Revenue MoM Growth
    type: derived
    type_params:
      expr: (revenue - revenue_prev_month) / revenue_prev_month
      metrics:
        - name: revenue
        - name: revenue
          alias: revenue_prev_month
          offset_window: 1 month
```

**Querying via CLI:**
```bash
mf query \
  --metrics revenue,order_count \
  --group-by metric_time__month,order_status \
  --limit 10
```

**Supported query surfaces:**
- dbt Cloud JDBC endpoint (Tableau, Looker, Mode, Excel via JDBC)
- Google Sheets connector
- Python SDK (`dbt-sl-sdk`)
- GraphQL API

**Architecture slide talking point:** The Semantic Layer eliminates metric fan-out — instead of every analyst re-implementing "revenue" differently in every dashboard, there's a single definition that all tools query.

---

## 7. dbt Explorer and Discovery API

**dbt Explorer** is the production-grade lineage and documentation surface in dbt Cloud.

**Features:**
- Full DAG with source → model → exposure lineage
- Column-level lineage (shows exactly which upstream column flows into which downstream column)
- Model health: last run status, test pass/fail, source freshness
- Natural language search across model names, descriptions, column names
- Exposure tracking (which dashboards depend on this model?)
- Filter lineage by: model type, status, tag, schema, database

**Discovery API** is the underlying GraphQL API that powers Explorer. SAs and customers can query it directly.

```graphql
query ModelDetails {
  models(filter: { projectId: 123 }) {
    name
    description
    executionInfo {
      lastRunStatus
      lastRunId
    }
    tests {
      name
      status
    }
    parents {
      ... on ModelNode {
        name
      }
      ... on SourceNode {
        name
        sourceName
        freshnessStatus
      }
    }
  }
}
```

**Architecture slide talking point:** Explorer replaces ad-hoc lineage diagrams in Confluence. When something breaks in production, the on-call analyst can go to Explorer, see which upstream source went stale, and which downstream dashboards are affected — without opening a terminal.

---

## 8. dbt Mesh and Cross-Project Refs

**dbt Mesh** allows multiple dbt projects to share models across project boundaries. Enterprise feature.

**Use cases:**
- Platform team owns `foundation` project (raw → staging)
- Domain teams own `finance`, `marketing`, `product` projects that reference foundation models
- Each project has independent deploy schedule, ownership, and permissions

**Cross-project ref syntax:**
```sql
-- In the finance project, referencing a model from the foundation project
select *
from {{ ref('foundation', 'dim_customers') }}
```

**Public vs private models:**
```yaml
# dbt_project.yml in the foundation project
models:
  foundation:
    staging:
      +access: private    # only usable within this project
    marts:
      +access: public     # available to downstream projects
```

**Model contracts (enforce schema stability for public models):**
```yaml
models:
  - name: dim_customers
    access: public
    config:
      contract:
        enforced: true
    columns:
      - name: customer_id
        data_type: bigint
        constraints:
          - type: not_null
          - type: primary_key
      - name: email
        data_type: varchar
```

**Versioning public models:**
```yaml
models:
  - name: dim_customers
    latest_version: 2
    versions:
      - v: 1
        defined_in: dim_customers_v1
      - v: 2
```

**Architecture pattern:**
```
[Raw Layer Project]  →  [Foundation Project]  →  [Finance Project]
     (Fivetran)          dim_*, fct_base_*         fct_revenue, fct_arr
                         access: public            depends on foundation
```

---

## 9. Model Materialization Strategies

### Table
Rebuilt from scratch every run. Use for small-medium models where freshness > compute cost.
```sql
{{ config(materialized='table') }}
select ...
```

### View
Computed at query time. Use for staging models and lightweight transformations.
```sql
{{ config(materialized='view') }}
select ...
```

### Incremental
Appends or merges only new/changed rows. Critical for large event tables.

```sql
{{ config(
    materialized='incremental',
    unique_key='event_id',
    incremental_strategy='merge',   -- or 'append', 'delete+insert', 'insert_overwrite'
    on_schema_change='sync_all_columns'
) }}

select
    event_id,
    user_id,
    event_type,
    occurred_at
from {{ source('app', 'events') }}

{% if is_incremental() %}
    where occurred_at > (select max(occurred_at) from {{ this }})
{% endif %}
```

**Incremental strategies by warehouse:**
| Strategy | Snowflake | BigQuery | Redshift | Databricks |
|---|---|---|---|---|
| `merge` | ✅ default | ✅ | ✅ | ✅ |
| `append` | ✅ | ✅ | ✅ | ✅ |
| `delete+insert` | ✅ | ✅ | ✅ | ✅ |
| `insert_overwrite` | ❌ | ✅ partition | ❌ | ✅ |
| `microbatch` | ✅ 1.9+ | ✅ 1.9+ | ✅ 1.9+ | ✅ 1.9+ |

**Microbatch (dbt 1.9+):** Event-time-based incremental that processes data in configurable time windows. Ideal for backfills and late-arriving data.
```sql
{{ config(
    materialized='incremental',
    incremental_strategy='microbatch',
    event_time='occurred_at',
    begin='2024-01-01',
    batch_size='day'
) }}
```

### Snapshot
Type-2 SCD — tracks row-level changes over time with `dbt_valid_from` / `dbt_valid_to`.

```sql
-- snapshots/snap_customers.sql
{% snapshot snap_customers %}
{{ config(
    target_schema='snapshots',
    unique_key='customer_id',
    strategy='timestamp',
    updated_at='updated_at'
) }}

select * from {{ source('crm', 'customers') }}

{% endsnapshot %}
```

Result columns added by dbt: `dbt_scd_id`, `dbt_updated_at`, `dbt_valid_from`, `dbt_valid_to`.

### Ephemeral
CTE — never materializes to warehouse. Used to modularize complex logic without table overhead.
```sql
{{ config(materialized='ephemeral') }}
```

---

## 10. Testing and Data Quality

### Generic Tests (schema.yml)
```yaml
models:
  - name: fct_orders
    columns:
      - name: order_id
        tests:
          - not_null
          - unique
      - name: customer_id
        tests:
          - not_null
          - relationships:
              to: ref('dim_customers')
              field: customer_id
      - name: status
        tests:
          - accepted_values:
              values: ['placed', 'shipped', 'delivered', 'cancelled']
```

### Singular Tests
```sql
-- tests/assert_order_totals_positive.sql
select order_id
from {{ ref('fct_orders') }}
where order_total <= 0
-- returns rows = test fails
```

### Unit Tests (dbt 1.8+)
Test model logic with mocked input data, without hitting the warehouse.
```yaml
unit_tests:
  - name: test_order_total_calculation
    model: fct_orders
    given:
      - input: ref('stg_orders')
        rows:
          - {order_id: 1, subtotal: 100, discount: 10, tax: 9}
          - {order_id: 2, subtotal: 50, discount: 0, tax: 5}
    expect:
      rows:
        - {order_id: 1, order_total: 99}
        - {order_id: 2, order_total: 55}
```

### dbt-expectations (community package)
Common extras: `expect_column_values_to_be_between`, `expect_row_count_to_be_between`, `expect_column_proportion_of_unique_values_to_be_between`.

### Test severity
```yaml
tests:
  - not_null:
      severity: warn   # warn instead of fail
      config:
        warn_if: ">10"
        error_if: ">100"
```

---

## 11. Documentation and Governance

### Model docs
```yaml
models:
  - name: fct_orders
    description: >
      One row per order. Includes all order statuses.
      Updated daily from the orders source system.
    columns:
      - name: order_id
        description: Surrogate key. Unique identifier for each order.
      - name: order_total
        description: >
          Total order value in USD after discounts and before tax.
          Computed as subtotal - discount_amount.
```

### Reusable doc blocks
```markdown
<!-- models/docs.md -->
{% docs order_total %}
Total order value in USD after discounts and before tax.
{% enddocs %}
```
```yaml
columns:
  - name: order_total
    description: "{{ doc('order_total') }}"
```

### Tags
```yaml
models:
  - name: fct_orders
    config:
      tags: ['finance', 'daily', 'tier-1']
```

### Meta
```yaml
models:
  - name: fct_orders
    config:
      meta:
        owner: "data-platform@company.com"
        sla: "6am UTC"
        pii: false
```

### Generating and serving docs
```bash
dbt docs generate   # builds catalog.json + manifest.json
dbt docs serve      # local server at localhost:8080
```
In dbt Cloud: docs auto-publish to Explorer after each production job run (if `generate_docs: true` in job config).

---

## 12. Macros and Jinja

### Basic macro
```sql
-- macros/cents_to_dollars.sql
{% macro cents_to_dollars(column_name) %}
    ({{ column_name }} / 100.0)
{% endmacro %}

-- usage in a model
select
    order_id,
    {{ cents_to_dollars('order_total_cents') }} as order_total
from {{ ref('stg_orders') }}
```

### Macro with default args
```sql
{% macro limit_rows(n=100) %}
    {% if target.name != 'prod' %}
        limit {{ n }}
    {% endif %}
{% endmacro %}
```

### Audit columns macro (common workshop pattern)
```sql
-- macros/audit_columns.sql
{% macro audit_columns() %}
    current_timestamp() as dbt_updated_at,
    '{{ invocation_id }}' as dbt_invocation_id,
    '{{ this }}' as dbt_model_name
{% endmacro %}

-- usage
select
    order_id,
    customer_id,
    {{ audit_columns() }}
from {{ ref('stg_orders') }}
```

### generate_schema_name (common override)
```sql
-- macros/generate_schema_name.sql
{% macro generate_schema_name(custom_schema_name, node) -%}
    {%- set default_schema = target.schema -%}
    {%- if custom_schema_name is none -%}
        {{ default_schema }}
    {%- else -%}
        {{ default_schema }}_{{ custom_schema_name | trim }}
    {%- endif -%}
{%- endmacro %}
```

### dbt_utils package (commonly referenced)
```yaml
# packages.yml
packages:
  - package: dbt-labs/dbt_utils
    version: [">=1.0.0", "<2.0.0"]
```
Useful macros: `dbt_utils.generate_surrogate_key()`, `dbt_utils.star()`, `dbt_utils.unpivot()`, `dbt_utils.date_spine()`.

```sql
-- surrogate key example
select
    {{ dbt_utils.generate_surrogate_key(['order_id', 'line_item_id']) }} as line_item_sk,
    order_id,
    line_item_id,
    product_id,
    quantity
from {{ ref('stg_order_line_items') }}
```

---

## 13. Source Freshness

Define SLAs on source data and fail jobs early if sources are stale.

```yaml
# models/staging/sources.yml
sources:
  - name: raw
    database: raw
    schema: public
    freshness:
      warn_after: {count: 12, period: hour}
      error_after: {count: 24, period: hour}
    loaded_at_field: _fivetran_synced

    tables:
      - name: orders
        freshness:
          warn_after: {count: 6, period: hour}
          error_after: {count: 12, period: hour}
      - name: customers
        # inherits source-level freshness
      - name: events
        freshness: null  # no freshness check for this table
```

**Running freshness:**
```bash
dbt source freshness
dbt source freshness --select source:raw.orders
```

**In dbt Cloud Explorer:** Freshness status shown inline on source nodes — green (pass), yellow (warn), red (error), grey (never checked).

---

## 14. Project Structure Conventions

The Kimball-inspired 3-layer structure used by most dbt projects:

```
models/
├── staging/           # 1:1 with sources. Rename, recast, light cleaning only.
│   ├── shopify/
│   │   ├── _shopify__sources.yml
│   │   ├── _shopify__models.yml
│   │   ├── stg_shopify__orders.sql
│   │   └── stg_shopify__customers.sql
│   └── stripe/
│       ├── _stripe__sources.yml
│       └── stg_stripe__payments.sql
├── intermediate/      # Business logic. Not exposed to BI. Joins, pivots.
│   ├── finance/
│   │   └── int_orders_with_payments.sql
│   └── marketing/
│       └── int_sessions_attributed.sql
└── marts/             # Final consumer-facing models. Fact and dim tables.
    ├── finance/
    │   ├── _finance__models.yml
    │   ├── fct_orders.sql
    │   └── dim_customers.sql
    └── marketing/
        ├── fct_sessions.sql
        └── fct_conversions.sql
```

**Naming conventions:**
- `stg_<source>__<entity>` — staging (double underscore = source prefix separator)
- `int_<description>` — intermediate
- `fct_<event>` — fact tables (event grain, e.g., `fct_orders`, `fct_page_views`)
- `dim_<entity>` — dimension tables (entity grain, e.g., `dim_customers`, `dim_products`)
- `snap_<entity>` — snapshots

**dbt_project.yml materialization defaults:**
```yaml
models:
  my_project:
    staging:
      +materialized: view
      +schema: staging
    intermediate:
      +materialized: ephemeral
    marts:
      +materialized: table
      +schema: marts
```

---

## 15. Common Stack Integrations

### Ingestion layer (sources)
| Tool | Integration | Notes |
|---|---|---|
| Fivetran | Webhook triggers dbt Cloud job | Most common. Fivetran sends POST on sync complete |
| Airbyte | API trigger or Airflow operator | Self-hosted or Airbyte Cloud |
| AWS DMS | Lands in S3 or RDS → source | CDC use cases |
| Kafka / Confluent | Lands in Snowflake via Kafka connector | Near-real-time events |

### Orchestration
| Tool | Pattern |
|---|---|
| dbt Cloud Scheduler | Native, simplest. Cron + API triggers |
| Airflow | `DbtCloudRunJobOperator` from `apache-airflow-providers-dbt-cloud` |
| Prefect | `DbtCloudJob` block |
| Dagster | `dbt_cloud_resource`, asset-based integration |

**Airflow operator example:**
```python
from airflow.providers.dbt.cloud.operators.dbt import DbtCloudRunJobOperator

run_dbt_job = DbtCloudRunJobOperator(
    task_id="run_dbt_production_job",
    job_id=12345,
    dbt_cloud_conn_id="dbt_cloud_default",
    check_interval=10,
    timeout=300,
)
```

### BI layer
| Tool | Connection type | Notes |
|---|---|---|
| Tableau | Direct warehouse or Semantic Layer JDBC | SL available via dbt Cloud JDBC endpoint |
| Power BI | Direct warehouse or Semantic Layer ADBC | |
| Looker | LookML on warehouse | Can reference dbt model names in LookML `sql_table_name` |
| Metabase | Direct warehouse | Simple, popular with smaller teams |
| Mode | Direct warehouse | Analyst-focused, SQL-heavy |
| ThoughtSpot | Semantic Layer JDBC | |

### Reverse ETL
Common pattern: dbt marts → Census or Hightouch → CRM/Salesforce/Marketo

---

## Code Patterns Quick Reference

### Pattern: Staging model
```sql
-- models/staging/shopify/stg_shopify__orders.sql
with source as (
    select * from {{ source('shopify', 'orders') }}
),

renamed as (
    select
        id                      as order_id,
        customer_id,
        created_at              as ordered_at,
        financial_status        as payment_status,
        fulfillment_status,
        total_price_usd         as order_total,
        _fivetran_synced        as _loaded_at
    from source
)

select * from renamed
```

### Pattern: Fact table with surrogate key
```sql
-- models/marts/finance/fct_orders.sql
with orders as (
    select * from {{ ref('stg_shopify__orders') }}
),

payments as (
    select * from {{ ref('int_orders_with_payments') }}
),

final as (
    select
        {{ dbt_utils.generate_surrogate_key(['orders.order_id']) }} as order_sk,
        orders.order_id,
        orders.customer_id,
        orders.ordered_at,
        orders.order_total,
        payments.payment_method,
        payments.amount_paid,
        orders.fulfillment_status
    from orders
    left join payments using (order_id)
)

select * from final
```

### Pattern: SCD Type 2 dimension from snapshot
```sql
-- models/marts/finance/dim_customers.sql
with snapshot as (
    select * from {{ ref('snap_customers') }}
),

final as (
    select
        {{ dbt_utils.generate_surrogate_key(['customer_id', 'dbt_valid_from']) }} as customer_sk,
        customer_id,
        email,
        plan_tier,
        dbt_valid_from,
        dbt_valid_to,
        case when dbt_valid_to is null then true else false end as is_current
    from snapshot
)

select * from final
```

### Pattern: Environment-conditional logic
```sql
-- Only apply row limit in dev/staging, not prod
select *
from {{ ref('stg_events') }}
{% if target.name != 'prod' %}
limit 10000
{% endif %}
```
