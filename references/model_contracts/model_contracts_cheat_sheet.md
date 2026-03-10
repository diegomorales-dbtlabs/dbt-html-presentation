# 🔒 Model Contracts - 5-Minute Demo Cheat Sheet

Quick reference for live demos. All commands are copy-paste ready.

---

## 🎯 Setup (Run Once)

```bash
cd /Users/diegomorales/Documents/code/dbt_projects/dbt_fusion/dbt_fusion_shared_sa_demo/sa-standard-shared-demo
dbtf run -s dim_customers_v1
```

**Show the contract in editor:**
- Open: `models/marts/core/core.yml` (lines 10-65)
- Point to: `contract: enforced: true`

---

## 🎬 DEMO 1: Add Column (Breaks Contract)

### Step 1: Show Current State
```bash
# This works
dbtf run -s dim_customers_v1
```

### Step 2: Break It
**File:** `models/marts/core/dim_customers_v1.sql` (line ~40)

**Add after `tier_name`:**
```sql
customer_tier.tier_name,
case when customer.account_balance > 5000 then 'Y' else 'N' end as is_premium
```

### Step 3: Run Again
```bash
# This FAILS
dbtf run -s dim_customers_v1
```

**Expected Error:**
```
Contract Error: Missing columns in contract:
  - is_premium
```

### Step 4: Fix It
**File:** `models/marts/core/core.yml` (line ~55, before `is_high_value`)

**Add:**
```yaml
      - name: is_premium
        data_type: varchar(1)
        description: Premium customer flag
```

### Step 5: Run Again
```bash
# This WORKS
dbtf run -s dim_customers_v1
```

### Step 6: Revert
```bash
git checkout models/marts/core/dim_customers_v1.sql
git checkout models/marts/core/core.yml
```

---

## 🎬 DEMO 2: Change Data Type (Breaks Contract)

### Step 1: Break It
**File:** `models/marts/core/dim_customers_v1.sql` (line ~37)

**Change:**
```sql
cast(customer.account_balance as varchar) as account_balance,
```

### Step 2: Run
```bash
dbtf run -s dim_customers_v1
```

**Expected Error:**
```
Contract Error: Data type mismatch for 'account_balance'
  Contract: number(38,0)
  Model:    varchar
```

### Talk Track:
"This is a **breaking change**. Downstream queries doing `SUM(account_balance)` would break. The contract prevents this."

### Step 3: Revert
```bash
git checkout models/marts/core/dim_customers_v1.sql
```

---

## 🎬 DEMO 3: Model Versions (Both Coexist)

### Show Current Setup
**File:** `models/marts/core/core.yml` (lines 66-76)

```yaml
versions:
  - v: 1
    deprecation_date: 2024-08-31 00:00:00+00:00
  - v: 2
latest_version: 2
```

### Run Both Versions
```bash
# Runs BOTH v1 and v2
dbtf run -s dim_customers

# Only v1 (deprecated)
dbtf run -s dim_customers_v1

# Only v2 (latest)
dbtf run -s dim_customers_v2

# Latest only (CI/CD pattern)
dbtf run -s dim_customers,version:latest
```

### Talk Track:
"Both versions coexist in production. Existing consumers stay on v1, new consumers use v2. No breaking changes - consumers migrate on their timeline. This is **API-style governance**."

---

## 💬 Key Sound Bites

### What is a contract?
> "A contract is a binding schema definition. It enforces column names, types, and structure at **build time** - before the table is created. If your model doesn't match the contract, the build **fails**."

### Why use contracts?
> "Without contracts, schema changes break downstream dashboards at 3am. **With contracts**, we catch breaking changes in CI/CD before they reach production. It's like API versioning for data."

### When to use contracts?
> "Use contracts for **public models** consumed by other teams, BI tools, or external systems. It's critical for Data Mesh architectures where teams share data products."

### How do contracts + versions work together?
> "Contracts prevent **accidental** breaking changes. When you **need** a breaking change, use Model Versions. Both schemas coexist until consumers migrate. No surprises."

---

## 📊 Visual Flow

```
Developer adds column
        ↓
dbt compiles SQL
        ↓
    Contract Check
        ↓
  ┌─────┴─────┐
  ↓           ↓
MATCH      MISMATCH
  ↓           ↓
Build      FAIL
Table      (with clear error)
  ↓           ↓
SUCCESS    Fix contract
           or revert SQL
```

---

## 🎯 Business Value Talking Points

1. **Prevents Production Incidents**
   - Breaking changes caught in CI/CD, not production
   - Saves time, money, and credibility

2. **Enables Cross-Team Collaboration**
   - Clear interfaces between teams
   - Safe data sharing in Data Mesh

3. **Enforces Data Governance**
   - Schema is code (versioned, reviewed, tested)
   - Explicit ownership and access control

4. **Reduces Tech Debt**
   - Forces intentional schema evolution
   - Documents data product APIs

---

## 🚨 Common Mistakes

| Mistake | Fix |
|---------|-----|
| Missing `data_type` in YAML | Add explicit type to every column |
| Type mismatch (e.g., `number(38,0)` vs `int`) | Use exact type from database |
| Forgot to update contract after SQL change | Always update contract **first** |
| Contract not enforced | Check `contract: enforced: true` in config |

---

## 🔄 Reset Commands

```bash
# Revert all changes
git checkout models/marts/core/dim_customers_v1.sql
git checkout models/marts/core/core.yml

# Clean and rebuild
dbtf clean
dbtf run -s dim_customers_v1

# Verify success
echo "✅ Reset complete"
```

---

## 📱 Quick Links

- **Full Demo Script:** `model_contracts_demo_script.md`
- **Quick Reference:** `model_contracts_quick_reference.md`
- **README:** `model_contracts_README.md`
- **Execution Plan:** `example_execution_plan.md` (lines ~195-350)

---

## ⏱️ Time Estimates

- **Demo 1 (Add Column):** 5 minutes
- **Demo 2 (Change Type):** 3 minutes
- **Demo 3 (Versions):** 2 minutes
- **Total:** ~10 minutes for all 3 demos

---

**Pro Tip:** Practice the demo once before presenting. Know where the error messages appear and have good talk tracks ready for the "why this matters" explanations.

