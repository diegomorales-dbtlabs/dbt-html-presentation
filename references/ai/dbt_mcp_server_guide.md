# dbt-MCP Server Integration Guide

## Overview

The **dbt Model Context Protocol (MCP) Server** is an AI-powered interface that connects your IDE (VS Code, Cursor) directly to your dbt Cloud Platform. It enables AI assistants to understand your dbt project's metadata, lineage, semantic layer, and health status—allowing for intelligent code generation, natural language queries, and automated documentation.

This guide covers the **Remote dbt-MCP Server**, which connects to your dbt Cloud environment and provides real-time access to your production metadata.

---

## What is MCP (Model Context Protocol)?

MCP is an open protocol that standardizes how AI applications connect to external data sources and tools. Think of it as a "USB-C for AI"—a universal connector that lets AI assistants plug into various systems.

**Key Benefits:**
- **Context-Aware AI**: Your AI assistant understands your actual dbt models, not just generic SQL
- **Real-Time Metadata**: Access production lineage, freshness status, and test results
- **Semantic Layer Integration**: Query metrics using natural language
- **Automated Code Generation**: Generate staging models and source YAMLs automatically

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Your Local Environment                        │
│  ┌──────────────┐     ┌──────────────┐     ┌───────────────────┐   │
│  │  VS Code /   │────▶│  MCP Client  │────▶│  AI Assistant     │   │
│  │  Cursor IDE  │     │  (Built-in)  │     │  (Claude, etc.)   │   │
│  └──────────────┘     └──────────────┘     └───────────────────┘   │
│                              │                                       │
└──────────────────────────────┼───────────────────────────────────────┘
                               │
                               │ HTTPS (Secure)
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      dbt Cloud Platform                              │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                    dbt-MCP Server                             │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────────────────┐  │   │
│  │  │ Discovery  │  │  Semantic  │  │    Administrative      │  │   │
│  │  │   API      │  │  Layer API │  │       API              │  │   │
│  │  └────────────┘  └────────────┘  └────────────────────────┘  │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                              │                                       │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │              dbt Cloud Metadata & Artifacts                   │   │
│  │  • Manifest.json  • Run Results  • Lineage Graph              │   │
│  │  • Semantic Models  • Metrics  • Source Freshness             │   │
│  └──────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Setup & Configuration

### Prerequisites

1. **dbt Cloud Account** with access to:
   - A dbt Cloud environment (Production or Staging)
   - Service Token with appropriate permissions
   
2. **IDE**: VS Code or Cursor (both support MCP)

3. **dbt Cloud Service Token** with these scopes:
   - `metadata:read` - For model/lineage information
   - `semantic-layer:read` - For metrics queries
   - `job:read` - For job status and health

### Step 1: Generate a dbt Cloud Service Token

1. Navigate to **dbt Cloud** → **Account Settings** → **Service Tokens**
2. Click **+ New Token**
3. Name it (e.g., `mcp-local-dev`)
4. Assign permissions:
   - **Metadata Only** - Minimum for discovery tools
   - **Semantic Layer Only** - Required for metrics queries
   - **Job Admin** - If you want to trigger jobs (optional)
5. Copy the token—you won't see it again!

### Step 2: Find Your Environment IDs

You'll need your **Account ID** and **Environment ID**:

1. Go to **dbt Cloud** → **Deploy** → **Environments**
2. Click on your Production (or target) environment
3. The URL contains both IDs:
   ```
   https://cloud.getdbt.com/deploy/{ACCOUNT_ID}/projects/{PROJECT_ID}/environments/{ENVIRONMENT_ID}
   ```

### Step 3: Configure MCP in Your IDE

#### For Cursor

1. Open **Settings** → **MCP Servers**
2. Click **Add Server** (or edit `.cursor/mcp.json`)
3. Add the following configuration:

```json
{
  "mcpServers": {
    "dbt-cloud": {
      "command": "npx",
      "args": [
        "-y",
        "@dbt-labs/mcp-server-dbt-cloud@latest"
      ],
      "env": {
        "DBT_CLOUD_API_KEY": "your-service-token-here",
        "DBT_CLOUD_ACCOUNT_ID": "your-account-id",
        "DBT_CLOUD_ENVIRONMENT_ID": "your-environment-id",
        "DBT_CLOUD_HOST": "cloud.getdbt.com"
      }
    }
  }
}
```

