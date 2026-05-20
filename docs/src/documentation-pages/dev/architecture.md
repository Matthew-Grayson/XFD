---
title: Overall System Architecture
sidenav: dev
---

### AWS architecture diagram (high-level)

```text
┌───────────────────────────────────────────────────────────────────────────────────────────────┐
│                                              AWS                                              │
│                                                                                               │
│  Users                                                                                        │
│    │                                                                                          │
│    ▼                                                                                          │
│  Frontend (React/Vite app)                                                                    │
│    │                                                                                          │
│    ├── Auth: Amazon Cognito                                                                    │
│    │                                                                                          │
│    └── API calls                                                                               │
│           ▼                                                                                   │
│      Amazon API Gateway                                                                        │
│           ▼                                                                                   │
│      AWS Lambda (FastAPI ASGI backend)                                                         │
│           │                                                                                   │
│           ├── Amazon RDS (PostgreSQL)                                                          │
│           ├── Amazon OpenSearch Service                                                        │
│           ├── Amazon ElastiCache                                                               │
│           ├── Amazon S3                                                                        │
│           ├── Amazon SES                                                                        │
│           ├── AWS Systems Manager Parameter Store + AWS KMS                                    │
│           └── AWS Lambda invoke (scheduler + task Lambdas)                                     │
│                                                                                               │
│  EventBridge schedule (every 5 min)                                                            │
│    ▼                                                                                          │
│  Scheduler Lambda                                                                              │
│    ├── writes org work items to per-scan Amazon SQS queues                                     │
│    └── calls scanExecution Lambda                                                              │
│                 ▼                                                                             │
│            Amazon ECS/Fargate worker tasks                                                     │
│                 │                                                                             │
│                 ├── consume from SQS                                                           │
│                 ├── execute scan modules                                                       │
│                 └── write scan results/status to RDS/OpenSearch                                │
│                                                                                               │
│  ECS task state changes ──► Amazon EventBridge ──► updateScanTaskStatus Lambda ──► RDS update │
│                                                                                               │
│  Observability/Security: CloudWatch, CloudTrail, SNS alarms, AWS X-Ray, ADOT layers           │
└───────────────────────────────────────────────────────────────────────────────────────────────┘
```

### AWS architecture diagram (scan queue and execution workflow)

```text
UI "Run Scan" or timed schedule
        │
        ├─ Manual run endpoint: POST /scans/{scan_id}/run  -> sets manual_run_pending=true
        └─ Scheduler trigger: POST /scheduler/invoke OR EventBridge cron
                                      │
                                      ▼
                              Scheduler Lambda
                                      │
                     determines eligible organizations
                                      │
                creates/uses queue: {stage}-{scan_name}-queue
                                      │
                   send_message_batch org payloads to SQS
                                      │
                      invoke scanExecution Lambda
                                      │
                                      ▼
                             scanExecution Lambda
                     checks concurrency slots per scan type
                                      │
         run ECS/Fargate tasks + create ScanTask records (status=created)
                                      │
                                      ▼
                             Worker container(s)
                     poll SQS -> process org -> log result
                                      │
       ECS RUNNING/STOPPED events -> EventBridge -> updateScanTaskStatus Lambda
                                      │
                   ScanTask status transitions:
                 created -> requested/queued -> started -> finished/failed
```

### Architecture overview

XFD is a cloud-deployed web application for attack surface management and vulnerability intelligence. It is split into a frontend application, a Python backend API, a scheduled scanning pipeline, queue-driven worker execution, and supporting data stores and observability services.

Core architectural layers:

- Presentation: React + TypeScript frontend UI for operators and administrators.
- API layer: FastAPI endpoints running in AWS Lambda through ASGI.
- Orchestration layer: Scheduler and execution Lambdas that decide what to run and when.
- Worker layer: ECS/Fargate containers that execute scan logic.
- Data layer: PostgreSQL (system of record), OpenSearch (search), and Redis-style cache services.
- Platform layer: VPC networking, IAM/KMS/SSM for secure runtime configuration, and CloudWatch/SNS/CloudTrail/X-Ray for visibility and governance.

### Application components and responsibilities

- Frontend (`frontend/`)
  - Presents scan management, scan history, organization management, and analytics interfaces.
  - Calls backend endpoints for scan actions (`/scans/{scan_id}/run`, `/scheduler/invoke`, `/scan-tasks/search`).
  - Uses Cognito-based flows when configured.
- Backend API (`backend/src/xfd_django/xfd_api/`)
  - Implements authorization, scan CRUD, organization APIs, metrics APIs, and scan task APIs.
  - Provides manual trigger endpoints and administrative workflows.
  - Persists scan definitions and task metadata in PostgreSQL.
- Scheduler (`tasks/scheduler.py`)
  - Runs on a fixed schedule and can be manually invoked.
  - Selects organizations per scan (including granular/tag-based filtering).
  - Applies run-eligibility logic (frequency window, passive/org compatibility, existing running tasks).
  - Queues organization work into SQS and triggers scan execution.
- Scan execution (`tasks/scanExecution.py`)
  - Enforces per-scan and per-scan-type concurrency.
  - Launches ECS/Fargate tasks.
  - Creates `ScanTask` records and links launched task ARNs.
- Worker (`backend/worker/worker.py`)
  - Loads scan handler module dynamically by scan name.
  - For non-global scans, drains scan-specific SQS queue and processes organization jobs.
  - For global scans, executes once without queue polling.
  - Writes status/result artifacts to the data layer.
- Scan task status updater (`tasks/updateScanTaskStatus.py`)
  - Handles ECS state-change events.
  - Updates task lifecycle timestamps and final state (`started`, `finished`, `failed`).

