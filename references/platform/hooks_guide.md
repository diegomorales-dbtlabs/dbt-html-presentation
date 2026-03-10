# dbt Hooks Guide

## Overview

Hooks are snippets of SQL that are executed at different times during your dbt run. They allow you to run custom SQL and leverage database-specific features beyond what dbt provides out-of-the-box.

## Types of Hooks

### 1. Model-Level Hooks

#### Pre-Hooks
Execute **before** a model, seed, or snapshot is built.

**Common Use Cases:**
- Setting session parameters (query tags, timeouts, warehouses)
- Creating temporary tables or views
- Granting schema-level permissions
- Logging start of operations
- Preparing data or environment

#### Post-Hooks
Execute **after** a model, seed, or snapshot is built.

**Common Use Cases:**
- Granting table-level permissions
- Adding comments/metadata to tables
- Running ANALYZE, VACUUM, or OPTIMIZE operations
- Clustering or partitioning tables
- Logging completion and statistics
- Creating indexes

### 2. Run-Level Hooks

#### on-run-start
Executes at the **start** of these commands:
- `dbt build`
- `dbt compile`
- `dbt docs generate`
- `dbt run`
- `dbt seed`
- `dbt snapshot`
- `dbt test`

**Common Use Cases:**
- Resuming warehouses
- Creating audit/metadata tables
- Setting global session parameters
- Validating environment setup
- Logging run start

#### on-run-end
Executes at the **end** of the same commands listed above.

**Common Use Cases:**
- Suspending warehouses
- Logging run results and statistics
- Sending notifications
- Cleanup operations
- Creating run summaries

## Configuration Methods

### Method 1: Inline Config Block (SQL File)

```sql
{{ config(
    materialized = 'table',
    pre_hook = [
      "alter session set query_tag = '{{ this.name }}'",
      "{{ some_macro() }}"
    ],
    post_hook = [
      "grant select on {{ this }} to role dashboard_user",
      "comment on table {{ this }} is 'Built on {{ run_started_at }}'"
    ]
) }}

select * from {{ ref('upstream_model') }}
```

**Pros:**
- Co-located with model logic
- Easy to see hooks while editing model
- Good for model-specific hooks

**Cons:**
- Can clutter the SQL file
- Harder to apply same hooks to multiple models

### Method 2: YAML Configuration

```yaml
# models/schema.yml
models:
  - name: my_model
    config:
      pre_hook:
        - "{{ log('Starting my_model', info=True) }}"
        - "alter session set query_tag = 'my_model'"
      post_hook:
        - "grant select on {{ this }} to role analyst"
```

**Pros:**
- Keeps SQL files clean
- Centralized configuration
- Easy to apply to multiple models

**Cons:**
- Hooks are separated from model logic
- Less visible when editing the SQL

### Method 3: dbt_project.yml (Project/Directory Level)

```yaml
# dbt_project.yml
models:
  my_project:
    # Apply to all models in project
    +pre-hook:
      - "{{ log('Building model: ' ~ this.name, info=True) }}"
    
    marts:
      # Apply to all models in marts directory
      +post-hook:
        - "grant select on {{ this }} to role dashboard_user"

on-run-start:
  - "{{ log_run_metadata() }}"
  - "{{ resume_warehouse() }}"

on-run-end:
  - "{{ log_run_results() }}"
  - "{{ suspend_warehouse() }}"
```

**Pros:**
- Apply hooks to many models at once
- Enforce standards across project
- Great for run-level hooks

**Cons:**
- Less granular control
- Can affect models unintentionally
- Harder to debug

## Hook Order of Execution

When multiple hooks are defined, they execute in this order:

1. `on-run-start` (project level)
2. `pre-hook` (model level) - in the order defined
3. **Model builds** (CREATE TABLE/VIEW statement)
4. `post-hook` (model level) - in the order defined
5. `on-run-end` (project level)

## Useful Jinja Variables in Hooks

### Available in All Hooks
- `{{ this }}` - The current model's relation (database.schema.table)
- `{{ this.name }}` - Just the model name
- `{{ target.name }}` - Environment name (dev, prod, etc.)
- `{{ target.schema }}` - Current schema
- `{{ target.database }}` - Current database
- `{{ target.warehouse }}` - Snowflake warehouse name
- `{{ run_started_at }}` - Timestamp when run started
- `{{ invocation_id }}` - Unique ID for this dbt run
- `{{ dbt_version }}` - Version of dbt running

### Available in on-run-end Only
- `{{ results }}` - List of result objects from models built
  - `result.node.name` - Model name
  - `result.status` - success, error, skipped
  - `result.execution_time` - Seconds to execute
  - `result.adapter_response` - Database-specific response

## Best Practices

### 1. Use Macros for Complex Logic

❌ **Don't do this:**
```sql
{{ config(
    post_hook = [
      "grant usage on schema {{ target.schema }} to role analyst",
      "grant select on {{ this }} to role analyst",
      "grant usage on schema {{ target.schema }} to role dashboard_user",
      "grant select on {{ this }} to role dashboard_user"
    ]
) }}
```

✅ **Do this:**
```sql
{{ config(
    post_hook = [
      "{{ grant_select_to_roles(this, ['analyst', 'dashboard_user']) }}"
    ]
) }}
```

### 2. Use Conditional Logic

```sql
{{ config(
    post_hook = [
      -- Only cluster in production
      "{% if target.name == 'prod' %}alter table {{ this }} cluster by (date_column){% endif %}"
    ]
) }}
```

