# dbt Platform Implementation Guide

This guide provides comprehensive documentation for implementing a modern data platform using dbt. It covers architecture patterns, governance guardrails, and standardized workflows for data transformation.

---

## 1. Usability & Developer Experience

### 1.1 User Interface & Exploration

**Feature:** dbt Cloud IDE & Explorer

The platform provides a browser-based development environment:
*   **IDE:** A full SQL editor for developing and testing models (e.g., `models/marts/core/fct_orders.sql`)
*   **Explorer:** A visual lineage graph that traces data flow from staging models through marts to downstream exposures (dashboards, reports)
    *   Example flow: `stg_orders` → `fct_orders` → `Looker Dashboard`

---

### 1.2 Version Control Integration

**Feature:** Git Integration

The platform integrates directly with Git providers (GitHub, GitLab, Azure DevOps):
*   Developers can Commit, Push, and Open Pull Requests directly from the IDE
*   All changes flow through code review before reaching production
*   Branch-based development isolates work-in-progress from stable code

---

### 1.3 Parallel Development & Environment Isolation

**Feature:** Cloud IDE Branches & CI Jobs

Each developer works in an isolated environment to prevent conflicts:
*   **Private Schemas:** Each developer gets a dedicated schema (e.g., `dbt_jsmith_dev`) configured via `profiles.yml`. This ensures that running models doesn't overwrite production data or another developer's work.
*   **CI Jobs:** When a Pull Request is opened, a Continuous Integration (CI) job runs in a temporary schema to validate that changes build and pass tests without side effects.

---

### 1.4 Governance: Contracts, Mesh & Model Versions

**Feature:** Contracts & Service Mesh

The platform enforces governance through explicit configurations:
*   **Service Mesh:** Models are configured with `access: public` and `group: data_team` to define clear interfaces between data domains
*   **Contracts:** Enabling `contract: enforced: true` on a model validates that its output exactly matches the YAML definition (column names, data types, order) at build time

#### Model Versions (API-like Governance)

dbt supports versioning for models, allowing breaking changes to be introduced safely. Multiple versions of a model can exist simultaneously in production.

**Configuration Example:**
```yaml
versions:
  - v: 1
    columns:
      - include: all
        exclude: [is_high_value, is_mid_value, is_low_value]
    deprecation_date: 2024-08-31 00:00:00+00:00
  - v: 2
    columns:
      - include: all
        exclude: [tier_name]
latest_version: 2
```

**How Model Versions Work:**
*   Model versions work like API versions
*   Both v1 and v2 of a model (e.g., `dim_customers`) live in production simultaneously
*   v1 is deprecated (notice the `deprecation_date`) but still available for consumers who haven't migrated yet
*   The `latest_version: 2` flag explicitly marks which version is current
*   dbt's built-in `version:latest` selector targets only current versions - useful for CI/CD
*   The comma in `dim_customers,version:latest` means AND (intersection) - giving just the latest version of that specific model
*   This allows downstream consumers to migrate at their own pace without breaking changes - critical for data contract governance
*   Notice how v2 excludes `tier_name` but includes the new `is_*_value` columns - this is a breaking change handled gracefully through versioning

**Version Selection Commands:**

Build all versions by default:
```bash
dbt build -s dim_customers
# → builds BOTH v1 and v2 (intentional for production coexistence)
```

Build only the latest version of everything:
```bash
dbt build -s version:latest
# → builds only v2 of all versioned models
```

Build only the latest version of one model:
```bash
dbt build -s dim_customers,version:latest
# → selects dim_customers filtered to latest version (comma syntax)

dbt build -s dim_customers.v2
# → dot notation if you know the version number
```

Build specific version:
```bash
dbt build -s dim_customers.v1
# → targets the deprecated v1

dbt build -s dim_customers_v1
# → underscore notation (alternative)
```

Exclude old/prerelease versions:
```bash
dbt build -s dim_customers --exclude version:old version:prerelease
# → build all non-deprecated versions
```

CI/State selection with version filters:
```bash
dbt build -s state:modified.body+ --exclude version:old version:prerelease
# → only build modified models and downstream, excluding deprecated
# Note: `-s` is shorthand for `--select`
```

---

### 1.5 AI Assistance

**Feature:** dbt Cloud Copilot (if enabled)

If enabled in the environment, dbt Cloud Copilot features assist with:
*   Generating documentation for models and columns
*   Fixing SQL syntax errors
*   Suggesting optimizations

---

## 2. Data Flow Patterns & Guardrails

### Pattern A: Batch File Ingestion (S3 → Warehouse)

**Scenario:** Files arrive in S3 and need to be transformed, deduplicated, and merged incrementally.

**Core Guardrails:** `file_path`, `run_id`, `idempotent MERGE`, `SCD-2`

---

#### 2.1 Landing / S3 External Tables

Instead of ETL-ing raw files into tables, use the "Data Lakehouse" pattern (schema-on-read) via the `dbt_external_tables` package.

**Prerequisites:**