#### For VS Code

1. Install the **MCP extension** from the marketplace
2. Create/edit `.vscode/mcp.json`:

```json
{
  "servers": {
    "dbt-cloud": {
      "command": "npx",
      "args": ["-y", "@dbt-labs/mcp-server-dbt-cloud@latest"],
      "env": {
        "DBT_CLOUD_API_KEY": "${env:DBT_CLOUD_API_KEY}",
        "DBT_CLOUD_ACCOUNT_ID": "${env:DBT_CLOUD_ACCOUNT_ID}",
        "DBT_CLOUD_ENVIRONMENT_ID": "${env:DBT_CLOUD_ENVIRONMENT_ID}"
      }
    }
  }
}
```

> **Security Tip**: Store sensitive values in environment variables or a `.env` file (and add it to `.gitignore`).

### Step 4: Verify Connection

After configuring, restart your IDE. You should see the MCP server status indicator. Test it by asking your AI assistant:

> "What models are in my dbt project?"

---

## Available Tools & Capabilities

The dbt-MCP Server exposes the following tool categories:

### 1. Model Discovery Tools

| Tool | Description | Example Use |
|------|-------------|-------------|
| `get_all_models` | List all models with names and descriptions | "Show me all models in this project" |
| `get_mart_models` | List presentation layer (mart) models | "What are my mart models?" |
| `get_model_details` | Get compiled SQL, columns, database/schema | "Show me the SQL for `fct_orders`" |
| `get_model_parents` | Get upstream dependencies | "What does `fct_orders` depend on?" |
| `get_model_children` | Get downstream dependencies | "What models use `stg_customers`?" |
| `get_related_models` | Semantic search for similar models | "Find models related to revenue" |

**Example Interaction:**
```
User: "What columns are in my orders fact table?"

AI: [Uses get_model_details with uniqueId="model.my_project.fct_orders"]
    
    The fct_orders model has these columns:
    - order_id (INTEGER) - Primary key
    - customer_id (INTEGER) - FK to dim_customers  
    - order_date (DATE) - When the order was placed
    - total_amount (DECIMAL) - Order total in USD
    ...
```

### 2. Model Health & Observability Tools

| Tool | Description | Example Use |
|------|-------------|-------------|
| `get_model_health` | Check execution status, test results, freshness | "Is my orders model healthy?" |

**Health Assessment:**
- ✅ **Healthy**: Last run succeeded, tests passed, sources fresh
- ⚠️ **Questionable**: Source freshness warnings, no recent runs
- ❌ **Unhealthy**: Failed runs, failed tests, stale sources

### 3. Source Management Tools

| Tool | Description | Example Use |
|------|-------------|-------------|
| `get_all_sources` | List all source tables with freshness status | "Show me all sources" |
| `get_source_details` | Get source columns, database, schema, freshness | "What columns are in the raw_orders source?" |

### 4. Exposure Tools

| Tool | Description | Example Use |
|------|-------------|-------------|
| `get_exposures` | List dashboards/reports that depend on dbt | "What exposures use my models?" |
| `get_exposure_details` | Get owner, maturity, parent models | "Who owns the revenue dashboard?" |

### 5. Semantic Layer Tools (Metrics)

| Tool | Description | Example Use |
|------|-------------|-------------|
| `list_metrics` | List all defined metrics | "What metrics are available?" |
| `list_saved_queries` | List pre-built metric queries | "Show me saved queries" |
| `get_dimensions` | Get dimensions for specific metrics | "What dimensions can I use with revenue?" |
| `get_entities` | Get entities for specific metrics | "What entities relate to orders?" |
| `query_metrics` | Execute metric queries | "What was revenue last month?" |
| `get_metrics_compiled_sql` | Get the SQL behind a metric query | "Show me the SQL for monthly revenue" |

**Example Metric Query:**
```
User: "What were our total sales by product category last quarter?"

AI: [Uses list_metrics to find "total_sales"]
    [Uses get_dimensions to find "product_category" and "metric_time"]
    [Uses query_metrics with appropriate parameters]
    
    Here are total sales by product category for Q3 2024:
    
    | Product Category | Total Sales |
    |-----------------|-------------|
    | Electronics     | $1,234,567  |
    | Clothing        | $890,123    |
    | Home & Garden   | $456,789    |
```