### 3. Log Appropriately

```sql
{{ config(
    pre_hook = [
      "{{ log('Building ' ~ this ~ ' at ' ~ run_started_at, info=True) }}"
    ]
) }}
```

### 4. Handle Errors Gracefully

```sql
{% macro safe_grant(relation, role) %}
  {% set grant_sql %}
    grant select on {{ relation }} to role {{ role }}
  {% endset %}
  
  {% if execute %}
    {% do log('Granting permissions to ' ~ role, info=True) %}
    -- Wrap in try-catch if your adapter supports it
    {{ return(grant_sql) }}
  {% endif %}
{% endmacro %}
```

### 5. Keep Hooks Idempotent

Hooks should be safe to run multiple times without causing errors:

✅ **Good:**
```sql
create table if not exists ...
alter table ... add column if not exists ...
```

❌ **Bad:**
```sql
create table ...  -- Fails if table exists
alter table ... add column ...  -- Fails if column exists
```

## Common Patterns

### Pattern 1: Query Tagging for Cost Attribution

```sql
{{ config(
    pre_hook = [
      "alter session set query_tag = '{ \"dbt_model\": \"{{ this.name }}\", \"environment\": \"{{ target.name }}\", \"invocation_id\": \"{{ invocation_id }}\" }'"
    ]
) }}
```

### Pattern 2: Automatic Clustering (Snowflake)

```sql
{{ config(
    post_hook = [
      "{% if target.name == 'prod' %}alter table {{ this }} cluster by (date_column, category){% endif %}"
    ]
) }}
```

### Pattern 3: Permission Management

```sql
{{ config(
    post_hook = [
      "grant select on {{ this }} to role {{ var('reader_role', 'dashboard_user') }}"
    ]
) }}
```

### Pattern 4: Audit Metadata

```sql
{{ config(
    post_hook = [
      "comment on table {{ this }} is 'Owner: Analytics Team | Updated: {{ run_started_at }} | Environment: {{ target.name }}'"
    ]
) }}
```

### Pattern 5: Run Monitoring

```yaml
# dbt_project.yml
on-run-start:
  - "{{ log_run_metadata() }}"  # Creates/updates run tracking table

on-run-end:
  - "{{ log_run_results() }}"   # Logs success/failure of each model
```

## Snowflake-Specific Examples

### Warehouse Management

```yaml
on-run-start:
  - "alter warehouse {{ target.warehouse }} resume if suspended"
  - "alter warehouse {{ target.warehouse }} set warehouse_size = 'LARGE'"

on-run-end:
  - "alter warehouse {{ target.warehouse }} set warehouse_size = 'XSMALL'"
  - "{% if target.name == 'dev' %}alter warehouse {{ target.warehouse }} suspend{% endif %}"
```

### External Tables

```sql
{{ config(
    post_hook = [
      "alter external table {{ this }} refresh"
    ]
) }}
```

### Streams and Tasks

```sql
{{ config(
    post_hook = [
      "create stream if not exists {{ this }}_stream on table {{ this }}",
      "alter task {{ this }}_task resume"
    ]
) }}
```

## When NOT to Use Hooks

❌ **Don't use hooks for:**
- Basic permission grants (use `grants` config instead)
- Adding columns (modify your model SQL)
- Data transformations (put in the model itself)
- Things that should be in macros

✅ **Use hooks for:**
- Database-specific optimizations not in dbt
- Session-level settings
- Audit/logging that's external to models
- Permissions more complex than `grants` config supports

## Testing Hooks

### 1. Start with Logging
```sql
{{ config(
    post_hook = [
      "{{ log('Hook would run: grant select on ' ~ this ~ ' to role analyst', info=True) }}"
    ]
) }}
```

### 2. Test in Development First
Always test hooks in dev before applying to production.

### 3. Use Dry Run
For operations hooks:
```bash
dbt run-operation my_hook_macro --args '{dry_run: true}'
```

## Troubleshooting

### Hook Not Running
- Check if hook syntax is correct
- Verify hook is at the right level (model vs project)
- Check for Jinja syntax errors
- Look in logs for hook execution

### Hook Failing Silently
- Hooks don't always cause model failure
- Check `logs/dbt.log` for errors
- Add explicit logging to hooks
- Test hook SQL manually

### Hook Runs Multiple Times
- Check if hook is defined at multiple levels (model + project)
- Ensure idempotency (use IF NOT EXISTS, etc.)

## Demo Files in This Project

1. **`hooks_demo_model.sql`** - Comprehensive example with inline config
2. **`hooks_config_example.sql`** - Incremental model with hooks
3. **`hooks_yml_example.sql`** - Model with YAML-configured hooks
4. **`hooks.yml`** - YAML configuration for hooks
5. **`macros/admin/hook_examples.sql`** - Supporting macros for hooks

## Running the Demo

```bash
# Build the hooks demo models
dbtf run --select hooks_demo_model

# Build all hooks examples
dbtf run --select hooks

# Run with verbose logging to see hook execution
dbtf run --select hooks_demo_model --debug

# Test operations
dbtf run-operation log_run_metadata
```

## References

- [dbt Hooks Documentation](https://docs.getdbt.com/docs/build/hooks-operations)
- [dbt Jinja Context](https://docs.getdbt.com/reference/dbt-jinja-functions)
- [dbt Run Results](https://docs.getdbt.com/reference/dbt-jinja-functions/run_results)

