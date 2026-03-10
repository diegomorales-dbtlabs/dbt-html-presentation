# dbt Cloud API Integration Guide

## Overview

The **dbt Cloud API** is the foundation that powers all programmatic interactions with your dbt Cloud platform. The dbt-MCP Server (covered in the companion guide) is built on top of these APIs, but understanding the underlying API unlocks additional capabilities:

- **Trigger jobs** programmatically from external systems
- **Monitor pipeline health** and build observability dashboards
- **Automate administrative tasks** like environment management
- **Integrate dbt into broader data platforms** and orchestration tools

This guide covers how to use the dbt Cloud APIs directly for scenarios beyond what the MCP Server provides.

---

## API Architecture

dbt Cloud provides multiple API endpoints, each serving different purposes:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        dbt Cloud API Ecosystem                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌────────────────────┐    ┌────────────────────┐                       │
│  │   Administrative   │    │    Discovery API   │                       │
│  │       API v2       │    │    (GraphQL)       │                       │
│  │                    │    │                    │                       │
│  │  • Job Management  │    │  • Model Metadata  │                       │
│  │  • Run Triggers    │    │  • Lineage Graphs  │                       │
│  │  • Environment     │    │  • Source Health   │                       │
│  │  • Project Config  │    │  • Test Results    │                       │
│  └────────────────────┘    └────────────────────┘                       │
│                                                                          │
│  ┌────────────────────┐    ┌────────────────────┐                       │
│  │  Semantic Layer    │    │    Webhooks        │                       │
│  │      API           │    │    (Outbound)      │                       │
│  │                    │    │                    │                       │
│  │  • Metric Queries  │    │  • Run Complete    │                       │
│  │  • Dimensions      │    │  • Job Failed      │                       │
│  │  • Saved Queries   │    │  • Model Status    │                       │
│  └────────────────────┘    └────────────────────┘                       │
│                                                                          │
├─────────────────────────────────────────────────────────────────────────┤
│                    ▲                                                     │
│                    │ Built On                                            │
│                    ▼                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                      dbt-MCP Server                              │    │
│  │   Wraps APIs into AI-friendly tools with context management      │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Authentication

All dbt Cloud APIs use **Bearer Token** authentication.

### Creating a Service Token

1. Navigate to **dbt Cloud** → **Account Settings** → **Service Tokens**
2. Click **+ New Token**
3. Assign permissions based on your use case:

| Permission Set | API Access | Use Case |
|----------------|------------|----------|
| **Metadata Only** | Discovery API | Read-only model/lineage info |
| **Job Admin** | Admin API (Jobs) | Trigger and monitor runs |
| **Account Admin** | Full Admin API | Environment/project management |
| **Semantic Layer Only** | Semantic Layer API | Query metrics |

### Using the Token

Include in all API requests:

```bash
curl -H "Authorization: Bearer dbtc_your_token_here" \
     -H "Content-Type: application/json" \
     https://cloud.getdbt.com/api/v2/accounts/
```

---

## Administrative API v2

### Base URL

```
https://cloud.getdbt.com/api/v2/
```

For single-tenant or regional deployments:
- EMEA: `https://emea.dbt.com/api/v2/`
- AU: `https://au.dbt.com/api/v2/`

### Key Endpoints

#### 1. Trigger a Job Run

**POST** `/accounts/{account_id}/jobs/{job_id}/run/`

This is the most commonly used endpoint—trigger dbt jobs from external systems.

```bash
curl -X POST \
  -H "Authorization: Bearer $DBT_CLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "cause": "Triggered by data pipeline",
    "git_branch": "main",
    "schema_override": "dbt_ci_pr_123",
    "steps_override": ["dbt run --select orders+"]
  }' \
  "https://cloud.getdbt.com/api/v2/accounts/${ACCOUNT_ID}/jobs/${JOB_ID}/run/"
```