### 6. SQL Generation Tools

| Tool | Description | Example Use |
|------|-------------|-------------|
| `text_to_sql` | Generate SQL from natural language | "Write a query to find top customers" |

---

## Practical Use Cases

### Use Case 1: Generate Staging Models from Sources

```
User: "Create a staging model for the raw_customers source"

AI Assistant Actions:
1. get_all_sources → Finds source.my_project.raw_data.customers
2. get_source_details → Gets column list and types
3. Generates stg_customers.sql with:
   - Column renaming (snake_case)
   - Type casting
   - Basic cleaning
4. Generates _stg_customers.yml with schema and tests
```

### Use Case 2: Impact Analysis Before Changes

```
User: "What would break if I remove the customer_id column from stg_customers?"

AI Assistant Actions:
1. get_model_children → Finds all downstream models
2. get_model_details for each child → Checks which use customer_id
3. Reports affected models and their impact
```

### Use Case 3: Debug Failing Pipeline

```
User: "Why is my orders_mart model showing stale data?"

AI Assistant Actions:
1. get_model_health → Checks execution status
2. get_model_parents → Gets upstream dependencies  
3. get_all_sources for parents → Checks source freshness
4. Reports: "The raw_orders source hasn't been refreshed in 48 hours"
```

### Use Case 4: Natural Language Data Questions

```
User: "How many new customers did we acquire last month by region?"

AI Assistant Actions:
1. list_metrics → Finds "new_customers" metric
2. get_dimensions → Confirms "region" and "metric_time" available
3. query_metrics → Executes the query
4. Returns formatted results
```

---

## Security Considerations

### Token Management

| Practice | Recommendation |
|----------|----------------|
| Storage | Use environment variables, never commit tokens |
| Rotation | Rotate service tokens quarterly |
| Scope | Use minimum required permissions |
| Audit | Review token usage in dbt Cloud audit logs |

### Network Security

- MCP connections use HTTPS/TLS encryption
- dbt Cloud IPs can be allowlisted if needed
- Consider VPN or private link for sensitive environments

### Data Access

- The MCP server respects your dbt Cloud RBAC
- Service tokens inherit permissions from the creating user
- Semantic Layer queries execute with warehouse credentials configured in dbt Cloud

---

## Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| "Connection refused" | Check API key and ensure environment is deployed |
| "No models found" | Verify environment has a successful run with artifacts |
| "Permission denied" | Check service token scopes |
| "Metrics unavailable" | Ensure Semantic Layer is enabled in your dbt Cloud plan |

### Debug Mode

Add to your MCP config for verbose logging:
```json
{
  "env": {
    "DEBUG": "true",
    "LOG_LEVEL": "debug"
  }
}
```

---

## Best Practices

1. **Use Production Metadata**: Connect to your production environment for accurate lineage and freshness data

2. **Keep Artifacts Fresh**: Run `dbt docs generate` in your CI/CD to keep metadata current

3. **Leverage Semantic Layer**: Define metrics in dbt for consistent, governed data access through AI

4. **Document Your Models**: Good descriptions in YAML files make AI responses more accurate

5. **Test Thoroughly**: Healthy models (passing tests) give AI confidence in data quality

---

## Related Resources

- [dbt-MCP Server GitHub](https://github.com/dbt-labs/mcp-server-dbt-cloud)
- [MCP Protocol Specification](https://modelcontextprotocol.io/)
- [dbt Cloud API Documentation](https://docs.getdbt.com/dbt-cloud/api-v2)
- [dbt Semantic Layer Documentation](https://docs.getdbt.com/docs/build/about-metricflow)

---

## Summary

The dbt-MCP Server transforms your AI assistant from a generic coding helper into a context-aware dbt expert. By connecting directly to your dbt Cloud metadata, it enables:

- **Intelligent code generation** based on your actual models and sources
- **Real-time health monitoring** and debugging assistance
- **Natural language data exploration** through the Semantic Layer
- **Impact analysis** and documentation automation

This is not about replacing dbt developers—it's about augmenting their capabilities with AI that truly understands their data platform.