1.  **Package Installation:** Include `dbt_external_tables` in `packages.yml`
    *   Reference: [dbt_external_tables on dbt Hub](https://hub.getdbt.com/dbt-labs/dbt_external_tables/latest/)
2.  **Install dependencies:** Run `dbt deps` to download the package
3.  **Snowflake Stage Creation:** Create a stage pointing to your S3 bucket:
    ```sql
    -- Make sure you're in the right database and schema
    USE DATABASE ANALYTICS;
    USE SCHEMA YOUR_SCHEMA;

    -- Create the stage pointing to your S3 bucket
    CREATE OR REPLACE STAGE s3_data_stage 
      URL='s3://your-bucket-name/'
      FILE_FORMAT = (TYPE=JSON STRIP_OUTER_ARRAY=TRUE);
    ```

**Source Definition:**

Define an external source in your YAML configuration:
```yaml
external:
  location: "@s3_data_stage"
  file_format: "(type=json strip_outer_array=true)"
  auto_refresh: false
  pattern: 'accounts.json'
```

**Key Configuration Elements:**
*   `location`: Points to the S3 stage
*   `file_format`: Tells Snowflake how to parse the JSON
*   `pattern`: Filters which files to include
*   Columns are fully defined with data types and descriptions

**Execution Commands:**

Create a specific external table:
```bash
# Target only a specific source
dbt run-operation stage_external_sources --args "select: salesforce_raw"
```

With full refresh (create or replace):
```bash
# Create or replace the external table
dbt run-operation stage_external_sources --args "select: salesforce_raw" --vars "ext_full_refresh: true"
```

Create all external tables (if all stages exist):
```bash
# Iterate through all external sources
dbt run-operation stage_external_sources --vars "ext_full_refresh: true"
```

Verify the external table was created:
```sql
-- Query the external table directly
SELECT * FROM ANALYTICS.YOUR_SCHEMA.accounts LIMIT 10;

-- Or use it in a dbt model
SELECT * FROM {{ source('salesforce_raw', 'accounts') }}
```

**Downstream Usage:**
*   Downstream models can reference this with `{{ source('salesforce_raw', 'accounts') }}` just like any other source
*   No ETL required - the data stays in S3, Snowflake queries it on-demand
*   This enables the "Data Lakehouse" pattern: schema-on-read from S3 files

---

#### 2.2 Idempotent Merge (Full Refresh)

If business logic changes, you can rebuild history cleanly using the full refresh flag.

**Command:**
```bash
dbt run --full-refresh --select inc_orders
```

This flag drops the table and rebuilds it from scratch, ensuring history is clean if business logic changes.

---

#### 2.3 Incremental Strategies

Performance can be tuned by choosing the right incremental strategy:
*   **Merge Strategy:** Standard for updates. Updates existing records and inserts new ones.
*   **Delete+Insert Strategy:** Faster for large batches. Deletes entire partition, then inserts all new data.

---

#### 2.4 Watermark Pattern (High-Watermark Incremental)

The watermark pattern processes only rows newer than the last batch.

**Implementation:**
```sql
where modified_at > (select max(modified_at) from {{ this }})
```

**What is a Watermark?**
A watermark is like a bookmark that tracks where you left off. Instead of reprocessing millions of rows, you only grab data above that mark.

**Breaking down the pattern:**
*   `max(modified_at)` = The highest (most recent) timestamp processed so far - this is the watermark
*   `modified_at >` = Only get records newer than the watermark
*   `from {{ this }}` = Look at the existing table to find what's already been processed

---

#### 2.5 SCD-2 (Slowly Changing Dimensions / History Tracking)

dbt Snapshots automate Type 2 history tracking (preserving history of changes).

**Two Approaches to Snapshots:**
*   **SQL-based (Traditional):** Defined in `.sql` files in the `snapshots/` directory
*   **YAML-based (Modern):** Defined in `snapshots.yml`

**Running Snapshots:**
```bash
# Run all snapshots
dbt snapshot

# Run specific snapshot
dbt snapshot --select orders_snapshot

# Run multiple specific snapshots
dbt snapshot --select demo_snapshot_timestamp demo_snapshot_check
```

**Snapshot Strategies:**
*   **Timestamp Strategy (Watermark):** Uses an `updated_at` column to detect changes
*   **Check Strategy (Hash-diff):** Compares specific columns (or all columns) to detect changes using a hash

**How it works:**
1.  Run `dbt seed` + `dbt snapshot`
2.  Modify the source data (e.g., change status from 'pending' → 'shipped')
3.  Re-run snapshot - dbt automatically closes the old record and creates a new one

dbt automatically manages standard metadata columns:
*   `dbt_valid_from`: When this version of the record became active
*   `dbt_valid_to`: When this version was superseded (NULL if current)
*   `dbt_updated_at`: Timestamp of the snapshot run

---

#### 2.6 Surrogate Keys - Macro-Based Generation

Surrogate keys ensure uniqueness for composite primary keys.

**What are Surrogate Keys?**
*   Synthetic keys generated from natural business keys (e.g., order_key + line_number)
*   Ensures uniqueness in many-to-many relationships (e.g., parts supplied by multiple suppliers)
*   Provides stable, hash-based identifiers that don't change even if source system keys change

**How dbt Generates Them:**

Use the `dbt_utils.generate_surrogate_key` macro:
```sql
{{ dbt_utils.generate_surrogate_key(
    ['l_orderkey', 
    'l_linenumber']) }}
        as order_item_key,
```

*   This macro from `dbt_utils` creates a deterministic MD5 hash of the composite key
*   **Why MD5?** Consistent across runs, human-readable (no integers), portable across warehouses

**Testing Surrogate Keys (Data Quality Guardrail):**

Define tests on the surrogate key in YAML:
```yaml
- name: order_item_key
  description: 'surrogate key for order line items'
  data_tests:
    - unique        # ← Ensures no duplicates
    - not_null      # ← Ensures key always generated
```

**Running Tests:**
```bash
dbt test -s stg_line_items
```
If the key generation fails or produces duplicates, the test fails BEFORE data gets to the warehouse.

**Storing Test Failures for Analysis (Advanced Pattern):**

**What is `store_failures`?**
*   Instead of just passing/failing tests, dbt can save the actual failing rows to a table
*   Critical for data quality teams to investigate WHY tests failed
*   Creates a table with the exact records that violated the test

**How to Enable (Two Approaches):**

**Option 1: Project-Level (All Tests)** - Add to `dbt_project.yml`:
```yaml
tests:
  +store_failures: true
  +schema: test_failures  # Optional: separate schema for failure tables
```

**Option 2: Test-Level (Specific Tests)** - In YAML:
```yaml
- name: order_item_key
  data_tests:
    - unique:
        config:
          store_failures: true
          severity: warn  # Allow pipeline to continue
```

**Running with Store Failures:**
```bash
# Run tests and store failures in tables
dbt test -s stg_line_items --store-failures

# Or use dbt build (runs + tests in one command)
dbt build -s stg_line_items --store-failures
```

**Inspecting Failure Tables:**

Failed tests create tables with naming convention: `{schema}.unique_{model}_{column}`

Query to see duplicate records:
```sql
SELECT * FROM your_schema.unique_stg_line_items_order_item_key;
-- Shows the exact duplicate order_item_key values
```

**Advanced: Centralized Test Failures**

A custom macro can aggregate ALL test failures into single tables:
*   `test_failure_central` - current run's failures
*   `test_failure_history` - historical failures with timestamps

**Enable it:** Add to `dbt_project.yml` under `on-run-end:`:
```yaml
on-run-end:
  - "{{ centralize_test_failures(results) }}"
```

This is platform-level observability. Instead of 50 scattered test failure tables, there's one centralized view showing all data quality issues in JSON format with timestamps. Perfect for alerting and dashboards.

**Commands Summary:**
```bash
# Build the staging model with surrogate keys
dbt run -s stg_line_items

# Test the surrogate key for uniqueness and not null
dbt test -s stg_line_items

# Test with store_failures enabled (saves failing rows to tables)
dbt test -s stg_line_items --store-failures

# Or use build (run + test in one command)
dbt build -s stg_line_items --store-failures
```

**Benefits:**
*   **Maintainability:** Change composite key logic in one place (the macro)
*   **Standardization:** Platform team controls key generation, data teams just call the macro
*   **Testability:** Surrogate keys are tested like any other column (unique, not_null)
*   **Idempotency:** Same inputs always produce the same surrogate key
*   **Observability:** `store_failures` captures exact failing rows for root cause analysis

---

#### 2.7 Deduplication (Merge Strategy)

**What is Deduplication?**
*   Ensures only one version of a record exists in the warehouse, even if the source sends duplicates
*   Critical for APIs that might retry failed requests or send updated records

**How dbt Handles Dedup (via MERGE):**

Configuration:
```sql
config(
    materialized='incremental',
    unique_key='order_id',          -- Dedup key
    incremental_strategy='merge'    -- UPDATE if exists, INSERT if new
)
```

**What Happens Under the Hood:**
1.  dbt identifies new/changed records (via watermark: `where modified_at > max(modified_at)`)
2.  For each record, checks if `unique_key` exists in target table
3.  If exists → **UPDATE** the row with latest data
4.  If not → **INSERT** new row
5.  Result: No duplicates, always the latest version

**Idempotent Reprocessing:**
*   Running the model 10 times produces the same result - no duplicate `order_id` values
*   `unique_key` can be a single column OR a surrogate key (like `order_item_key`)
*   For composite keys: `unique_key=['order_key', 'line_number']` (dbt auto-generates hash)

**Commands:**
```bash
# Initial load
dbt run -s inc_orders

# Simulate new data arriving (modify raw_orders seed or table)
# Re-run - notice it only processes new records and deduplicates
dbt run -s inc_orders

# Full refresh to rebuild from scratch (idempotent)
dbt run --full-refresh -s inc_orders
```

**Alternative Dedup Patterns:**

**QUALIFY + ROW_NUMBER (Snowflake):**
```sql
select * from source
qualify row_number() over (partition by order_id order by modified_at desc) = 1
```
Keeps the most recent record for each `order_id`.

**DELETE + INSERT Strategy:**
Use `incremental_strategy='delete+insert'` for partitioned data. Deletes entire partition, then inserts all new data (faster for large batches).

---

#### 2.8 Gold Layer Aggregates (Reporting Entities)

**What is the Gold Layer?**
*   Final layer optimized for BI tools and reporting
*   Pre-aggregated metrics (revenue, counts, averages) to speed up dashboards
*   Business-friendly naming and structure (no technical jargon)

**Example 1: Simple Time-Series Aggregate**
```sql
select 
    date_trunc(MONTH, fct_order_items.order_date) as order_month,
    sum(fct_order_items.gross_item_sales_amount) as gross_revenue
from {{ ref('fct_order_items') }}
group by 1
```

**Pattern:** Time grain (month) + metric (revenue) = fast dashboard queries
**Materialized as table** for instant query performance (no runtime aggregation)

**Example 2: Dynamic Pivot Table (Advanced)**

Uses Jinja to **query the data** and build column list dynamically:
```sql
{%- call statement('result', fetch_result=True) -%}
    select ship_mode from {{ ref('fct_order_items') }} group by 1 
{%- endcall %}
{% set ship_modes = load_result('result').table.columns[0].values() %}

-- Now loop over ship_modes to create dynamic columns
{%- for ship_mode in ship_modes -%}
    sum(case when ship_mode = '{{ship_mode}}' then gross_item_sales_amount end) 
        as "{{ship_mode|replace(' ', '_')}}_amount"
{% endfor %}
```

This demonstrates 'code as configuration' - the platform team writes the template once, it adapts to new ship modes automatically without code changes.

**Exposures (Downstream Consumers):**

Define exposures in YAML to link models to downstream dashboards:
```yaml
exposures:
  - name: returned_orders
    type: dashboard
    depends_on:
      - ref('agg_returned_orders_by_month')
```

**Governance:** If someone changes the aggregate, dbt knows which dashboards might break.

**Commands:**
```bash
# Build the gold layer aggregates
dbt run -s marts.aggregates

# Or build specific aggregate
dbt run -s monthly_gross_revenue

# See what depends on this aggregate (downstream exposures)
dbt list -s monthly_gross_revenue+
```

**Gold Layer Benefits:**
*   **Performance:** Pre-aggregated = instant dashboard load times
*   **Consistency:** Single source of truth for "monthly revenue" (not calculated differently in 10 dashboards)
*   **Self-Service:** Analysts query simple, clean tables instead of complex joins
*   **Lineage:** dbt tracks which dashboards depend on which aggregates (via Exposures)

---

#### 2.9 Audit (`run_id`) - Query Tagging via Hooks

**What is Query Tagging?**
*   Instead of adding heavy metadata columns to every row, attach metadata to the query itself in Snowflake's transaction log
*   Attaches structured JSON to every query dbt runs (e.g., `dbt_run_id`)

**How it Works (The "Magic" Override) - This is a PRE-HOOK:**
*   dbt automatically looks for a macro named `set_query_tag` in your project
*   If found, it runs as a **pre-hook** at the start of every model, seed, and snapshot execution
*   Override the default to capture: environment, job ID, run ID, model name, materialization type, etc.
*   After the query runs, the tag is reset to avoid leaking metadata
*   **This is a perfect example of platform-level hooks** - applied automatically to ALL models without individual teams needing to write it

**Benefits:**
*   **Cost Attribution:** "Which dbt model is consuming the most credits?"
*   **Performance Monitoring:** Track execution time over time to catch regressions
*   **Debugging:** Link a slow query in Snowflake directly back to the dbt Cloud job
*   Zero storage overhead - metadata lives in Snowflake's query history, not your tables

---

### Pattern B: API / SaaS Incremental Pull

**Scenario:** Incremental extracts from APIs where schema drift is a risk.

**Core Guardrails:** Schema drift, Access Control, Freshness, Retries, DLQ

---

#### 2.10 Schema Drift (Hard) - Model Contracts Deep Dive

**Hard guardrail.** If the API schema drifts (e.g., a column changes type), dbt will block the run with a 'Contract Error' before corrupting the warehouse.

##### Understanding What a Contract IS

**Concept:**
*   A contract is a binding agreement between the data producer and consumers
*   It explicitly defines: column names, data types, and order
*   When `contract: enforced: true`, dbt validates the model's actual output matches the YAML definition BEFORE creating/updating the table
*   If there's a mismatch → **BUILD FAILS** (this is the protection!)

**Contract Configuration:**
```yaml
models:
  - name: dim_customers
    config:
      contract:
        enforced: true      # ← This is the key! Enables contract enforcement
      group: data_team
      access: public       # ← Public models with contracts = stable APIs
    columns:
      - name: customer_key
        data_type: int     # ← EXACT data type required
      - name: region
        data_type: varchar(25)
      - name: name
        data_type: varchar(25)
      # ... all columns explicitly defined
```

Every column has an explicit `data_type`. This isn't just documentation - it's an enforceable contract. The `access: public` means downstream teams depend on this model. Contracts prevent accidentally breaking their queries.

##### What Happens When You Break a Contract?

**SCENARIO A: Adding a New Column (Without Updating Contract)**

If you add a new calculated column to the SQL without updating the YAML contract:
```sql
case 
    when customer.account_balance > 5000 then 'Y'
    else 'N' 
end as is_premium_customer
```

**Result:** BUILD FAILS with error:
```
Contract Error: Model dim_customers returns 11 columns, but contract expects 10 columns.

Missing columns in contract:
  - is_premium_customer
```

The contract protects downstream consumers. Even though a helpful column was added, dbt blocks it because downstream consumers' queries might break (e.g., `SELECT *` queries would suddenly get an extra column). This is GOOD - it forces intentional changes.

**SCENARIO B: Changing a Column Data Type**

If you change `account_balance` from NUMBER to VARCHAR:
```sql
cast(customer.account_balance as varchar) as account_balance,  -- Changed from NUMBER
```

**Result:** BUILD FAILS with error:
```
Contract Error: Data type mismatch for column 'account_balance'

Contract expects: number(38,0)
Model returns:    varchar
```

This is a breaking change. Downstream reports doing `SUM(account_balance)` would break if this changed to text. The contract caught it before it corrupted the warehouse.

**SCENARIO C: Removing a Required Column**

If you remove the `phone_number` column from the SQL:
```sql
region.name as region,
-- customer.phone_number,  -- Removed this column
customer.account_balance,
```

**Result:** BUILD FAILS with error:
```
Contract Error: Missing required column(s) in model output:
  - phone_number (varchar(15))
```

Any query referencing `phone_number` in downstream dashboards would break. The contract prevents silent failures.

##### How to PROPERLY Evolve a Schema with Contracts

**Option 1: Non-Breaking Addition (Safe)**

1.  **First, update the contract** in the YAML by adding the new column definition:
    ```yaml
    - name: is_premium_customer
      data_type: varchar(1)
      description: Flag indicating premium customer status based on account balance
    ```

2.  **Then, update the SQL** (add the column to the model)

3.  **Run the model:**
    ```bash
    dbt run -s dim_customers_v1
    ```

4.  **Result:** BUILD SUCCEEDS

By updating the contract first, you're making a conscious decision and documenting the change. Downstream teams will see this in the dbt docs. Non-breaking additions are safe because existing queries still work.

**Option 2: Breaking Change (Use Model Versions)**

For breaking changes (removing columns, changing types), use **Model Versions**:

1.  **Keep v1 unchanged** (existing consumers keep working)

2.  **Create v2 with the breaking change** (new schema)
    ```yaml
    versions:
      - v: 1
        columns:
          - include: all
            exclude: [is_high_value, is_mid_value, is_low_value]
        deprecation_date: 2024-08-31 00:00:00+00:00
      - v: 2
        columns:
          - include: all
            exclude: [tier_name]  # Breaking: removed tier_name
    latest_version: 2
    ```

3.  **Consumers migrate at their own pace**
    *   v1 stays available until deprecation_date
    *   v2 is marked as latest
    *   Both coexist in production

This is API-style governance. Breaking changes don't break existing consumers. They get a deprecation notice and time to migrate. v1 and v2 models run side-by-side until everyone's migrated.

**Commands Summary:**
```bash
# Run the model successfully with matching contract
dbt run -s dim_customers_v1

# See both versions in production
dbt run -s dim_customers      # Runs BOTH v1 and v2
dbt run -s dim_customers.v1   # Only v1
dbt run -s dim_customers.v2   # Only v2 (latest)

# CI/CD pattern: only build latest versions
dbt build --select version:latest
```

##### When to Use Contracts

*   Public models (`access: public`) consumed by other teams
*   Models feeding downstream BI tools (Tableau, Looker)
*   Models with SLAs or data products
*   Cross-domain data mesh interfaces

##### Contract Benefits

1.  **Prevents accidental breaking changes** (caught at build time, not runtime)
2.  **Forces intentional schema evolution** (can't be lazy)
3.  **Self-documenting** (contract = API specification)
4.  **Enables confident refactoring** (internal logic can change, interface stays stable)
5.  **CI/CD safety** (PRs fail if contract breaks before merging)

##### Contract vs No Contract

*   **Without contract:** Schema can drift silently, downstream dashboards break at 3am
*   **With contract:** Build fails in CI, get notified immediately, fix before deployment

---

#### 2.11 Schema Drift (Soft)

For internal tables where flexibility is desired, use `on_schema_change='sync_all_columns'`.

If the API adds a new column, dbt will add it to the table on the fly without a full refresh.

---

#### 2.12 Data Quality (Dead Letter Queue - DLQ)

For Dead Letter Queues (DLQ), use dbt tests with `severity: warn`:
```yaml
data_tests:
  - not_null:
      config:
        severity: warn  # Allow pipeline to continue
```

This allows the pipeline to continue while flagging bad rows. Alternatively, filter invalid records into a dedicated 'exceptions' model for analyst review, keeping the main pipeline clean.

---

#### 2.13 Retries / Resilience

Use the `dbt retry` command (or UI button) to resume pipelines exactly where they failed:
```bash
dbt retry
```

It uses the `run_results.json` artifact to skip successful models, saving time and compute credits.

---

#### 2.14 Idempotency / Dedup

Ensure idempotency by deduplicating on natural keys:
*   Use `merge` strategy (update existing)
*   Or use `append` + `qualify` (window functions) to handle duplicates and late-arriving data

---

#### 2.15 Access Control

Security is code. Use grants to automatically share data with specific roles:
```yaml
# In dbt_project.yml
models:
  analytics:
    marts:
      +grants:
        select: ['dashboard_user']
```

As soon as the data lands, it is automatically shared with the specific role, ensuring least-privilege access.

---

#### 2.16 API Integration

For direct API calls, use dbt Python models with Snowflake External Network Access. This allows calling external APIs directly from dbt models.

---

## 3. Platform Standardization (Template Artefacts)

This section documents how the Platform Team enforces standards across Data Teams.

---

### 3.1 Config Schema

**Requirement:** Pipelines defined in simple config (YAML)

**Key Configuration Files:**
*   `dbt_project.yml`: Global project configs (materializations, grants, hooks)
*   Model YAML files (e.g., `core.yml`): Model contracts, tests, documentation
*   `profiles.yml`: Connection details and environment configurations
*   **Macros:** Encapsulate reusable logic

---

### 3.2 Schema Contracts

**Requirement:** Versioned data contract, PII, breaking changes

**Implementation:**
*   Enable `contract: enforced: true` in model YAML
*   Define column data types explicitly
*   Tag PII columns via `meta` or `tags`
*   Use `severity: warn` vs `error` for tests based on criticality
*   See the detailed **Model Contracts Deep Dive** in Pattern B section

---

### 3.3 DDL Generators

**Requirement:** Auto-create tables (DDL) with standards

#### Part 1: Materializations Handle DDL Automatically

*   **Materializations** (`view`, `table`, `incremental`) handle DDL automatically
*   Use `config()` block in models to control table creation
*   dbt compiles SQL → creates tables/views with proper DDL → no manual DDL needed

#### Part 2: Codegen Package - Auto-Generate Boilerplate Code

**What is codegen?**
*   Community package that generates dbt code from database metadata
*   Saves hours of manual typing and ensures consistency
*   Three main use cases: generate sources, base models, and model documentation
*   **Reference:** [dbt-codegen on dbt Hub](https://hub.getdbt.com/dbt-labs/codegen/latest/)

**Two Ways to Use Codegen:**

**Method A: Run-Operation (CLI Command)**
*   Run from terminal as standalone operation
*   Good for automation/scripting

**Method B: Inline Macro (Analysis File)**
*   Paste macro call in `analyses/` file or dbt Cloud IDE
*   Compile to see output
*   More interactive, good for exploration

---

**Use Case #1: Generate Source YAML from Database**

Introspects your database schema and creates source definitions.

**Method A - Run-Operation:**
```bash
dbt run-operation generate_source --args '{"schema_name": "raw_schema", "database_name": "raw", "generate_columns": true, "table_names": ["customer"]}'
```

**Method B - Inline Macro (in analysis file):**
```sql
-- File: analyses/generate_source_yaml.sql
{{ codegen.generate_source(
    schema_name='raw_schema',
    database_name='raw',
    generate_columns=true,
    table_names=['customer']
) }}
```
Then compile: `dbt compile -s generate_source_yaml`

**Pro Tip - Output Directly to File:**
```bash
dbt --quiet run-operation generate_source --args '{"schema_name": "raw_schema", "table_names": ["customer"]}' > models/staging/_new_sources.yml
```

**Output (paste into `sources.yml`):**
```yaml
version: 2

sources:
  - name: raw_schema
    database: raw
    tables:
      - name: customer
        columns:
          - name: c_custkey
          - name: c_name
          - name: c_address
          - name: c_nationkey
          - name: c_phone
          - name: c_acctbal
          - name: c_mktsegment
          - name: c_comment
```

---

**Use Case #2: Generate Base Staging Model SQL**

Creates standardized staging model structure with CTE pattern.

**Method A - Run-Operation:**
```bash
dbt run-operation generate_base_model --args '{"source_name": "raw", "table_name": "customer"}'
```

**Method B - Inline Macro (in analysis file):**
```sql
-- File: analyses/generate_base_model.sql
{{ codegen.generate_base_model(
    source_name='raw',
    table_name='customer'
) }}
```
Then compile: `dbt compile -s generate_base_model`

**Output (paste into `stg_customer.sql`):**
```sql
with source as (

    select * from {{ source('raw', 'customer') }}

),

renamed as (

    select
        c_custkey,
        c_name,
        c_address,
        c_nationkey,
        c_phone,
        c_acctbal,
        c_mktsegment,
        c_comment

    from source

)

select * from renamed
```

---

**Use Case #3: Generate Model Documentation YAML**

Creates documentation structure for existing models.

**Method A - Run-Operation:**
```bash
dbt run-operation generate_model_yaml --args '{"model_names": ["stg_orders"]}'
```

**Method B - Inline Macro (in analysis file):**
```sql
-- File: analyses/generate_model_yaml.sql
{{ codegen.generate_model_yaml(
    model_names=['stg_orders']
) }}
```
Then compile: `dbt compile -s generate_model_yaml`

**Output (paste into model `.yml` file):**
```yaml
version: 2

models:
  - name: stg_orders
    description: ""
    columns:
      - name: order_key
        description: ""
      - name: customer_key
        description: ""
      - name: status_code
        description: ""
      # ... etc for all columns
```

---

**Workflow - Method A (CLI Run-Operation):**
1.  Identify source table in database (e.g., `raw.raw_schema.customer`)
2.  Run command: `dbt run-operation generate_source --args '{"schema_name": "raw_schema", "table_names": ["customer"]}'`
3.  Copy output from terminal → paste into `sources.yml`
4.  Run: `dbt run-operation generate_base_model --args '{"source_name": "raw", "table_name": "customer"}'`
5.  Copy output → paste into new `stg_customer.sql` file
6.  Customize generated code (rename columns, add business logic)
7.  Run the model: `dbt run -s stg_customer`

**Workflow - Method B (Inline Macro in Analysis File):**
1.  Open existing analysis files in `analyses/`:
    *   `generate_source_yaml.sql` - contains `{{ codegen.generate_source() }}`
    *   `generate_base_model.sql` - contains `{{ codegen.generate_base_model() }}`
    *   `generate_model_yaml.sql` - contains `{{ codegen.generate_model_yaml() }}`
2.  Compile any analysis file: `dbt compile -s generate_source_yaml`
3.  Output appears in terminal (same as run-operation)
4.  Copy output → paste into appropriate file
5.  **Benefit of this method:** More interactive, easier to edit parameters, can see exactly what you're generating

**Pro Tips:**
*   Use Method B (analysis file) for **exploration** - easier to edit parameters
*   Use Method A (run-operation) for **automation** - scriptable, can pipe to files
*   Pipe output: `dbt --quiet run-operation generate_source --args '...' > _new_sources.yml`

**Key Benefits:**
*   Eliminates manual typing of column names
*   Ensures consistency across staging models
*   Speeds up onboarding new data sources from hours → minutes
*   Reduces human error in column name transcription
*   Creates documentation scaffolding automatically

**Installation:** Include in `packages.yml` → available via `dbt deps`

---

### 3.4 Standard Control Columns & Surrogate Keys

**Requirement:** run_id, batch_id, source_system, surrogate keys generation and maintenance

**Implementation:**

1.  **Control Columns:** In snapshots, include:
    *   `run_id` (via `invocation_id`)
    *   `source_system`
    *   `dw_update_ts`
    These are populated automatically during snapshot execution.

2.  **Surrogate Keys (Template Pattern):**
    *   Use `dbt_utils.generate_surrogate_key()` macro
    *   **Platform Standardization:** Data teams don't write MD5 hash logic - they just call the macro
    *   Test surrogate keys with `unique` and `not_null`
    *   **Reusability:** Same macro used across all staging models that need composite keys

3.  **Query Tagging (Metadata Without Storage Overhead):**
    *   Use `set_query_tag` macro for run-level metadata
    *   Instead of adding `run_id` to every row, attach it to the query itself
    *   Enables cost attribution, performance monitoring, and debugging

---

### 3.5 SCD-2 / Effective Dating

**Requirement:** Close old records, insert new ones

**Implementation:**
*   Use `strategy='timestamp'` or `'check'` configuration in snapshots
*   dbt automatically manages:
    *   `dbt_valid_from`
    *   `dbt_valid_to`
    *   `dbt_is_current`
*   These columns enable history tracking automatically

---

### 3.6 Observability & Alerting

**Requirement:** SLA breaches, freshness, alerts

**Implementation:**

1.  **Freshness Monitoring:**
    *   Define `freshness` block in source YAML with warn/error thresholds
    *   Configure dbt Cloud job notification settings (Email/Slack on failure)

2.  **Test Failure Storage & Centralization:**
    *   Use `--store-failures` flag to save failing rows to tables
    *   Failed tests create queryable tables: `{schema}.unique_{model}_{column}`
    *   Use centralized approach: all test failures go to `test_failure_central` and `test_failure_history` tables
    *   **Benefits:**
        *   Root cause analysis (see exact failing records)
        *   Historical tracking (when did this data quality issue start?)
        *   Alerting (query the central table from monitoring tools)

3.  **dbt Cloud Dashboards:**
    *   Built-in dashboard alerts for SLAs

---

### 3.7 Security & Access Control

**Requirement:** RBAC, masking, encryption, audit

**Implementation:**
*   **RBAC:** Configure in dbt Cloud Environment settings
*   **Job Types:** Use CI vs Prod jobs for separation of duties
*   **Encryption:** Handled by the platform (Snowflake/dbt Cloud) - encryption in transit/rest

---

### 3.8 Replay / Backfill Safety

**Requirement:** Idempotent reprocessing, no duplicates

**Implementation:**
*   Use `dbt retry` command to resume from failure
*   Use `dbt run --full-refresh` for idempotent rebuild of incremental models
*   Use `unique_key` in incremental models to ensure no duplicates

---

### 3.9 Reusable Macros / Templates

**Requirement:** Common SQL functions, late-arrival logic

**Implementation:**

**Microbatch Strategy:**
Use `incremental_strategy='microbatch'` configuration:
*   `event_time`: Column that determines the event time
*   `batch_size`: Size of each batch (e.g., `day`)

This handles late-arriving data efficiently by processing data in time-based batches.

**Standard Macros:**
Create reusable macros in `macros/` directory for common patterns:
*   Data type conversions
*   Date calculations
*   Business logic standardization

---

### 3.10 Hooks & Operations (Workflow Automation)

**Requirement:** Platform team enforces standards; SQL runs automatically at specific points

**What Are Hooks?**
Hooks are SQL snippets that execute automatically at specific points in the dbt workflow:
*   **Pre-hooks:** Run BEFORE a model builds (session setup, permissions, logging)
*   **Post-hooks:** Run AFTER a model builds (grants, optimization, metadata)
*   **on-run-start:** Run at START of dbt run/build/test commands
*   **on-run-end:** Run at END of dbt run/build/test commands
*   **Operations:** Standalone macros run manually with `dbt run-operation` (admin tasks)

---

#### Understanding Hooks

**The Problem Hooks Solve:**
*   Without hooks: Every data team manually adds query tags, grants permissions, clusters tables
*   With hooks: Platform team configures once, applies everywhere automatically
*   Result: Consistency, less code duplication, easier governance

Hooks let the platform team inject SQL at key moments in the workflow. Think of them as middleware for data pipelines. Once configured, they run automatically for every model without individual teams needing to know they exist.

---

#### Model-Level Hooks

**Configuration Example:**
```sql
{{ config(
    materialized = 'table',
    pre_hook = [
      "{{ log('Starting to build ' ~ this ~ ' at ' ~ run_started_at, info=True) }}",
      "{{ grant_usage_on_schemas() }}",
      "alter session set query_tag = '{{ this.name }}_build'"
    ],
    post_hook = [
      "{{ log('Finished building ' ~ this, info=True) }}",
      "comment on table {{ this }} is 'Table built on {{ run_started_at }}'",
      "{{ grant_select_on_table(this, 'dashboard_user') }}",
      "alter table {{ this }} cluster by (order_date)"
    ]
) }}
```

**Execution Flow:**
```
Starting to build ANALYTICS.schema.model_name at 2025-11-27T03:01:31
Skipping schema grants in dev environment
[Model builds here]
Finished building ANALYTICS.schema.model_name
Granting SELECT on ANALYTICS.schema.model_name to role dashboard_user
✅ Succeeded [6.34s] model schema.model_name (table)
```

Pre-hooks ran first (logging, schema grants, query tag), then the model built, then post-hooks fired (logging, comment, permissions, clustering). All of this happened automatically without the data team writing any of it in their model logic.

---

#### Configuration Methods

**Method 1: Inline (Model-Specific)**
```sql
{{ config(
    post_hook = "grant select on {{ this }} to role analyst"
) }}
```

**Method 2: YAML (Cleaner, Centralized)**
```yaml
models:
  - name: my_model
    config:
      post_hook:
        - "grant select on {{ this }} to role analyst"
```

**Method 3: Project-Level (Platform Enforcement)**
```yaml
# dbt_project.yml
models:
  analytics:
    marts:
      +post-hook:
        - "grant select on {{ this }} to role dashboard_user"
```

The platform team typically uses Method 3 - configure once in `dbt_project.yml`, applies to all marts models automatically. Data teams never need to think about permissions. That's platform standardization.

---

#### Run-Level Hooks

**Configuration:**
```yaml
on-run-start:
  - "{{ log_run_metadata() }}"  # Log metadata about this run
  - "{{ resume_warehouse() }}"  # Resume Snowflake warehouse if suspended

on-run-end:
  - "{{ log_run_results() }}"  # Log results of all models
  - "{{ suspend_warehouse() }}"  # Suspend warehouse in dev to save costs
```

These hooks run once per dbt invocation - perfect for warehouse management (resume/suspend), run tracking, or sending notifications. The `log_run_results()` macro can write to a central audit table showing which models succeeded/failed - critical for data quality monitoring.

---

#### Operations (Admin Commands)

**What Are Operations:**
*   Macros run manually with `dbt run-operation`
*   Unlike hooks (automatic), operations are on-demand admin tasks
*   Use cases: bulk grants, cleanup scripts, warehouse sizing, table creation

**List Available Operations:**
```bash
dbt run-operation list_all_operations
```

**Example Output:**
```
=== Available Operations ===

1. demo_simple_operation - Logs target information
2. demo_query_operation - Executes a query and displays results
3. demo_table_operation - Creates and populates a demo table
4. demo_grant_operation - Grants permissions to a role
5. demo_cleanup_operation - Cleans up old temporary tables (dry run supported)
6. demo_warehouse_resize - Resizes Snowflake warehouse
7. list_all_operations - This list
```

**Running Operations:**

Simple Info Logging:
```bash
dbt run-operation demo_simple_operation
```

Execute Queries:
```bash
dbt run-operation demo_query_operation
```

Cleanup (Dry Run Pattern):
```bash
# Safe dry run first
dbt run-operation demo_cleanup_operation --args '{dry_run: true}'

# Then execute (if confirmed safe)
dbt run-operation demo_cleanup_operation --args '{dry_run: false}'
```

Operations are perfect for platform admin tasks. The `dry_run` pattern is critical - test before executing. Use operations for: bulk permission grants across schemas, cleaning up temp tables, resizing warehouses during peak hours, or creating audit tables. They're version-controlled SQL that platform teams can share and standardize.

---

#### Real-World Hook Patterns

**1. Cost Attribution (Query Tagging)**
```sql
pre_hook = [
  "alter session set query_tag = '{ \"model\": \"{{ this.name }}\", \"job_id\": \"{{ invocation_id }}\" }'"
]
```
**Benefit:** Snowflake query history now shows which dbt model caused the cost

**2. Automatic Permissions**
```yaml
# dbt_project.yml
models:
  analytics:
    marts:
      +post-hook: "grant select on {{ this }} to role {{ var('reader_role') }}"
```
**Benefit:** Zero-trust security - permissions applied instantly on every build

**3. Performance Optimization**
```sql
post_hook = [
  "{% if target.name == 'prod' %}alter table {{ this }} cluster by (date_column){% endif %}"
]
```
**Benefit:** Automatic clustering in production, skip in dev (saves time)

**4. Audit Logging**
```yaml
on-run-end:
  - "{{ log_run_results() }}"  # Writes to central audit table
```
**Benefit:** Historical tracking of every dbt run, model success/failure, execution times

**5. Warehouse Management (Cost Savings)**
```yaml
on-run-start:
  - "{{ resume_warehouse() }}"
on-run-end:
  - "{% if target.name == 'dev' %}{{ suspend_warehouse() }}{% endif %}"
```
**Benefit:** Auto-suspend warehouses in dev after dbt runs = significant cost savings

These patterns represent real platform team use cases. Query tagging enables FinOps to track costs per model. Auto-permissions eliminate the 'I don't have access' tickets. Warehouse management in dev environments can save thousands in monthly compute costs. The key is: configure once at the platform level, benefits apply to all models automatically.

---

#### Hooks Summary

**Pre-hook:**
*   When: Before model builds
*   Use Cases: Session setup, permissions, logging
*   Configuration: Model SQL / YAML / Project

**Post-hook:**
*   When: After model builds
*   Use Cases: Grants, optimization, metadata
*   Configuration: Model SQL / YAML / Project

**On-run-start:**
*   When: Start of dbt command
*   Use Cases: Resume warehouse, create audit tables
*   Configuration: `dbt_project.yml`

**On-run-end:**
*   When: End of dbt command
*   Use Cases: Suspend warehouse, log results, alerts
*   Configuration: `dbt_project.yml`

**Operations:**
*   When: Manual invocation
*   Use Cases: Admin tasks, cleanup, bulk operations
*   Configuration: Run with `run-operation`

---

#### Key Principles

1.  **Platform Standardization:** One configuration in `dbt_project.yml` = applied to all models automatically

2.  **Governance Without Friction:** Data teams write business logic. Platform teams inject governance. Both stay in their swim lanes.

3.  **Version Controlled Operations:** These aren't ad-hoc admin scripts on someone's laptop. They're tested, versioned, and shared across the team.

4.  **Cost & Performance:** Auto-suspend warehouses, query tagging for cost attribution, automatic clustering - hooks turn best practices into automated reality.

5.  **Observability:** Every run logged, every test failure tracked, every permission change audited - all through hooks.

---

### 3.11 Runbook Template

**Requirement:** Auto-generated operational doc

**Implementation:**
*   Run `dbt docs generate` in Cloud IDE
*   This automatically generated site acts as the live Runbook, detailing:
    *   Inputs and outputs
    *   Lineage graphs
    *   Tests for every pipeline
    *   Column descriptions
    *   Source freshness status

---

## 4. Summary: Platform Capabilities

### IDE & Development
*   Browser-based SQL editor for model development
*   Visual lineage graph (Explorer) for impact analysis

### Service Mesh & Governance
*   `access: public` and `group` configurations define domain interfaces
*   Model contracts enforce schema stability
*   Model versions enable API-style evolution

### Ingestion Patterns
*   **Lakehouse:** S3 External Tables for schema-on-read
*   **Incremental:** Watermark pattern for efficient processing
*   **History:** SCD-2 Snapshots for compliance

### Quality & Testing
*   Surrogate key validation with `unique` and `not_null` tests
*   `store_failures` for root cause analysis
*   Centralized test failure tracking

### Automation
*   **Hooks:** Pre/post model execution, run-level automation
*   **Operations:** Version-controlled admin tasks
*   **Codegen:** Auto-generate sources, models, documentation

### Cost & Performance
*   Query tagging for FinOps visibility
*   Auto-suspend warehouses in dev
*   Automatic clustering in production

### Security
*   RBAC via grants configuration
*   Least-privilege access applied automatically
*   Encryption handled by platform