**Request Body Options:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `cause` | string | Descriptive reason for the run (appears in UI) |
| `git_branch` | string | Override the default branch |
| `git_sha` | string | Run against a specific commit |
| `schema_override` | string | Use a different target schema |
| `dbt_version_override` | string | Override dbt version |
| `target_name_override` | string | Override target name |
| `steps_override` | array | Override job commands |

**Response:**

```json
{
  "data": {
    "id": 12345678,
    "trigger_id": null,
    "account_id": 12345,
    "environment_id": 67890,
    "project_id": 11111,
    "job_definition_id": 22222,
    "status": 1,
    "status_humanized": "Queued",
    "created_at": "2024-01-15T10:30:00.000Z",
    "started_at": null,
    "finished_at": null,
    "href": "https://cloud.getdbt.com/api/v2/accounts/12345/runs/12345678/"
  }
}
```

#### 2. Get Run Status

**GET** `/accounts/{account_id}/runs/{run_id}/`

Poll this endpoint to check if a triggered run has completed.

```bash
curl -H "Authorization: Bearer $DBT_CLOUD_API_KEY" \
  "https://cloud.getdbt.com/api/v2/accounts/${ACCOUNT_ID}/runs/${RUN_ID}/"
```

**Status Codes:**

| Status | Humanized | Description |
|--------|-----------|-------------|
| 1 | Queued | Waiting to start |
| 2 | Starting | Initializing environment |
| 3 | Running | Executing dbt commands |
| 10 | Success | Completed successfully |
| 20 | Error | Failed with errors |
| 30 | Cancelled | User cancelled |

#### 3. List Job Runs

**GET** `/accounts/{account_id}/runs/`

Get historical runs with filtering.

```bash
curl -H "Authorization: Bearer $DBT_CLOUD_API_KEY" \
  "https://cloud.getdbt.com/api/v2/accounts/${ACCOUNT_ID}/runs/?job_definition_id=${JOB_ID}&status=10&limit=10"
```

**Query Parameters:**

| Parameter | Description |
|-----------|-------------|
| `job_definition_id` | Filter by job |
| `status` | Filter by status code |
| `limit` | Number of results (default 100) |
| `offset` | Pagination offset |
| `order_by` | Sort field (`-id` for newest first) |

#### 4. Get Run Artifacts

**GET** `/accounts/{account_id}/runs/{run_id}/artifacts/{path}`

Download artifacts generated by a run.

```bash
# Get manifest.json
curl -H "Authorization: Bearer $DBT_CLOUD_API_KEY" \
  "https://cloud.getdbt.com/api/v2/accounts/${ACCOUNT_ID}/runs/${RUN_ID}/artifacts/manifest.json"

# Get run_results.json
curl -H "Authorization: Bearer $DBT_CLOUD_API_KEY" \
  "https://cloud.getdbt.com/api/v2/accounts/${ACCOUNT_ID}/runs/${RUN_ID}/artifacts/run_results.json"
```

**Available Artifacts:**

| Artifact | Description |
|----------|-------------|
| `manifest.json` | Full project metadata, lineage |
| `run_results.json` | Execution results, timing, status |
| `catalog.json` | Database catalog information |
| `sources.json` | Source freshness results |

---

## Discovery API (GraphQL)

The Discovery API provides rich metadata through GraphQL, enabling complex queries about your dbt project.

### Endpoint

```
https://metadata.cloud.getdbt.com/graphql
```

### Example Queries

#### Get All Models with Lineage

```graphql
query GetModelsWithLineage($environmentId: BigInt!) {
  environment(id: $environmentId) {
    definition {
      models {
        uniqueId
        name
        description
        database
        schema
        alias
        parents {
          uniqueId
          name
          resourceType
        }
        children {
          uniqueId
          name
          resourceType
        }
        columns {
          name
          description
          type
        }
      }
    }
  }
}
```

#### Check Source Freshness

```graphql
query GetSourceFreshness($environmentId: BigInt!) {
  environment(id: $environmentId) {
    applied {
      sources {
        uniqueId
        name
        sourceName
        database
        schema
        maxLoadedAt
        maxLoadedAtTimeAgoInS
        freshnessStatus
      }
    }
  }
}
```

