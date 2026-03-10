# 🔒 Model Contracts Demo - Complete Guide

This folder contains a comprehensive demo of **dbt Model Contracts** - a powerful governance feature that prevents breaking changes to downstream data consumers.

---

## 📚 What's Included

| File | Purpose | When to Use |
|------|---------|------------|
| **`model_contracts_demo_script.md`** | 🎬 **Step-by-step demo script** with copy-paste commands | Use during live presentations or hands-on workshops |
| **`model_contracts_quick_reference.md`** | 📖 **Quick reference card** with syntax and troubleshooting | Keep open while implementing contracts in your own models |
| **`example_execution_plan.md`** | 🎯 **Full demo execution plan** (includes contract section) | Use as your master demo script covering all dbt features |

---

## 🚀 Quick Start

### 1️⃣ Understand the Concept (5 minutes)

Read: **`model_contracts_quick_reference.md`** → "What is a Model Contract?" section

**TL;DR:**
- Contracts = Enforceable schema definitions
- Validated at **build time** (before table creation)
- Prevents accidental breaking changes
- Acts as a "data product API"

---

### 2️⃣ See It In Action (15 minutes)

Follow: **`model_contracts_demo_script.md`**

**Demo Scenarios:**
1. ❌ **Add column without updating contract** → Build fails
2. ❌ **Change data type** → Build fails  
3. ❌ **Remove required column** → Build fails
4. ✅ **Properly update contract + model together** → Success
5. ✅ **Use model versions for breaking changes** → Both coexist

**Commands to try:**
```bash
# Navigate to project
cd /Users/diegomorales/Documents/code/dbt_projects/dbt_fusion/dbt_fusion_shared_sa_demo/sa-standard-shared-demo

# Run the demo model
dbtf run -s dim_customers_v1

# Follow the demo script for interactive scenarios
# See: model_contracts_demo_script.md
```

---

### 3️⃣ Present to Stakeholders (30 minutes)

Use: **`example_execution_plan.md`** → Section: "Schema Drift (Hard) - MODEL CONTRACTS DEEP DIVE"

This section (lines ~195-350) includes:
- Full talk tracks for each scenario
- Business context and value proposition
- Integration with Model Versions and Data Mesh concepts

---

## 🎯 Demo Assets in This Project

### Current Implementation

**Model:** `models/marts/core/dim_customers_v1.sql`
- ✅ Contract enforced
- ✅ Two versions (v1 and v2) coexist
- ✅ Public access for cross-team use
- ✅ Owned by `data_team` group

**Contract Definition:** `models/marts/core/core.yml` (lines 10-76)

```yaml
models:
  - name: dim_customers
    config:
      contract:
        enforced: true       # ← Contract is ON
      group: data_team       # ← Ownership
      access: public         # ← Cross-team access
    columns:
      - name: customer_key
        data_type: int       # ← Explicit types required
      - name: name
        data_type: varchar(25)
      # ... 8 more columns ...
    versions:
      - v: 1
        deprecation_date: 2024-08-31 00:00:00+00:00
      - v: 2
    latest_version: 2
```

---

## 💡 Key Concepts Explained

### What Problem Do Contracts Solve?

**Without Contracts:**
```
Developer adds column → dbt builds successfully → Dashboard breaks at 3am
                         ❌ No warning!
```

**With Contracts:**
```
Developer adds column → dbt build FAILS → Developer updates contract → Success
                         ✅ Caught immediately!
```

---

### When Should You Use Contracts?

| Use Case | Why |
|----------|-----|
| **Public models** consumed by other teams | Prevent breaking their queries |
| **BI tool sources** (Tableau, Looker) | Dashboard queries expect stable schema |
| **Data products** with SLAs | Guaranteed structure for consumers |
| **Data Mesh interfaces** | Clear producer-consumer boundaries |

---

### How Do Contracts Work with Model Versions?

**The Problem:** You need to make a breaking change (remove column, change type)

**The Solution:** Model Versions

```yaml
versions:
  - v: 1                                          # Old schema
    columns:
      - include: all
        exclude: [new_columns]
    deprecation_date: 2024-12-31 00:00:00+00:00  # Timeline for consumers
  - v: 2                                          # New schema (with breaking changes)
    columns:
      - include: all
latest_version: 2
```

**Result:**
- Both `dim_customers_v1` and `dim_customers_v2` exist in production
- Existing consumers keep working (v1)
- New consumers use v2
- Deprecation date gives clear migration timeline

---

## 🎬 Recommended Demo Flow

### For Technical Audiences (Data Engineers)

