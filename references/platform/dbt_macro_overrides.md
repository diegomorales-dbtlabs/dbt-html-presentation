# dbt Global Macro Overrides

This guide explains the powerful "Macro Override" feature in dbt, which allows projects to intercept and customize core dbt behaviors without modifying the underlying dbt engine.

## How It Works (The "Magic")

dbt uses a "Convention over Configuration" approach for specific macro names.

1.  **Discovery:** When dbt compiles your project, it looks for specific reserved macro names (e.g., `generate_schema_name`).
2.  **Precedence:** If it finds a macro with that name in your project's `macros/` folder, it uses *your* version instead of the internal default.
3.  **Execution:** These macros are called automatically by the dbt adapter or engine during execution. You do not need to call them explicitly in your models.

## The "Big 4" Common Overrides

These are the most frequently overridden macros to control naming conventions across environments (Dev, QA, Prod).

| Macro Name | Default Behavior | Common Override Use Case |
| :--- | :--- | :--- |
| **`generate_schema_name(custom_schema_name, node)`** | Appends `_<custom_schema>` to the target schema (e.g., `analytics_dev_marketing`). | **Prod:** Remove suffixes (use `marketing`).<br>**Dev:** Enforce user-specific sandboxes (`diegomorales_marketing`). |
| **`generate_alias_name(custom_alias_name, node)`** | Uses the filename as the table/view name. | Add prefixes automatically (e.g., `dim_`, `fct_`) or handle identifier length limits. |
| **`generate_database_name(custom_database_name, node)`** | Uses the target database from `profiles.yml`. | Route specific sensitive models (PII, HR) to a separate secure database dynamically. |
| **`set_query_tag()`** | Sets basic model name in execution history. | Add rich metadata (Job ID, Run Reason, Cost Center) to Snowflake `QUERY_HISTORY` for cost attribution and debugging. |

## Advanced System Overrides

These macros control lower-level interactions with the data warehouse.

| Macro Name | Purpose |
| :--- | :--- |
| **`get_test_sql`** | Wraps *every* test query. Override to add logging, `LIMIT` clauses to failure outputs, or custom error handling. |
| **`persist_docs`** | Controls how descriptions are pushed to the database (e.g., `COMMENT ON TABLE`). |
| **`snapshot_staging_table`** | Customizes the creation of temporary staging tables during snapshot execution. |
| **`create_table_as`** / **`create_view_as`** | **(Power User)** The actual DDL statements. Override to force specific table types (e.g., Iceberg, Hybrid Tables) globally or add default masking policies. |

## Querying Metadata (Snowflake Example)

When `set_query_tag` is properly configured, you can answer observability questions directly in Snowflake:

### 💰 Cost Attribution
```sql
select
    parse_json(query_tag):dbt_model_name::string as model_name,
    sum(total_elapsed_time) / 1000 / 60 as total_minutes_burned
from snowflake.account_usage.query_history
where start_time > dateadd('day', -30, current_timestamp())
group by 1 order by 2 desc;
```

### 🐛 Debugging (Link Query to dbt Cloud Job)
```sql
select
    query_id,
    parse_json(query_tag):dbt_job_id::string as dbt_job_id,
    parse_json(query_tag):dbt_run_reason::string as run_reason
from snowflake.account_usage.query_history
where start_time > dateadd('day', -1, current_timestamp());
```

## dbt Fusion Specifics

dbt Fusion is built on the same architecture as dbt Core, meaning **all standard overrides work out of the box**.

To find the default implementation of *any* behavior to copy-paste and modify:
Look in: `dbt_internal_packages/dbt-adapters/macros/`

*   `get_custom_name/` -> Naming logic.
*   `materializations/` -> `incremental`, `table`, `view` logic.