#### Get Test Results

```graphql
query GetTestResults($environmentId: BigInt!) {
  environment(id: $environmentId) {
    applied {
      tests {
        uniqueId
        name
        status
        executionTime
        message
        attachedNode
      }
    }
  }
}
```

### Making GraphQL Requests

```bash
curl -X POST \
  -H "Authorization: Bearer $DBT_CLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "query GetModels($envId: BigInt!) { environment(id: $envId) { definition { models { name } } } }",
    "variables": {"envId": 12345}
  }' \
  "https://metadata.cloud.getdbt.com/graphql"
```

---

## Semantic Layer API

The Semantic Layer API enables querying metrics defined in your dbt project.

### Endpoint

```
https://semantic-layer.cloud.getdbt.com/api/graphql
```

### Example: Query a Metric

```graphql
query GetRevenue {
  createQuery(
    environmentId: 12345
    metrics: [{name: "revenue"}]
    groupBy: [{name: "metric_time", grain: MONTH}]
    where: [{sql: "{{ TimeDimension('metric_time', 'MONTH') }} >= '2024-01-01'"}]
    orderBy: [{name: "metric_time", descending: false}]
    limit: 12
  ) {
    queryId
    status
    sql
    result {
      data
      error
    }
  }
}
```

---

## Webhooks (Event-Driven Integration)

dbt Cloud can push events to your systems via webhooks.

### Available Events

| Event | Trigger | Use Case |
|-------|---------|----------|
| `job.run.started` | Run begins | Start dependent processes |
| `job.run.completed` | Run finishes (any status) | Notify stakeholders |
| `job.run.errored` | Run fails | Alert on-call engineer |

### Webhook Payload Example

```json
{
  "accountId": 12345,
  "eventId": "wev_abc123",
  "eventType": "job.run.completed",
  "timestamp": "2024-01-15T12:00:00.000Z",
  "data": {
    "runId": 67890,
    "jobId": 11111,
    "jobName": "Daily Production Run",
    "runStatus": "Success",
    "runStatusCode": 10,
    "runStartedAt": "2024-01-15T11:30:00.000Z",
    "runFinishedAt": "2024-01-15T12:00:00.000Z",
    "environment": "Production"
  }
}
```

### Setting Up Webhooks

1. Navigate to **dbt Cloud** → **Account Settings** → **Webhooks**
2. Click **Create Webhook**
3. Configure:
   - **Name**: Descriptive name
   - **Events**: Select events to subscribe
   - **Endpoint URL**: Your receiving endpoint
   - **Secret**: For signature verification

---

## Practical Integration Patterns

### Pattern 1: Orchestration Integration (Airflow/Dagster)

Trigger dbt jobs as part of a larger pipeline:

```python
import requests
import time

def trigger_dbt_job(account_id: int, job_id: int, api_key: str, cause: str = "Orchestrator trigger"):
    """Trigger a dbt Cloud job and wait for completion."""
    
    base_url = "https://cloud.getdbt.com/api/v2"
    headers = {
        "Authorization": f"Bearer {api_key}",
        "Content-Type": "application/json"
    }
    
    # Trigger the run
    trigger_url = f"{base_url}/accounts/{account_id}/jobs/{job_id}/run/"
    response = requests.post(trigger_url, headers=headers, json={"cause": cause})
    response.raise_for_status()
    
    run_id = response.json()["data"]["id"]
    print(f"Triggered run {run_id}")
    
    # Poll for completion
    status_url = f"{base_url}/accounts/{account_id}/runs/{run_id}/"
    while True:
        status_response = requests.get(status_url, headers=headers)
        status = status_response.json()["data"]["status"]
        status_humanized = status_response.json()["data"]["status_humanized"]
        
        print(f"Run status: {status_humanized}")
        
        if status == 10:  # Success
            return {"status": "success", "run_id": run_id}
        elif status in [20, 30]:  # Error or Cancelled
            raise Exception(f"Run failed with status: {status_humanized}")
        
        time.sleep(30)  # Poll every 30 seconds

# Usage in Airflow
from airflow.operators.python import PythonOperator

trigger_dbt = PythonOperator(
    task_id='trigger_dbt_production',
    python_callable=trigger_dbt_job,
    op_kwargs={
        'account_id': 12345,
        'job_id': 67890,
        'api_key': '{{ var.value.dbt_cloud_api_key }}',
        'cause': 'Airflow daily pipeline'
    }
)
```

