# Hooks and Operations - Demo Summary

## What Was Created

This demo project now includes comprehensive examples of **dbt hooks and operations**, showcasing how to extend dbt with custom SQL execution at various points in your workflow.

### New Files Created

#### 📁 Models (`models/demo_examples/hooks/`)
1. **`hooks_demo_model.sql`** - Main demonstration with comprehensive inline hook examples
2. **`hooks_config_example.sql`** - Incremental model showing hooks in action
3. **`hooks_yml_example.sql`** - Model with YAML-configured hooks
4. **`hooks.yml`** - YAML configuration for hook examples
5. **`README.md`** - Quick reference guide for the hooks directory

#### 📁 Macros (`macros/admin/`)
1. **`hook_examples.sql`** - Supporting macros for hooks (grants, logging, warehouse management)
2. **`hook_operations.sql`** - Runnable operations with 6+ practical examples

#### 📁 Documentation (`local_docs/`)
1. **`hooks_guide.md`** - Comprehensive 400+ line guide covering all aspects of hooks
2. **`hooks_operations_summary.md`** - This file, providing quick reference

#### 🔧 Configuration Updates
- **`dbt_project.yml`** - Added example `on-run-start` and `on-run-end` hooks (commented)
- **`demo_examples.yml`** - Added documentation for the three new hook models

---

## Quick Reference

### Model-Level Hooks

```sql
{{ config(
    pre_hook = [
      "{{ log('Starting model build', info=True) }}",
      "alter session set query_tag = '{{ this.name }}'"
    ],
    post_hook = [
      "grant select on {{ this }} to role analyst",
      "alter table {{ this }} cluster by (date_column)"
    ]
) }}
```

**Pre-hooks** run **before** model builds:
- Set session parameters
- Grant schema permissions
- Log start of operations

**Post-hooks** run **after** model builds:
- Grant table permissions
- Add table comments
- Optimize/cluster tables

### Run-Level Hooks

Configure in `dbt_project.yml`:

```yaml
on-run-start:
  - "{{ log_run_metadata() }}"
  - "{{ resume_warehouse() }}"

on-run-end:
  - "{{ log_run_results() }}"
  - "{{ suspend_warehouse() }}"
```

**on-run-start** runs at the **beginning** of dbt commands
**on-run-end** runs at the **end** of dbt commands

### Operations

Run standalone macros with `dbt run-operation`:

```bash
# List all available operations
dbtf run-operation list_all_operations

# Simple info logging
dbtf run-operation demo_simple_operation

# Execute queries
dbtf run-operation demo_query_operation

# With arguments
dbtf run-operation demo_table_operation --args '{table_name: my_demo_table}'
dbtf run-operation demo_grant_operation --args '{role_name: dashboard_user}'
dbtf run-operation demo_cleanup_operation --args '{days_old: 30, dry_run: true}'
```

---

## Testing the Demo

### 1. Run Models with Hooks

```bash
# Run all hooks examples
dbtf run --select models/demo_examples/hooks

# Run specific model
dbtf run --select hooks_demo_model

# With debug logging to see hooks execute
dbtf run --select hooks_demo_model --debug

# Test incremental behavior
dbtf run --select hooks_config_example
dbtf run --select hooks_config_example --full-refresh
```

### 2. Test Operations

```bash
# List all operations
dbtf run-operation list_all_operations

# Simple operations
dbtf run-operation demo_simple_operation
dbtf run-operation demo_query_operation

# Operations with parameters
dbtf run-operation demo_table_operation --args '{table_name: hooks_test}'
dbtf run-operation demo_cleanup_operation --args '{dry_run: true}'

# Snowflake-specific operations
dbtf run-operation resume_warehouse
dbtf run-operation suspend_warehouse
dbtf run-operation demo_warehouse_resize --args '{size: MEDIUM}'
```

### 3. View Documentation

```bash
# Generate dbt docs
dbtf docs generate
dbtf docs serve

# Then navigate to the hooks models to see descriptions
```

---

## What You Can See Working

### ✅ When Running Models

You'll see output like:
```
Building incremental model: hooks_config_example
Full refresh detected
Completed building ANALYTICS.dbt_dmorales.hooks_config_example (Incremental: False)
Starting to build ANALYTICS.dbt_dmorales.hooks_demo_model at 2025-11-27T03:01:31
Skipping schema grants in dev environment
Finished building ANALYTICS.dbt_dmorales.hooks_demo_model
Starting hooks_yml_example from YAML config
Completed hooks_yml_example
```

This shows:
- ✅ Pre-hooks executing before model build
- ✅ Logging statements from hooks
- ✅ Conditional logic (skipping grants in dev)
- ✅ Post-hooks executing after build

### ✅ When Running Operations

You'll see output like:
```
=== Running Query Operation Demo ===
Query Results:
  Database: ANALYTICS
  Schema: DBT_DMORALES
  User: DIEGO_MORALES
  Timestamp: 2025-11-27T03:06:00
=== Operation Complete ===
```

This shows:
- ✅ Operations executing SQL queries
- ✅ Returning and displaying results
- ✅ Formatted output with logging

---

## Common Use Cases Demonstrated

### 1. **Query Tagging** (Cost Attribution)
```sql
pre_hook = ["alter session set query_tag = '{{ this.name }}_{{ invocation_id }}'"]
```

