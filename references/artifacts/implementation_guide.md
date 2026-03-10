# Implementation Guide: Incremental Data Loading for Microbatches

Comprehensive implementation strategy mapping requirements to dbt patterns for efficient incremental data loading.

---

## Table of Contents
1. [Architecture Overview](#1-architecture-overview)
2. [Incremental Data Loading for Microbatches](#2-incremental-data-loading-for-microbatches)
    2.1 [REQ-A1: Implement Incremental Data Model](#21-req-a1-implement-incremental-data-model)
    2.2 [REQ-A2: Define `unique_key`](#22-req-a2-define-unique_key)
    2.3 [REQ-A3: Incorporate "Watermark" Pattern](#23-req-a3-incorporate-watermark-pattern)
    2.4 [REQ-A4: Demonstrate `incremental_strategy='merge'`](#24-req-a4-demonstrate-incremental_strategymerge)
---

## 1. Architecture Overview

This section outlines the overall architecture for implementing incremental data loading using dbt, focusing on microbatch processing.

```mermaid
flowchart TB
    subgraph "Data Sources"
        A[Operational Systems] -- Real-time / Batch --> B(Raw Data Layer);
    end

    subgraph "Ingestion & Storage"
        B -- Cloud Storage / Data Lake --> C[Raw Events Table]
        C -- External Table / Source Definition --> D(dbt Source: `raw.events`)
    end

    subgraph "dbt Transformation Layer"
        D -- Incremental Model (fct_incremental_microbatch) --> E[dbt Model: `fct_incremental_microbatch`]
        E -- Materialization='incremental' --> F[Target Table: `analytics.fct_incremental_microbatch`]
    end

    subgraph "Consumption Layer"
        F -- BI Tools / Dashboards --> G[Data Consumers]
        F -- Data Apps / APIs --> G
    end

    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style C fill:#9cf,stroke:#333,stroke-width:2px
    style D fill:#9cf,stroke:#333,stroke-width:2px
    style E fill:#fcf,stroke:#333,stroke-width:2px
    style F fill:#9cf,stroke:#333,stroke-width:2px
    style G fill:#f9f,stroke:#333,stroke-width:2px
```

**Data Flow Diagram: Incremental Update Process**
This diagram illustrates the data flow specifically for an incremental update, showcasing how dbt processes new or updated records.

```mermaid
graph TD
    subgraph "Source Data"
        SourceEvents(raw.events)
    end

    subgraph "dbt Incremental Model Run"
        dbtModel[fct_incremental_microbatch.sql]
        dbtIfIncremental{is_incremental()?}
        MaxModifiedAt(SELECT MAX(modified_at) FROM {{ this }})
        FilterData[WHERE modified_at > watermark]
        MergeStrategy((MERGE INTO target))
    end

    subgraph "Target Data"
        TargetTable(analytics.fct_incremental_microbatch)
    end

    SourceEvents -- new/updated records --> dbtModel
    dbtModel -- First Run (Full Refresh) --> TargetTable
    dbtModel -- Subsequent Run --> dbtIfIncremental
    dbtIfIncremental -- Yes --> MaxModifiedAt
    MaxModifiedAt -- watermark --> FilterData
    FilterData -- filtered data --> MergeStrategy
    MergeStrategy -- INSERT / UPDATE --> TargetTable
```

**Sequence Diagram: Incremental Model Execution Workflow**
This sequence diagram details the steps involved in executing an incremental dbt model, distinguishing between initial and subsequent runs.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant dbtCLI as dbt CLI / dbt Cloud Job
    participant dbtRuntime as dbt Runtime
    participant DWH as Data Warehouse

    Dev->>dbtCLI: dbtf run -s fct_incremental_microbatch
    dbtCLI->>dbtRuntime: Start run for fct_incremental_microbatch

    alt Initial Run (is_incremental() is false)
        dbtRuntime->>DWH: Create/Replace table fct_incremental_microbatch with all source data
        DWH-->>dbtRuntime: Table created/populated
    else Subsequent Run (is_incremental() is true)
        dbtRuntime->>DWH: Query: SELECT MAX(modified_at) FROM fct_incremental_microbatch
        DWH-->>dbtRuntime: Returns latest_modified_at
        dbtRuntime->>DWH: Query: SELECT * FROM raw.events WHERE modified_at > latest_modified_at
        DWH-->>dbtRuntime: Returns new/updated records
        dbtRuntime->>DWH: Execute MERGE statement (INSERT new, UPDATE existing)
        DWH-->>dbtRuntime: Records merged
    end

    dbtRuntime->>dbtCLI: Model run complete
    dbtCLI->>Dev: Success / Status update
```

---

## 2. Incremental Data Loading for Microbatches

This section details the implementation of efficient incremental data loading, crucial for handling frequent, small updates (microbatches) in a dbt project.

### 2.1 REQ-A1: Implement Incremental Data Model

**Requirement:** Implement a dbt model that efficiently processes microbatches by only transforming new or changed records.

**Implementation:** Utilize dbt's `materialized='incremental'` configuration and the `is_incremental()` macro to define a model that performs a full refresh on its first run and subsequently processes only new data.

**Configuration Example:**
The `fct_incremental_microbatch.sql` model is configured with `materialized='incremental'` at the top of the SQL file.

```yaml
# models/marts/fct_incremental_microbatch.yml
version: 2

models:
  - name: fct_incremental_microbatch
    description: "Fact table for incremental microbatch processing, showing efficient updates."
    columns:
      - name: id
        description: "Unique identifier for the event."
        tests:
          - unique
          - not_null
      - name: event_data
        description: "Payload of the event."
      - name: modified_at
        description: "Timestamp of when the event record was last modified."
```

**Code Example:**
The `fct_incremental_microbatch.sql` model structure, highlighting the `materialized='incremental'` config and the `is_incremental()` macro.

```sql
-- models/marts/fct_incremental_microbatch.sql
{{ config(
    materialized='incremental',
    unique_key='id',
    incremental_strategy='merge'
) }}

WITH source_data AS (
    SELECT
        id,
        event_data,
        modified_at
    FROM {{ source('raw', 'events') }}
)

SELECT
    id,
    event_data,
    modified_at
FROM source_data

{% if is_incremental() %}
  -- This filter will only be applied on an incremental run
  -- It selects new or updated records based on the 'modified_at' timestamp
  -- and ensures we only process data newer than the last successful run's max timestamp.
  WHERE modified_at > (SELECT MAX(modified_at) FROM {{ this }})
{% endif %}
```

**Verification:**
- [ ] Verify that the `config(materialized='incremental')` block is present in the model file.
- [ ] Run the model for the first time (`dbtf run -s fct_incremental_microbatch`).
- [ ] Confirm that the target table is created and populated with all initial source data (full refresh).
- [ ] Verify that `{% if is_incremental() %}` logic is correctly placed to conditionally filter data.

### 2.2 REQ-A2: Define `unique_key`

**Requirement:** Ensure dbt can correctly identify and manage existing records for updates and prevent duplicates in an incremental model.

**Implementation:** Specify the `unique_key` parameter within the `config()` block of the incremental model. This tells dbt which column(s) uniquely identify a row in the target table.

**Configuration Example:**
The `unique_key` is set to `id` in the model's configuration.

```sql
-- models/marts/fct_incremental_microbatch.sql (partial)
{{ config(
    materialized='incremental',
    unique_key='id', -- Highlighted: Defines the unique key for incremental updates
    incremental_strategy='merge'
) }}

-- ... rest of the model
```

**Code Example:**
(No additional SQL code, as `unique_key` is a config parameter)

**Verification:**
- [ ] Check that `unique_key='id'` is present in the model's `config()` block.
- [ ] Introduce new records with unique `id`s and updated records with existing `id`s into the source.
- [ ] Run the incremental model.
- [ ] Verify that new records are inserted and existing records (matching `unique_key`) are updated, without duplicates.

### 2.3 REQ-A3: Incorporate "Watermark" Pattern

**Requirement:** Filter incoming data in incremental runs to only process records newer than the last successful run, optimizing for microbatches.

**Implementation:** Use a conditional `WHERE` clause with `is_incremental()` and `SELECT MAX(timestamp_column) FROM {{ this }}`. `{{ this }}` refers to the target table being built, and the `MAX(timestamp_column)` acts as a watermark.

**Configuration Example:**
(No specific configuration example, as this is part of the SQL logic)

**Code Example:**
The `WHERE` clause containing the watermark logic is wrapped in `{% if is_incremental() %}`.

```sql
-- models/marts/fct_incremental_microbatch.sql (partial)
-- ... previous parts of the model

SELECT
    id,
    event_data,
    modified_at
FROM source_data

{% if is_incremental() %}
  -- Highlighted: This filter will only be applied on an incremental run
  -- It selects new or updated records based on the 'modified_at' timestamp
  -- and ensures we only process data newer than the last successful run's max timestamp.
  WHERE modified_at > (SELECT MAX(modified_at) FROM {{ this }})
{% endif %}
```

**Verification:**
- [ ] Confirm the presence and correctness of the `{% if is_incremental() %} WHERE modified_at > (SELECT MAX(modified_at) FROM {{ this }}) {% endif %}` logic.
- [ ] After an initial full refresh, insert new source records with `modified_at` values greater than the current `MAX(modified_at)` in the target table.
- [ ] Perform an incremental run (`dbtf run -s fct_incremental_microbatch`).
- [ ] Verify that only the newly introduced records (or those with updated timestamps) are processed and added/updated in the target table, not reprocessing older data.

### 2.4 REQ-A4: Demonstrate `incremental_strategy='merge'`

**Requirement:** Optimize incremental updates by performing `INSERT` and `UPDATE` operations in a single, atomic transaction.

**Implementation:** Set the `incremental_strategy` parameter to `'merge'` within the `config()` block. This leverages the `MERGE` SQL command (if supported by the data warehouse) for highly efficient updates.

**Configuration Example:**
The `incremental_strategy` is set to `merge` in the model's configuration.

```sql
-- models/marts/fct_incremental_microbatch.sql (partial)
{{ config(
    materialized='incremental',
    unique_key='id',
    incremental_strategy='merge' -- Highlighted: Specifies the merge strategy
) }}

-- ... rest of the model
```

**Code Example:**
(No additional SQL code, as `incremental_strategy` is a config parameter handled by dbt)

**Verification:**
- [ ] Ensure `incremental_strategy='merge'` is configured in the model's `config()` block.
- [ ] Insert new data and update existing data in the source table.
- [ ] Run the incremental model.
- [ ] Observe the dbt logs or the data warehouse query history to confirm that a `MERGE` statement (or equivalent `UPSERT` operation) was executed, rather than `DELETE` + `INSERT`.
- [ ] Verify that both new and updated records are handled correctly in the target table.

---

## Appendix: Implementation Checklist

### Incremental Data Loading
| Requirement | Implementation | Validation |
|-------------|----------------|------------|
| Implement Incremental Model | Set `materialized='incremental'` and use `is_incremental()` | Run initial load, verify full data. Run incremental, verify only new data processed. |
| Define `unique_key` | Add `unique_key='your_id_column'` to model config | Introduce new/updated records, run incremental, verify no duplicates, and updates occur. |
| Incorporate "Watermark" Pattern | Add `WHERE timestamp_column > (SELECT MAX(timestamp_column) FROM {{ this }})` inside `{% if is_incremental() %}` | Insert new data with later timestamps, run incremental, verify only new data (based on timestamp) is picked up. |
| Demonstrate `incremental_strategy='merge'` | Set `incremental_strategy='merge'` in model config | Observe dbt logs for `MERGE` statements during incremental runs, confirm efficient UPSERTs. |

---

## Appendix: Key Commands Reference

| Category | Command | Purpose |
|----------|---------|---------|
| **Model Execution** | `dbtf run -s fct_incremental_microbatch` | Executes the specified incremental model. The first run will be a full refresh, subsequent runs will be incremental. |
| **Data Inspection** | `SELECT COUNT(*) FROM analytics.fct_incremental_microbatch;` | Manual SQL query to verify the number of records in the target table. |
| **Data Inspection** | `SELECT * FROM analytics.fct_incremental_microbatch ORDER BY id;` | Manual SQL query to inspect the actual data in the target table. |
| **Source Data Simulation** | `INSERT INTO raw.events (id, event_data, modified_at) VALUES (4, 'New Event D', '2023-11-20 10:00:00');` | Manual SQL query to simulate new data in the source table. |
| **Source Data Simulation** | `UPDATE raw.events SET event_data = 'Updated Event A', modified_at = '2023-11-20 10:15:00' WHERE id = 1;` | Manual SQL query to simulate updating existing data in the source table. |