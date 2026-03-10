# 🔒 Model Contracts Live Demo Script

This script provides **copy-paste commands** to demonstrate model contracts in action.

---

## 🎬 Setup: Verify Current State

Before starting, ensure the model builds successfully:

```bash
# Navigate to project root
cd /Users/diegomorales/Documents/code/dbt_projects/dbt_fusion/dbt_fusion_shared_sa_demo/sa-standard-shared-demo

# Build the model to confirm it works
dbtf run -s dim_customers_v1
```

**✅ Expected:** Build succeeds with contract enforced.

---

## 📋 Demo Scenario 1: Adding a Column Without Updating Contract

### Step 1: Modify the SQL Model

Open `models/marts/core/dim_customers_v1.sql` and add a new column.

**Find this section (around line 38-40):**
```sql
customer.market_segment,
customer_tier.lifetime_value,
customer_tier.tier_name
```

**Change it to:**
```sql
customer.market_segment,
customer_tier.lifetime_value,
customer_tier.tier_name,
-- NEW COLUMN: Not in contract!
case 
    when customer.account_balance > 5000 then 'Y'
    else 'N' 
end as is_premium_customer
```

### Step 2: Try to Run the Model

```bash
dbtf run -s dim_customers_v1
```

**❌ Expected Result:**
```
Contract Error in model dim_customers_v1 (models/marts/core/dim_customers_v1.sql)
  This model has an enforced contract that failed.
  
  Please ensure the name, data_type, and number of columns in your contract 
  match the columns in your model's resulting table.
  
  Missing columns in contract:
    - is_premium_customer
```

### Step 3: Fix by Updating the Contract

Open `models/marts/core/core.yml` and add the column definition.

**Find the dim_customers columns section (around line 54-56):**
```yaml
      - name: tier_name
        data_type: string
        description: tier of the customer
      - name: is_high_value  # This is for v2
```

**Add BEFORE `is_high_value`:**
```yaml
      - name: tier_name
        data_type: string
        description: tier of the customer
      - name: is_premium_customer
        data_type: varchar(1)
        description: Premium customer flag (Y/N) based on account balance > 5000
      - name: is_high_value  # This is for v2
```

### Step 4: Run Again

```bash
dbtf run -s dim_customers_v1
```

**✅ Expected:** Build succeeds! Contract is now aligned with model output.

### Step 5: Revert Changes

**Undo SQL change:** Remove the `is_premium_customer` calculation from `dim_customers_v1.sql`

**Undo YAML change:** Remove the `is_premium_customer` column from `core.yml`

```bash
# Verify it still works
dbtf run -s dim_customers_v1
```

---

## 🔄 Demo Scenario 2: Changing a Column Data Type

### Step 1: Change Column Type in SQL

Open `models/marts/core/dim_customers_v1.sql`

**Find this line (around line 37):**
```sql
customer.phone_number,
customer.account_balance,
customer.market_segment,
```

**Change to:**
```sql
customer.phone_number,
cast(customer.account_balance as varchar) as account_balance,  -- ⚠️ Changed type!
customer.market_segment,
```

### Step 2: Try to Run

```bash
dbtf run -s dim_customers_v1
```

**❌ Expected Result:**
```
Contract Error in model dim_customers_v1
  
  Data type mismatch for column 'account_balance':
    Contract: number(38,0)
    Model:    varchar
```

### Step 3: Understand Why This is Blocked

**Talk Track:**
"This is a **breaking change**. Downstream queries doing aggregations like `SUM(account_balance)` or `AVG(account_balance)` would break if we changed this to text. The contract prevents us from silently breaking downstream consumers."

### Step 4: Proper Fix (If You REALLY Need This Change)

**Option A: Update Contract (Breaking Change - Use Versioning)**

This is a breaking change, so you should:
1. Keep v1 as-is (with `number` type)
2. Create v2 with the new type
3. Let consumers migrate over time

**Option B: Revert the Change**

Remove the `cast()` and keep `account_balance` as a number:
```sql
customer.phone_number,
customer.account_balance,  -- Reverted to original
customer.market_segment,
```