### 2. **Permission Management**
```sql
post_hook = ["grant select on {{ this }} to role {{ var('reader_role') }}"]
```

### 3. **Table Optimization**
```sql
post_hook = ["alter table {{ this }} cluster by (date_column, category)"]
```

### 4. **Audit Logging**
```yaml
on-run-start:
  - "{{ log_run_metadata() }}"
on-run-end:
  - "{{ log_run_results() }}"
```

### 5. **Warehouse Management** (Snowflake)
```yaml
on-run-start:
  - "{{ resume_warehouse() }}"
on-run-end:
  - "{% if target.name == 'dev' %}{{ suspend_warehouse() }}{% endif %}"
```

### 6. **Metadata & Documentation**
```sql
post_hook = [
  "comment on table {{ this }} is 'Owned by Analytics | Updated: {{ run_started_at }}'"
]
```

---

## Available Operations

| Operation | Description | Arguments |
|-----------|-------------|-----------|
| `list_all_operations` | Lists all available operations | None |
| `demo_simple_operation` | Logs target information | None |
| `demo_query_operation` | Executes and displays query results | None |
| `demo_table_operation` | Creates a demo table | `table_name` |
| `demo_grant_operation` | Grants permissions to role | `role_name` |
| `demo_cleanup_operation` | Cleans up old temp tables | `days_old`, `dry_run` |
| `demo_warehouse_resize` | Resizes Snowflake warehouse | `size` |
| `log_run_metadata` | Logs run metadata to table | None |
| `log_run_results` | Logs model results to table | None |
| `resume_warehouse` | Resumes Snowflake warehouse | None |
| `suspend_warehouse` | Suspends Snowflake warehouse | None |

---

## Key Concepts

### Hooks vs Operations

| Feature | Hooks | Operations |
|---------|-------|------------|
| **When** | Automatically during dbt runs | Manually invoked |
| **Scope** | Model, seed, snapshot, or run | Standalone |
| **SQL Execution** | Automatic | Explicit (`run_query()`) |
| **Use Case** | Model-specific automation | Admin tasks, one-off queries |

### Configuration Methods

1. **Inline (in SQL file)** - Most visible, model-specific
2. **YAML (in .yml file)** - Cleaner SQL, good for consistency
3. **Project (dbt_project.yml)** - Apply to many models, run-level hooks

### Best Practices Demonstrated

✅ **Use macros** - Wrap complex logic in reusable macros  
✅ **Log everything** - Track what hooks are doing  
✅ **Conditional logic** - Environment-specific behavior  
✅ **Idempotent hooks** - Safe to run multiple times  
✅ **Document well** - Explain why hooks are needed  

---

## Files to Explore

1. **Start here**: `models/demo_examples/hooks/README.md`
2. **Deep dive**: `local_docs/hooks_guide.md`
3. **Examples**: All files in `models/demo_examples/hooks/`
4. **Macros**: `macros/admin/hook_examples.sql` and `hook_operations.sql`

---

## Common Patterns

### Pattern 1: Cost Attribution
Set query tags on all production models:
```yaml
# dbt_project.yml
models:
  my_project:
    marts:
      +pre-hook: "alter session set query_tag = '{{ this.name }}'"
```

### Pattern 2: Automatic Permissions
Grant SELECT after building:
```sql
{{ config(
    post_hook = "{{ grant_select_on_table(this, var('reader_role')) }}"
) }}
```

### Pattern 3: Run Monitoring
Track every dbt run:
```yaml
on-run-start:
  - "{{ log_run_metadata() }}"
on-run-end:
  - "{{ log_run_results() }}"
```

---

## Troubleshooting

### Hooks not executing?
- Check `logs/dbt.log` for detailed execution
- Run with `--debug` flag
- Verify Jinja syntax is correct
- Check database permissions

### Operations failing?
- Ensure you use `run_query()` to execute SQL
- Check that arguments are passed correctly
- Test SQL manually in database first

### Permission errors?
- Verify role exists and has required permissions
- Check target environment configuration
- Test with lower-privileged operations first

---

## Next Steps

1. **Customize for your needs** - Modify the examples for your use cases
2. **Add to production** - Uncomment `on-run-start`/`on-run-end` in `dbt_project.yml`
3. **Create operations** - Build admin operations for common tasks
4. **Document patterns** - Share hook patterns with your team

---

## Resources

- 📚 [dbt Hooks Documentation](https://docs.getdbt.com/docs/build/hooks-operations)
- 📖 [Comprehensive Guide](local_docs/hooks_guide.md)
- 💻 [Demo Examples](models/demo_examples/hooks/)
- 🔧 [Macros](macros/admin/)

---

## Summary

You now have a complete, working demonstration of dbt hooks and operations including:

✅ **3 model examples** with different configuration approaches  
✅ **6+ operations** for common admin tasks  
✅ **10+ supporting macros** for hooks and operations  
✅ **Comprehensive documentation** with 400+ lines of guidance  
✅ **Real working code** tested and verified  

The demo showcases:
- Pre-hooks and post-hooks
- on-run-start and on-run-end hooks
- Operations with and without arguments
- Real-world patterns (permissions, tagging, optimization)
- Best practices and troubleshooting

**You're ready to use hooks and operations in your dbt projects!** 🚀

