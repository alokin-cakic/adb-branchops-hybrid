# adb-branchops-hybrid

**Solution 4 - non-critical, hybrid compute (classic job cluster).** Same
data and business logic as `adb-branchops-serverless` (branch footfall,
teller transactions, staffing, wait times, satisfaction) - deployed a
second time on classic compute specifically to compare the two compute
patterns side-by-side. Not replicated.

Part of the NLB Azure Databricks "DIY DR" proof-of-concept. Platform
prerequisites are provisioned by `adb-platform-infra`.

## What's in here

| Path | Purpose |
|---|---|
| `src/pipelines/01-03_*.py` | Lakeflow Declarative Pipeline (classic cluster, `Standard_D4s_v5`, single node): bronze → silver → gold - **identical code** to `adb-branchops-serverless`'s copies |
| `src/jobs/reference_data_refresh.py` | Loads the branches reference CSV |
| `dashboards/branch_performance.lvdash.json` | Branch performance table (same layout as the serverless variant) |
| `resources/*.yml` | Bundle resources: pipeline (classic cluster), orchestration job (classic cluster), serverless SQL warehouse, dashboard |

Only `resources/pipeline.yml` and `resources/job.yml` differ from the
serverless variant (`serverless: false` + explicit cluster spec instead of
no cluster block) - every `.py` file is byte-for-byte the same.

## Deploy

```powershell
databricks bundle validate -t prod
databricks bundle deploy -t prod
databricks bundle run branchops_orchestration -t prod   # or wait for the daily 06:00 schedule
```

## Not replicated

No `dr` target, no Deep Clone job - this solution stays in France Central
only, by design (non-critical).




