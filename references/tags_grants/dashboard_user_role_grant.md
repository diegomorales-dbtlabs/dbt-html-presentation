# Dashboard User Role Grant Analysis

## Configuration Explained

In `dbt_project.yml`, the following configuration is applied to the `marts/core` directory:

```yaml
marts:
  core:
    +materialized: table
    +grants:
      select: ['dashboard_user']
```

### Components

1.  **`+materialized: table`**:
    *   Forces all models within `models/marts/core/` to be materialized as **tables** in Snowflake, ensuring high performance for end-user queries (as opposed to views which compute on read).

2.  **`+grants`**:
    *   **`select: ['dashboard_user']`**: Tells dbt to automatically run a `GRANT SELECT ON TABLE <model_name> TO ROLE dashboard_user;` statement after every successful run of a model in this directory.

## Role Verification

We verified the existence of this role in Snowflake using the command:

```bash
dbtf show --inline "select * from snowflake.account_usage.roles where name = 'DASHBOARD_USER' or name = 'dashboard_user'"
```

**Result:**
*   **Role Name**: `DASHBOARD_USER`
*   **Type**: `ROLE`
*   **Owner**: `TRANSFORMER`
*   **Created**: `2024-10-04`

This confirms that `dashboard_user` is a valid Snowflake Role that exists in the account.

## Purpose & Strategy

This configuration implements a **Service Account / Consumer Role** pattern, which is a best practice for production data environments.

### 1. Automation
*   **Problem**: Manually granting permissions is error-prone and often forgotten when new tables are created.
*   **Solution**: dbt manages the grants as code. Every time a model is built or rebuilt, permissions are re-applied automatically.

### 2. Security (Least Privilege)
*   **Access Control**: Instead of granting `SELECT` on the entire schema or database, grants are applied at the **model/folder level**.
*   **Targeted Access**: Only the `dashboard_user` (likely used by a BI tool like Looker, Tableau, or Mode) gets access. Other users or roles do not automatically inherit access unless specified.

### 3. BI Integration
*   The name `dashboard_user` indicates this role is dedicated to a BI tool connection.
*   By targeting `marts/core`, the team signals that **only these tables** are certified for dashboard consumption. This creates a clean "Presentation Layer" where the schema interface is strict and reliable.

## Additional Context

*   **Comparison with Post-Hooks**: Historically, users used `post-hook` to run grant statements. The native `+grants` config is cleaner, faster (dbt batches these requests where possible), and database-agnostic.
*   **Environment Awareness**: This configuration applies to all environments. Ideally, in a production `dbt_project.yml`, you might sometimes see conditional logic or different targets to avoid granting production BI access to development tables, though dbt grants are usually safe as they apply to the specific object created in the target schema.