### End-to-end workflow: scheduled organization scan runs

1. EventBridge triggers `scheduler` Lambda on a recurring schedule.
2. Scheduler loads scans and organizations, then evaluates run eligibility:
   - honors `manual_run_pending`,
   - enforces frequency timing,
   - avoids duplicate/racing tasks,
   - respects passive-scan constraints and single-scan behavior.
3. For each eligible scan:
   - Scheduler computes target orgs (all orgs or granular org/tag selection).
   - Scheduler creates/uses queue `${STAGE}-${scan_name}-queue`.
   - Scheduler sends organization messages in SQS batches.
4. Scheduler invokes `scanExecution` with `desiredCount` and scan metadata.
5. `scanExecution` checks available concurrency slots and starts ECS/Fargate worker tasks.
6. A `ScanTask` row is created per launched worker task with lifecycle metadata.
7. Worker task reads queue messages and executes scan handler for each org.
8. Worker logs scan result and deletes message after successful handling.
9. ECS emits state changes; `updateScanTaskStatus` updates `ScanTask` status and timestamps.
10. Operators can view results and logs via Scan History APIs/UI.

### End-to-end workflow: manual run and manual scheduler invocation

Manual single-scan run from the UI:

1. User clicks run icon on Scans page.
2. Frontend calls `POST /scans/{scan_id}/run`.
3. Backend sets `manual_run_pending = true` on that scan.
4. Frontend then calls `POST /scheduler/invoke`.
5. Scheduler run picks up the flagged scan immediately and continues through the same queue + worker pipeline as scheduled runs.
6. After launch, scheduler sets `manual_run_pending = false` and updates `last_run`.

Manual scheduler execution without selecting a scan:

1. User clicks **Manually run scheduler** on Scans page.
2. Frontend calls `POST /scheduler/invoke`.
3. Backend asynchronously invokes scheduler Lambda.
4. Scheduler evaluates all scans and executes any eligible workload.

### Organization queuing model and task lifecycle

- Queue model
  - One SQS queue per scan type and stage.
  - Queue messages include organization name and organization ID payload.
  - Scheduler writes messages in batches to improve throughput.
- Worker consumption
  - Workers poll until queue is empty.
  - Standard scans process one organization per message.
  - Some scans use custom batching behavior (for example large vulnerability-sync workloads).
- Concurrency and slot management
  - Concurrency indexes prevent over-allocation for a scan type.
  - Active statuses considered “in flight”: `created`, `queued`, `requested`, `started`.
- Task statuses
  - `created`: task record created.
  - `queued`: waiting for capacity.
  - `requested`: launch request submitted.
  - `started`: ECS task running.
  - `finished`: successful completion.
  - `failed`: unsuccessful completion or forced termination.

### Technology stack used by this web app

- Languages
  - Python (backend APIs, scheduler, worker logic)
  - TypeScript/JavaScript (frontend, tooling, parts of backend support scripts)
- Frontend
  - React
  - Vite
  - Material UI (MUI)
  - USWDS React components
  - AWS Amplify libraries (auth integration)
  - Vitest + Testing Library
- Backend and workers
  - FastAPI (HTTP API layer)
  - Django ORM models
  - Pydantic schemas
  - Boto3 AWS SDK
  - Pytest (Python tests), Jest (JS tests in backend package scripts)
- Documentation
  - Gatsby
  - Markdown + remark pipeline
- Infrastructure and deployment
  - Terraform
  - Serverless Framework
  - Docker / Docker Compose
  - GitHub Actions workflows

### AWS services used by this web app

- Compute and API
  - AWS Lambda
  - Amazon API Gateway
  - Amazon ECS (Fargate launch type)
  - Amazon ECR
- Queueing and orchestration
  - Amazon SQS
  - Amazon EventBridge (schedules + ECS state events)
- Data and search
  - Amazon RDS (PostgreSQL)
  - Amazon OpenSearch Service / Elasticsearch domain resources
  - Amazon ElastiCache
- Storage
  - Amazon S3
  - Amazon EFS
- Identity and access
  - Amazon Cognito
  - AWS IAM
  - AWS KMS
  - AWS Systems Manager Parameter Store (SSM parameters)
  - AWS STS (assume role usage)
- Networking
  - Amazon VPC
  - Subnets, route tables, internet and NAT gateways
  - Security groups
  - Service discovery (AWS Cloud Map resources)
- Monitoring, alerting, and audit
  - Amazon CloudWatch (logs, dashboards, alarms, metric filters)
  - Amazon SNS (alarm topics/subscriptions)
  - AWS CloudTrail
  - AWS X-Ray
  - AWS Distro for OpenTelemetry (ADOT Lambda layer integration)
- Messaging/email
  - Amazon SES

### Source references for this page

- Architecture page/template:
  - `docs/src/templates/documentation-page.js`
  - `docs/src/documentation-pages/dev/architecture.md`
- Scan run/scheduler APIs:
  - `backend/src/xfd_django/xfd_api/api_methods/scan.py`
  - `backend/src/xfd_django/xfd_api/views.py`
  - `frontend/src/pages/Scans/ScansView.tsx`
- Queue and worker execution:
  - `backend/src/xfd_django/xfd_api/tasks/scheduler.py`
  - `backend/src/xfd_django/xfd_api/tasks/scanExecution.py`
  - `backend/worker/worker.py`
  - `backend/src/xfd_django/xfd_api/tasks/updateScanTaskStatus.py`
- Infrastructure and AWS footprint:
  - `backend/serverless.yml`
  - `backend/src/tasks/functions.yml`
  - `backend/src/api/functions.yml`
  - `infrastructure/*.tf`