**30-Minute Flow:**

1. **Setup (2 min):** Show the contract definition in `core.yml`
2. **Scenario 1 (8 min):** Add column without contract → FAIL → Fix
3. **Scenario 2 (8 min):** Change data type → FAIL → Discuss why
4. **Scenario 3 (7 min):** Remove column → FAIL → Discuss impact
5. **Scenario 4 (5 min):** Show model versions (v1 + v2 coexist)

**Resources:** `model_contracts_demo_script.md`

---

### For Business Stakeholders (Leadership)

**15-Minute Flow:**

1. **The Problem (3 min):**
   - "Downstream dashboards break when data schema changes unexpectedly"
   - "No warning until production fails"
   - "Costs time, money, and trust"

2. **The Solution (5 min):**
   - "Contracts enforce schema at build time"
   - "Changes caught before deployment"
   - "Demo: Show one failure scenario + fix"

3. **The Value (5 min):**
   - "API-style governance for data products"
   - "Safe cross-team data sharing"
   - "Enables Data Mesh architecture"

4. **Governance + Versioning (2 min):**
   - "Breaking changes handled gracefully through versioning"
   - "No surprise breaks - consumers migrate on their timeline"

**Resources:** `example_execution_plan.md` (use the talk tracks)

---

## 🔍 Testing Checklist

Before presenting, verify these work:

- [ ] **Current model runs:** `dbtf run -s dim_customers_v1` → ✅ Success
- [ ] **Contract is enforced:** Check `core.yml` has `enforced: true`
- [ ] **Both versions exist:** `dbtf run -s dim_customers` → Builds v1 and v2
- [ ] **You can break it:** Add column to SQL without YAML → ❌ Fails
- [ ] **You can fix it:** Add column to YAML → ✅ Success

---

## 🛠️ Troubleshooting

### "My demo model doesn't have a contract"

**Fix:** Add to `core.yml`:
```yaml
models:
  - name: your_model
    config:
      contract:
        enforced: true
    columns:
      - name: id
        data_type: int
      # ... all other columns with data_type
```

### "Build succeeds even though I added a column"

**Check:**
1. Is `enforced: true` in the config?
2. Are you running the correct model? (`dbtf run -s model_name`)
3. Did you clear the cache? (Try `dbtf clean` then rerun)

### "Contract error but SQL looks correct"

**Check:**
1. Data types match exactly (including precision: `number(38,0)` vs `number(12,2)`)
2. All columns in SQL are in YAML
3. All columns in YAML are in SQL
4. No typos in column names

**Tip:** Use `dbtf compile -s model_name` to see the exact output schema

---

## 📊 Metrics of Success

After implementing contracts, you should see:

- ✅ **Fewer production incidents** from schema changes
- ✅ **Earlier detection** of breaking changes (in CI/CD)
- ✅ **Better documentation** (contracts = live API spec)
- ✅ **Safer refactoring** (internal logic can change, interface stays stable)
- ✅ **Cross-team confidence** (consumers trust stable interfaces)

---

## 🚀 Next Steps

### To Use Contracts in Your Own Models:

1. **Identify candidates:**
   - Models consumed by other teams
   - Models feeding BI tools
   - Public models in a Data Mesh

2. **Add contract configuration:**
   - Set `contract: enforced: true`
   - Add `data_type` to every column
   - Set `access: public` if cross-team

3. **Test the contract:**
   - Run the model → Should succeed
   - Make a breaking change → Should fail
   - Fix the contract → Should succeed

4. **Document and communicate:**
   - Update dbt docs
   - Notify downstream consumers
   - Set up CI/CD to enforce contracts

---

## 📖 Additional Resources

### dbt Documentation
- [Model Contracts](https://docs.getdbt.com/docs/collaborate/govern/model-contracts)
- [Model Versions](https://docs.getdbt.com/docs/collaborate/govern/model-versions)
- [Model Access](https://docs.getdbt.com/docs/collaborate/govern/model-access)
- [Groups](https://docs.getdbt.com/docs/collaborate/govern/project-dependencies)

### Related Demo Assets
- `local_docs/dbt-s3-integration-guide.md` - External tables and S3 integration
- `models/demo_examples/materializations/` - Incremental strategies
- `snapshots/demo_snapshots.sql` - SCD-2 history tracking

---

## 🤝 Contributing

Found an issue or have a suggestion? Update these docs and share with the team!

**Maintainer:** Data Platform Team  
**Last Updated:** November 26, 2025  
**dbt Version:** dbt-fusion 2.0.0-preview.72

