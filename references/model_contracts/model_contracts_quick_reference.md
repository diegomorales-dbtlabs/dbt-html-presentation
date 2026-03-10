# 🔒 Model Contracts Quick Reference

## What is a Model Contract?

A **model contract** is an enforceable schema definition that:
- ✅ Defines exact column names, data types, and order
- ✅ Gets validated at **build time** (before table creation)
- ✅ Prevents accidental breaking changes to downstream consumers
- ✅ Acts as a "data product API" for your models

---

## Contract Enforcement Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  1. Developer writes SQL model                                  │
│     models/marts/dim_customers_v1.sql                           │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│  2. dbt compiles SQL                                            │
│     Determines output columns + data types                      │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│  3. Contract Validation (if enforced: true)                     │
│     Compare actual output vs contract definition                │
└────────────────────┬────────────────────────────────────────────┘
                     │
        ┌────────────┴────────────┐
        │                         │
        ▼                         ▼
   ✅ MATCH                   ❌ MISMATCH
        │                         │
        ▼                         ▼
   Build table          Fail build + show error
   (CREATE/REPLACE)     (BEFORE table creation)
```

---

## Configuration Syntax

### In `models/marts/core/core.yml`:

```yaml
models:
  - name: dim_customers
    config:
      contract:
        enforced: true          # ← Turns on validation
      group: data_team          # ← Governance: who owns this
      access: public            # ← Governance: who can ref() this
    columns:
      - name: customer_key
        data_type: int          # ← REQUIRED for contracts
        description: Primary key
        data_tests:
          - unique
          - not_null
      - name: name
        data_type: varchar(25)  # ← Must match exactly
```

**Key Points:**
- Every column **MUST** have a `data_type` specified
- Data types must match **exactly** (including precision/scale)
- Column order doesn't matter, but all columns must be present

---

## Common Contract Errors

### ❌ Error 1: Missing Column in Contract

**Error Message:**
```
Contract Error: Missing columns in contract:
  - is_premium_customer
```

**Cause:** Model SQL returns more columns than defined in YAML

**Fix:** Add the column to `core.yml`:
```yaml
- name: is_premium_customer
  data_type: varchar(1)
  description: Premium flag
```

---

### ❌ Error 2: Data Type Mismatch

**Error Message:**
```
Contract Error: Data type mismatch for column 'account_balance'
  Contract: number(38,0)
  Model:    varchar
```

**Cause:** Model SQL returns different type than contract expects

**Fix Options:**
1. **Revert SQL** (if type change was accidental)
2. **Update contract** (if intentional, but coordinate with consumers!)
3. **Use model versions** (recommended for breaking changes)

---

### ❌ Error 3: Missing Column in Model

**Error Message:**
```
Contract Error: Missing required columns in model output:
  - phone_number (varchar(15))
```

**Cause:** Model SQL doesn't return a column defined in contract

**Fix Options:**
1. **Add column back to SQL** (if accidentally removed)
2. **Remove from contract** (only if safe for downstream consumers)
3. **Use model versions** (create v2 without the column)

---

## When to Use Contracts

### ✅ Use Contracts For:

| Scenario | Why |
|----------|-----|
| **Public models** (`access: public`) | Other teams depend on stable interface |
| **BI tool sources** (Tableau, Looker) | Dashboard queries reference specific columns |
| **Data products** with SLAs | Consumers expect guaranteed structure |
| **Cross-domain models** in Data Mesh | Clear producer-consumer boundaries |
| **API-like models** | External systems query these tables |

### ❌ Skip Contracts For:

| Scenario | Why |
|----------|-----|
| **Private staging models** | Only used internally by your team |
| **Temporary models** | Experimental, will change frequently |
| **Dev/prototype models** | Still figuring out structure |

---

## Breaking vs Non-Breaking Changes

### ✅ Non-Breaking Changes (Safe)
- **Adding a new column** (existing queries still work)
- **Making a column less restrictive** (e.g., `varchar(10)` → `varchar(25)`)
- **Adding tests or descriptions**
- **Changing internal SQL logic** (same output schema)

**Process:**
1. Update contract YAML (add column)
2. Update model SQL (add column)
3. Run model → ✅ Succeeds

---

### ⚠️ Breaking Changes (Requires Versioning)
- **Removing a column** (queries selecting it will break)
- **Changing data type** (aggregations/joins may break)
- **Renaming a column** (same as remove + add)
- **Making column more restrictive** (e.g., `varchar(25)` → `varchar(10)`)

**Process:**
1. **Keep v1 unchanged** (existing consumers keep working)
2. **Create v2** with breaking change
3. **Set deprecation date** on v1
4. **Communicate to consumers** (they migrate on their schedule)
5. Both versions coexist until deprecation

**Example:**
```yaml
models:
  - name: dim_customers
    versions:
      - v: 1
        columns:
          - include: all
            exclude: [new_columns]
        deprecation_date: 2024-12-31 00:00:00+00:00
      - v: 2
        columns:
          - include: all  # New schema
    latest_version: 2