### Pattern 2: CI/CD Integration (GitHub Actions)

Run dbt on pull requests:

```yaml
# .github/workflows/dbt-ci.yml
name: dbt CI

on:
  pull_request:
    branches: [main]

jobs:
  dbt-ci:
    runs-on: ubuntu-latest
    steps:
      - name: Trigger dbt Cloud CI Job
        env:
          DBT_CLOUD_API_KEY: ${{ secrets.DBT_CLOUD_API_KEY }}
          ACCOUNT_ID: ${{ vars.DBT_CLOUD_ACCOUNT_ID }}
          JOB_ID: ${{ vars.DBT_CLOUD_CI_JOB_ID }}
        run: |
          # Trigger the job with PR context
          RUN_RESPONSE=$(curl -s -X POST \
            -H "Authorization: Bearer $DBT_CLOUD_API_KEY" \
            -H "Content-Type: application/json" \
            -d "{
              \"cause\": \"PR #${{ github.event.pull_request.number }}: ${{ github.event.pull_request.title }}\",
              \"git_sha\": \"${{ github.event.pull_request.head.sha }}\",
              \"schema_override\": \"dbt_ci_pr_${{ github.event.pull_request.number }}\"
            }" \
            "https://cloud.getdbt.com/api/v2/accounts/${ACCOUNT_ID}/jobs/${JOB_ID}/run/")
          
          RUN_ID=$(echo $RUN_RESPONSE | jq -r '.data.id')
          echo "Triggered run: $RUN_ID"
          
          # Wait for completion
          while true; do
            STATUS=$(curl -s \
              -H "Authorization: Bearer $DBT_CLOUD_API_KEY" \
              "https://cloud.getdbt.com/api/v2/accounts/${ACCOUNT_ID}/runs/${RUN_ID}/" \
              | jq -r '.data.status')
            
            if [ "$STATUS" = "10" ]; then
              echo "✅ dbt run succeeded"
              exit 0
            elif [ "$STATUS" = "20" ] || [ "$STATUS" = "30" ]; then
              echo "❌ dbt run failed"
              exit 1
            fi
            
            echo "Run status: $STATUS - waiting..."
            sleep 30
          done
```

### Pattern 3: Observability Dashboard

Build a monitoring dashboard with run metrics:

```python
import requests
import pandas as pd
from datetime import datetime, timedelta

def get_run_metrics(account_id: int, job_id: int, api_key: str, days: int = 7):
    """Fetch run history and calculate metrics."""
    
    base_url = "https://cloud.getdbt.com/api/v2"
    headers = {"Authorization": f"Bearer {api_key}"}
    
    # Get runs from the last N days
    runs_url = f"{base_url}/accounts/{account_id}/runs/"
    params = {
        "job_definition_id": job_id,
        "limit": 100,
        "order_by": "-id"
    }
    
    response = requests.get(runs_url, headers=headers, params=params)
    runs = response.json()["data"]
    
    # Calculate metrics
    df = pd.DataFrame(runs)
    df['created_at'] = pd.to_datetime(df['created_at'])
    df['finished_at'] = pd.to_datetime(df['finished_at'])
    df['duration_minutes'] = (df['finished_at'] - df['created_at']).dt.total_seconds() / 60
    
    # Filter to recent runs
    cutoff = datetime.now() - timedelta(days=days)
    df = df[df['created_at'] > cutoff]
    
    metrics = {
        "total_runs": len(df),
        "success_rate": (df['status'] == 10).mean() * 100,
        "avg_duration_minutes": df[df['status'] == 10]['duration_minutes'].mean(),
        "max_duration_minutes": df[df['status'] == 10]['duration_minutes'].max(),
        "failed_runs": (df['status'] == 20).sum(),
    }
    
    return metrics

# Usage
metrics = get_run_metrics(12345, 67890, "your_api_key")
print(f"Success Rate: {metrics['success_rate']:.1f}%")
print(f"Avg Duration: {metrics['avg_duration_minutes']:.1f} min")
```

