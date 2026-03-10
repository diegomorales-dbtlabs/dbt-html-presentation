# Understanding Query Tagging in dbt

This document explains the purpose, mechanism, and usage of the `set_query_tag` macro found in `macros/admin/set_query_tag.sql`.

## 1. What is `set_query_tag`?

`set_query_tag` is a specialized macro that allows you to attach metadata to every query run by dbt against your data warehouse (specifically Snowflake in this project).

Instead of seeing generic SQL statements in your warehouse logs, you see structured JSON data containing context about *who* ran the query, *which* dbt model it belongs to, and *why* it was run.

## 2. How it Works: The "Magic" Override

You might notice this macro is never explicitly called in your models (e.g., `{{ set_query_tag() }}`).

**Mechanism:**
1.  **Convention over Configuration:** dbt looks for a macro named specifically `set_query_tag`.
2.  **Override:** If found in your project, dbt uses your version instead of the default built-in implementation.
3.  **Automatic Hook:** The dbt adapter automatically calls this macro at the start of every model, seed, and snapshot execution.

**Workflow:**
1.  dbt starts a model run.
2.  It calls `set_query_tag()` which executes `ALTER SESSION SET QUERY_TAG = '{"model": "...", ...}'`.
3.  dbt runs your actual model SQL (CTAS, INSERT, MERGE, etc.).
4.  dbt (optionally) resets the query tag back to its original state.

## 3. Captured Metadata

The current implementation captures the following fields in a JSON format:

| Field | Description | Source |
|-------|-------------|--------|
| `dbt_environment_name` | The target name (e.g., `dev`, `prod`) | `target.name` |
| `dbt_job_id` | dbt Cloud Job ID | `env_var('DBT_CLOUD_JOB_ID')` |
| `dbt_run_id` | dbt Cloud Run ID | `env_var('DBT_CLOUD_RUN_ID')` |
| `dbt_run_reason` | Why the run was triggered | `env_var('DBT_CLOUD_RUN_REASON')` |
| `dbt_project_name` | Name of the project | `project_name` |
| `dbt_user_name` | Database user | `target.user` |
| `dbt_model_name` | Name of the model being run | `model.name` |
| `dbt_materialization_type` | Table, View, Incremental, etc. | `model.config.materialized` |
| `dbt_incremental_full_refresh` | "true" if `--full-refresh` was passed | Computed logic |

## 4. Purpose & Benefits

### 💰 Cost Attribution
"Which dbt model is consuming the most credits?"
By aggregating execution time by `dbt_model_name`, you can identify expensive models that need optimization.

### 🐢 Performance Monitoring
"Which models are deteriorating in performance?"
You can track `total_elapsed_time` over time for specific models to catch regressions.

### 🐛 Debugging & Auditing
"This slow query in Snowflake corresponds to which dbt Cloud job?"
You can instantly link a `QUERY_ID` in Snowflake back to a specific `dbt_run_id` in dbt Cloud URL.

## 5. Analysis Queries

Here are ready-to-use SQL snippets for Snowflake to analyze your query history.

### Cost: Most Expensive Models (Last 30 Days)
```sql
select
    parse_json(query_tag):dbt_model_name::string as model_name,
    count(*) as execution_count,
    sum(total_elapsed_time) / 1000 / 60 as total_minutes_burned
from snowflake.account_usage.query_history
where start_time > dateadd('day', -30, current_timestamp())
  and query_tag like '%dbt_model_name%'
group by 1
order by 3 desc
limit 10;
```

### Performance: Slowest Models (Last 7 Days)
```sql
select
    parse_json(query_tag):dbt_model_name::string as model_name,
    avg(total_elapsed_time) / 1000 as avg_runtime_seconds,
    max(total_elapsed_time) / 1000 as max_runtime_seconds
from snowflake.account_usage.query_history
where start_time > dateadd('day', -7, current_timestamp())
  and query_tag like '%dbt_model_name%'
group by 1
having count(*) > 5
order by 2 desc;
```

### Debugging: Link Query to dbt Cloud Job

**Option 1: Simple Debug Query (See all dbt queries)**
```sql
-- First, check what query tags exist
select
    query_id,
    start_time,
    total_elapsed_time / 1000 as seconds,
    query_tag,
    execution_status
from snowflake.account_usage.query_history
where start_time > dateadd('day', -7, current_timestamp())
  and query_tag is not null
  and try_parse_json(query_tag) is not null
order by start_time desc
limit 100;
```

**Option 2: Detailed dbt Job Analysis (with filters)**
```sql
-- Filter for slow queries with full dbt metadata
select
    query_id,
    start_time,
    total_elapsed_time / 1000 as seconds,
    try_parse_json(query_tag):dbt_job_id::string as dbt_job_id,
    try_parse_json(query_tag):dbt_run_id::string as dbt_run_id,
    try_parse_json(query_tag):dbt_run_reason::string as run_reason,
    execution_status,
    query_tag
from snowflake.account_usage.query_history
where start_time > dateadd('day', -7, current_timestamp())
  and total_elapsed_time > 60000 -- queries > 1 min
  and try_parse_json(query_tag) is not null
order by start_time desc;
```

## 6. Advanced Considerations

*   **Adapter Specific:** The current macro uses `alter session set query_tag`, which is specific to Snowflake. If you migrate to BigQuery or Databricks, you would need to adjust the macro to use `SET @@query_label` (BQ) or similar commands.
*   **Resetting:** The macro handles resetting the tag to its original state (lines 33-36) to avoid "leaking" tags into subsequent post-hooks or other operations that shouldn't be attributed to the model.
*   **Tests:** Currently, the macro has a TODO (line 2) to extend support for tests. Right now, tests might not be getting the same rich metadata tagging as models.