```

---

## Common Commands

```bash
# Run model with contract enforcement
dbtf run -s dim_customers_v1

# Compile to see generated SQL (without running)
dbtf compile -s dim_customers_v1

# List all versions of a model
dbtf ls -s dim_customers

# Run only latest versions (CI/CD pattern)
dbtf run -s dim_customers,version:latest

# Run specific version
dbtf run -s dim_customers.v1
dbtf run -s dim_customers_v2  # Underscore notation also works

# Build with tests
dbtf build -s dim_customers_v1
```

---

## Contract + Access + Group = Data Mesh

Contracts work together with other governance features:

```yaml
models:
  - name: dim_customers
    config:
      contract:
        enforced: true     # ← WHAT: Schema is locked
      access: public       # ← WHO: Other groups can ref() this
      group: data_team     # ← OWNER: This group owns/maintains it
```

**Data Mesh Pattern:**
- **Producer (data_team):** Owns and maintains the model
- **Contract:** Guarantees stable interface
- **Access: public:** Allows cross-domain consumption
- **Consumers:** Can safely depend on this model

**Benefits:**
1. Clear ownership boundaries
2. Stable interfaces between domains
3. Safe cross-team dependencies
4. Decentralized data architecture

---

## Real-World Example

**Scenario:** Marketing team builds a dashboard using `dim_customers`. Finance team wants to add a calculated field.

**Without Contracts:**
```sql
-- Finance adds this column without telling Marketing
case when account_balance > 5000 then 'Premium' end as tier
```
❌ Marketing's `SELECT *` query breaks (unexpected column)
❌ Caught only when dashboard fails in production

**With Contracts:**
```bash
dbtf run -s dim_customers_v1
```
❌ Build fails immediately:
```
Contract Error: Missing columns in contract:
  - tier
```
✅ Finance realizes they need to:
1. Communicate with Marketing
2. Update the contract
3. Verify downstream impacts
4. Or create a v2 for breaking changes

---

## Troubleshooting

### "My model fails but the SQL looks correct"

**Check:**
1. Data type precision matches exactly
   - ❌ Contract: `number(12,2)` vs SQL: `number(38,0)`
   - ✅ Must match exactly: `number(12,2)`

2. All columns have `data_type` in YAML
   - ❌ Missing `data_type` field
   - ✅ Every column needs explicit type

3. Column is not commented out in SQL
   - ❌ `-- customer.phone_number,`
   - ✅ `customer.phone_number,`

### "I want to temporarily disable the contract"

**Option 1:** Change `enforced: true` to `enforced: false` in YAML

**Option 2:** Use a dev override in `dbt_project.yml`:
```yaml
models:
  marts:
    core:
      +contract:
        enforced: false  # Disables for dev only
```

**Warning:** Only disable contracts temporarily during development. Always re-enable before merging to production.

---

## Additional Resources

- 📖 [dbt Docs: Model Contracts](https://docs.getdbt.com/docs/collaborate/govern/model-contracts)
- 📖 [dbt Docs: Model Versions](https://docs.getdbt.com/docs/collaborate/govern/model-versions)  
- 📖 [dbt Docs: Model Access](https://docs.getdbt.com/docs/collaborate/govern/model-access)
- 📖 [dbt Docs: Groups](https://docs.getdbt.com/docs/collaborate/govern/project-dependencies)

---

## Quick Decision Tree

```
┌───────────────────────────────────────────┐
│ Do other teams consume this model?        │
└───────────┬───────────────────────────────┘
            │
    ┌───────┴────────┐
    │ YES            │ NO
    ▼                ▼
┌─────────────┐  ┌──────────────────┐
│ Use         │  │ Contract         │
│ Contracts!  │  │ Optional         │
└─────────────┘  └──────────────────┘
    │
    ▼
┌─────────────────────────────────────────┐
│ Need to change the schema?              │
└───────────┬─────────────────────────────┘
            │
    ┌───────┴──────────┐
    │ Non-Breaking     │ Breaking
    ▼                  ▼
┌──────────────┐  ┌────────────────────┐
│ Update       │  │ Use Model Versions │
│ Contract +   │  │ (v1 + v2 coexist)  │
│ SQL together │  │                    │
└──────────────┘  └────────────────────┘
```