### Pattern 4: Slack Alerting on Failures

Using webhooks to send Slack alerts:

```python
# Lambda function for webhook endpoint
import json
import requests

def lambda_handler(event, context):
    body = json.loads(event['body'])
    
    if body['eventType'] == 'job.run.errored':
        run_data = body['data']
        
        slack_message = {
            "blocks": [
                {
                    "type": "header",
                    "text": {
                        "type": "plain_text",
                        "text": "❌ dbt Job Failed",
                        "emoji": True
                    }
                },
                {
                    "type": "section",
                    "fields": [
                        {"type": "mrkdwn", "text": f"*Job:* {run_data['jobName']}"},
                        {"type": "mrkdwn", "text": f"*Environment:* {run_data['environment']}"},
                        {"type": "mrkdwn", "text": f"*Run ID:* {run_data['runId']}"},
                        {"type": "mrkdwn", "text": f"*Status:* {run_data['runStatus']}"}
                    ]
                },
                {
                    "type": "actions",
                    "elements": [
                        {
                            "type": "button",
                            "text": {"type": "plain_text", "text": "View Run"},
                            "url": f"https://cloud.getdbt.com/deploy/{body['accountId']}/runs/{run_data['runId']}"
                        }
                    ]
                }
            ]
        }
        
        requests.post(
            "https://hooks.slack.com/services/YOUR/SLACK/WEBHOOK",
            json=slack_message
        )
    
    return {"statusCode": 200, "body": "OK"}
```

---

## How MCP Server Uses These APIs

The dbt-MCP Server wraps these APIs to provide a simplified, AI-friendly interface:

| MCP Tool | Underlying API |
|----------|----------------|
| `get_all_models` | Discovery API (GraphQL) |
| `get_model_details` | Discovery API (GraphQL) |
| `get_model_health` | Discovery API + Admin API |
| `get_all_sources` | Discovery API (GraphQL) |
| `query_metrics` | Semantic Layer API |
| `text_to_sql` | Semantic Layer API |

**Why use MCP instead of direct API calls?**

| Aspect | Direct API | MCP Server |
|--------|------------|------------|
| Context Management | Manual | Automatic |
| Query Building | Write GraphQL/REST | Natural language |
| Error Handling | Implement yourself | Built-in |
| Caching | Implement yourself | Built-in |
| AI Integration | Custom development | Out-of-the-box |

---

## Rate Limits & Best Practices

### Rate Limits

| API | Limit | Notes |
|-----|-------|-------|
| Admin API | 100 requests/minute | Per service token |
| Discovery API | 200 requests/minute | Per service token |
| Semantic Layer | 100 queries/minute | Depends on plan |

### Best Practices

1. **Cache Discovery API responses** - Metadata doesn't change frequently
2. **Use webhooks over polling** - More efficient than status polling
3. **Implement exponential backoff** - For retries on rate limits
4. **Batch artifact downloads** - Get all needed files in one session
5. **Store tokens securely** - Use secrets managers, not environment files

---

## Summary

The dbt Cloud API provides programmatic access to:

- **Job triggering and monitoring** via the Admin API
- **Metadata and lineage** via the Discovery API
- **Metrics queries** via the Semantic Layer API
- **Event-driven workflows** via Webhooks

The **dbt-MCP Server** builds on these APIs to provide an AI-native interface, making it easy for AI assistants to understand and work with your dbt project. For scenarios requiring direct integration—like orchestration, CI/CD, or custom dashboards—the underlying APIs are fully documented and accessible.

Together, these tools enable a powerful combination: **AI-assisted development** during authoring and **automated operations** in production.