```bash
# Verify it works again
dbtf run -s dim_customers_v1
```

---

## 🗑️ Demo Scenario 3: Removing a Column

### Step 1: Comment Out a Column

Open `models/marts/core/dim_customers_v1.sql`

**Find (around line 33-36):**
```sql
{# nation.nation_key as nation_key, #}
nation.name as nation,
{# region.region_key as region_key, #}
region.name as region,
customer.phone_number,
```

**Change to:**
```sql
{# nation.nation_key as nation_key, #}
nation.name as nation,
{# region.region_key as region_key, #}
region.name as region,
-- customer.phone_number,  -- ⚠️ REMOVED!
```

### Step 2: Try to Run

```bash
dbtf run -s dim_customers_v1
```

**❌ Expected Result:**
```
Contract Error in model dim_customers_v1
  
  Missing required columns in model output:
    - phone_number (varchar(15))
```

### Step 3: Understand the Protection

**Talk Track:**
"Any query that references `dim_customers.phone_number` would break - dashboards, reports, downstream models. The contract prevents this silent failure. We'd need to coordinate with downstream consumers before removing this."

### Step 4: Revert

Uncomment the line:
```sql
customer.phone_number,
```

```bash
dbtf run -s dim_customers_v1
```

---

## 🎯 Demo Scenario 4: Proper Schema Evolution with Versions

This scenario shows the **correct way** to handle breaking changes.

### Current State: Two Versions Co-exist

**Show the version configuration in `core.yml` (lines 66-76):**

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
        exclude: [tier_name]  # ⚠️ Breaking change: v2 drops tier_name
latest_version: 2
```

### Run Both Versions

```bash
# Run both versions
dbtf run -s dim_customers

# Check what tables exist in your schema
dbtf ls -s dim_customers
```

**Expected output:**
- `analytics.dbt_dmorales.dim_customers_v1`
- `analytics.dbt_dmorales.dim_customers_v2`

### Target Specific Versions

```bash
# Run only v1 (deprecated, but still supported)
dbtf run -s dim_customers_v1

# Run only v2 (latest)
dbtf run -s dim_customers_v2

# Run only latest versions (useful for CI/CD)
dbtf run -s dim_customers,version:latest
```

### Talk Track: Why This Matters

"In production, both v1 and v2 run side-by-side. Existing consumers of v1 continue working without interruption. New consumers use v2. The deprecation date (2024-08-31) gives a clear timeline for migration. This is **API-style data governance** - no surprise breaking changes."

---

## 🔍 Bonus: Inspect Contract Metadata

### View Compiled SQL with Contract Check

```bash
# Compile the model (without running)
dbtf compile -s dim_customers_v1

# Check the compiled SQL in target/compiled/
cat target/compiled/.../dim_customers_v1.sql
```

### View Run Results

```bash
# After running, check results
cat target/run_results.json | jq '.results[] | select(.unique_id | contains("dim_customers"))'
```

---

## 🎓 Key Learnings Summary

| Scenario | What Happens | Why It Matters |
|----------|-------------|----------------|
| Add column without contract update | ❌ Build fails | Prevents accidental schema drift |
| Change column data type | ❌ Build fails | Prevents breaking downstream aggregations |
| Remove column | ❌ Build fails | Prevents breaking downstream queries |
| Update contract + model together | ✅ Build succeeds | Intentional, documented change |
| Use model versions | ✅ Both coexist | Non-breaking evolution for consumers |

---

## 🚀 Reset Script (Run After Demo)

To reset all changes:

```bash
# Revert any uncommitted changes
git checkout models/marts/core/dim_customers_v1.sql
git checkout models/marts/core/core.yml

# Verify everything works
dbtf run -s dim_customers_v1
```

---

## 📚 Additional Resources

- [dbt Docs: Model Contracts](https://docs.getdbt.com/docs/collaborate/govern/model-contracts)
- [dbt Docs: Model Versions](https://docs.getdbt.com/docs/collaborate/govern/model-versions)
- [dbt Docs: Model Access](https://docs.getdbt.com/docs/collaborate/govern/model-access)

