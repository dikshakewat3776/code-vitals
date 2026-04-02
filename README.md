# AI Git Analytics (Pluggable, Self-Hosted)

A modular Python system to detect AI-assisted code usage in GitLab merge requests/commits and produce analytics for dashboards.

## Architecture Diagram (Text)

```text
GitLab MR/Commit
     |
     v
[Diff Extractor Plugin] ---> StructuredDiff
     |
     v
[AI Detector Chain Plugin]
  - rule_based
  - heuristic
  - (future) llm_classifier
     |
     v
[LOC Analyzer Plugin] ---> file/pr LOC and AI-attributed LOC
     |
     v
[Metrics Aggregator Plugin]
  batch mode / streaming mode
     |
     +--------------------+
     |                    |
     v                    v
[Storage Plugin]     [Output Plugin]
postgres/clickhouse  json/prometheus/webhook
     |
     v
Grafana / Metabase / Alerting
```

## Clean Architecture Highlights

- Core interfaces in `core/interfaces.py`
- Plugin registry + DI in `core/registry.py`
- YAML-driven composition in `core/config.py`
- Engine orchestration in `pipeline/engine.py`
- Backends are hot-swappable by type

## Folder Structure

```text
src/ai_git_analytics/
  core/
    config.py
    interfaces.py
    models.py
    registry.py
  pipeline/
    engine.py
  plugins/
    diff_extractors/
    detectors/
    analyzers/
    aggregators/
    storage/
    exporters/
  app.py
configs/
  default.yaml
examples/
  sample_diff.json
  sample_output.json
.gitlab-ci.yml
```

## Run Example

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e .
python -m ai_git_analytics.app \
  --config configs/default.yaml \
  --input examples/sample_diff.json \
  --output examples/sample_output.json
```

## Run Against A Real GitLab MR URL

```bash
export GITLAB_TOKEN="<your-private-token>"
PYTHONPATH=src python3 -m ai_git_analytics.app \
  --config configs/default.yaml \
  --mr-url "http://192.168.18.12/amit.agarwal/axis-gold-loan/-/merge_requests/155/diffs" \
  --author "amit.agarwal" \
  --output artifacts/mr_155_ai_report.json
```

`gitlab_api` extractor parses the MR URL, calls:
- `GET /api/v4/projects/:project_path/merge_requests/:iid/changes`
- normalizes file diffs into `StructuredDiff`
- runs detector/analyzer/aggregator chain unchanged

## Example `.gitlab-ci.yml` Flow

1. Fetch MR/commit diff via plugin/API
2. Run AI detection pipeline
3. Save JSON artifact
4. Push metrics to DB + exporters

```yaml
stages:
  - analyze

ai_usage_analytics:
  stage: analyze
  image: python:3.11-slim
  variables:
    PIP_DISABLE_PIP_VERSION_CHECK: "1"
  script:
    - pip install -e .
    - python -m ai_git_analytics.app --config configs/default.yaml --mr-url "$CI_MERGE_REQUEST_PROJECT_URL/-/merge_requests/$CI_MERGE_REQUEST_IID/diffs" --author "$GITLAB_USER_LOGIN" --output artifacts/ai_report.json
  artifacts:
    when: always
    paths:
      - artifacts/ai_report.json
```

## Dashboard Integration

### Grafana
- Connect directly to PostgreSQL/ClickHouse data source
- Build time-series panel on `ai_loc_pct`
- Build table panel for top developers by AI LOC

### Metabase
- Connect to same DB
- Create questions for trend, contributor ranking, and repo-level summaries

### Example Queries

**AI LOC % over time**
```sql
SELECT date_trunc('day', observed_at) AS day,
       AVG(ai_loc_pct) AS ai_loc_pct
FROM pr_metrics
GROUP BY 1
ORDER BY 1;
```

**Top developers using AI**
```sql
SELECT author,
       SUM(ai_loc) AS ai_loc_total,
       SUM(total_loc) AS total_loc_total,
       ROUND(100.0 * SUM(ai_loc) / NULLIF(SUM(total_loc), 0), 2) AS ai_pct
FROM file_metrics
GROUP BY author
ORDER BY ai_loc_total DESC
LIMIT 10;
```

**AI vs non-AI defect trend** (with SonarQube import)
```sql
SELECT date_trunc('week', observed_at) AS week,
       SUM(CASE WHEN is_ai_likely THEN sonar_defects ELSE 0 END) AS ai_defects,
       SUM(CASE WHEN NOT is_ai_likely THEN sonar_defects ELSE 0 END) AS non_ai_defects
FROM pr_metrics
GROUP BY 1
ORDER BY 1;
```
