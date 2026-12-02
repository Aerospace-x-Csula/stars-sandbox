# Preliminary Software Design Document (SDD)

**STARS AI-Powered Observability Platform — Architecture and Component Design as Built in Fall 2026, with Spring 2027 Design Intent**

- **Project:** STARS (CSULA Senior Design x The Aerospace Corporation)
- **Version:** 0.1 Preliminary Draft — For 4 December 2026 submission
- **Date:** 30 November 2026
- **Companion document:** Software Requirements Document (SRD) v1.0
- **Faculty advisor:** Prof. Zilong Ye, California State University, Los Angeles
- **Sponsor contacts:** Catherine Gronkiewicz, Lillian Shido, Denny Ly, Dearo Yam
- **Repository:** `Aerospace-x-Csula/stars-sandbox`, `dev` branch (default), `main` = production

> This is a preliminary draft, as briefed for 4 December: the SDD needs only a simple draft while the SRD needs full detail. It describes the system as actually built in Fall 2026 wherever code exists, and marks Spring designs (RCA engine, medium/high-risk remediation, AI-to-Automation hand-off) as **design intent, not built**. Nothing in this draft should be read as claiming a Spring component already works.

> This is the Markdown source for `docs/project/software-design-document.md`. The PDF submitted on 4 December 2026 is the submission copy of this document; this file is the version-controlled source of truth in the repository.

## Contents

1. Introduction and system overview
2. Design considerations
3. Architectural strategies
4. System architecture
5. Policies and tactics
6. Detailed system design (modules)
7. Lower-level component design
8. User interface design
9. Database / data design
10. Requirements validation and verification
11. Glossary and references

## Revision history

| Version | Date | Description |
|---|---|---|
| 0.1 | 30 Nov 2026 | Preliminary draft from the Drive SDD template, the repository on `dev`, and the Fall presentation diagrams (slides 19 and 25). |

## Document conventions

- **As built** = code and guides exist on `dev` and were exercised in Fall 2026.
- **Design intent** = agreed direction for Spring, with no working code yet.
- File and folder names are copied exactly from the repository. Where the repo itself is inconsistent, Section 2.4 names it instead of smoothing it over.

## Intended audience

Sub-leads implementing Spring phases; new students joining the sandbox; Aerospace liaisons reviewing architecture (a review of the diagrams by Joshua Hanscom was requested in October); the faculty advisor. Readers should read the SRD first for what the system must do.

## System overview (one paragraph)

Sample applications in a Kubernetes sandbox generate logs, metrics, traces and load. An OpenTelemetry Collector ships that telemetry to OpenObserve, where it is stored in streams, searched, and shown on dashboards. OpenObserve Enterprise anomaly detection, a Python forecasting prototype and log-pattern rules detect problems. A Python local healer restarts one narrow class of failed pods under a circuit breaker. Everything is released through team branches, `dev`, wargames and release requests.

## 1. Introduction

### 1.1 Purpose

To record the design decisions already made, make the current system understandable without reading every file, and give Spring work a starting structure that can be revised — not to freeze the design.

## 2. Design considerations

### 2.1 Assumptions and dependencies

- Minikube locally and K3s on school VMs behave the same for the manifests in this repo (same namespaces, Helm releases and port-forwards).
- OpenObserve Standalone is the baseline; Enterprise v1.1.2 is used only where a feature needs it (anomaly detection, log patterns, incidents).
- Generators are the source of truth for test telemetry in Fall; Aerospace mock CSVs are a separate dataset for ingest/data-quality design (SRD Section 5).
- Python 3.10+ for tests and forecasting; the synthetic-metrics image uses Python 3.12-slim.

### 2.2 General constraints

- No secrets in Git; real values in gitignored `*.local.yaml` or Kubernetes Secrets.
- Namespace is always `stars` for apps and OpenObserve; `openobserve-collector` for collectors.
- Every component has a README with install / check / remove steps; commands run from the repo root.
- File names are lowercase-dash; YAML files use `.yaml`, not `.yml`.

### 2.3 Goals and guidelines

Rebuildable from code, not manual steps. Smallest usable environment first. Integrate continuously across workstreams instead of building isolated components. Prefer boring, documented tools the whole team can run on three operating systems.

### 2.4 Known inconsistencies the design must live with (Fall 2026)

- `error-generator` is the old name for what is now `log-generator` (merged 27 Oct); the dashboard file `error-generator-dashboard.json` and the alert-grouping guide still use the old name.
- `docs/architecture/system-overview.md` was still a draft outline when reviewed; issue #52 to update it was closed 30 Nov.
- `infrastructure/README.md` still claims the folder contains only a README — stale; `SETUP.md` and three setup scripts exist.
- Locust documentation points to queries in two different paths; PowerShell steps are untested.
- `docs/project/requirements-inventory.md` and `component-inventory.md` did not yet exist on `dev` when reviewed — they are the pending inputs behind the SRD/SDD.

## 3. Architectural strategies

### 3.1 Observe — detect — heal pipeline

The architecture is a pipeline, presented on slide 10 of the Fall deck as four numbered stages on one infrastructure base, with Documentation & Release across all of it:

1. **Sample apps (Data/Test)** — log, trace and metric generators, Locust traffic, failure scenarios, telemetry tests.
2. **Observe (Observability)** — collector, OpenObserve for logs/metrics/traces, dashboards.
3. **Detect and explain (AI/ML)** — anomaly detection, forecasting, alert grouping, RCA (Spring).
4. **Heal (Automation)** — local healer for low risk, guardrails and approvals, audit log.

### 3.2 Strategies

| Decision | Rationale |
|---|---|
| One Kubernetes sandbox, first on Minikube | Representative layers without waiting for servers; same manifests move to K3s. |
| OpenObserve as the single telemetry store | One search/dashboard surface for logs, metrics and traces; built-in Enterprise AI features avoid a separate ML platform in Fall. |
| OpenTelemetry Collector with Agent + Gateway | Standard OTLP ingest for traces; stdout log collection needs no app changes. |
| Synthetic, scheduled anomalies | Ground truth is known by construction, so detection can be scored honestly. |
| Remediation as a bounded action, not an agent with cluster rights | Safety: opt-in label, controller-owned pods only, circuit breaker, audit. |
| Git flow as architecture | Team branches, `dev` integration, wargame gate and tagged releases make the system reproducible and reversible. |

### 3.3 Development method

Iterative, phase-gated (Outline Sections 7–8): build the foundation, pass the Readiness Gate, add observability, then AI, then RCA/remediation, with a demo and exit review per phase and biweekly wargame releases throughout.

> **Architecture diagram source:** Slide 19 (full system diagram) and slide 25 (observability pipeline) are the fullest Fall diagrams. Section 4 below redraws their content in text form for this draft; the originals remain in the deck and in repo PNGs (`ai-diagram.png`, `data-test-architecture-diagram.png`, `observability_diagram.png`).

## 4. System architecture — as built, Fall 2026

```text
Developer laptop — Docker + Minikube

  Namespace: stars — sample apps              Namespace: openobserve-collector
  log-generator (Deployment)                  OTel Collector Gateway — OTLP/HTTP :4318
  synthetic-metrics (Deployment)
                                              OTel Collector Agent — reads container stdout
  trace-generator (Job)
  Locust (Deployment :8089 + Jobs)            Flows: traces by OTLP to Gateway;
  stars-app / httpbin (:80)                   logs via Agent to Gateway to OpenObserve;

  OpenObserve (:5080) + dashboards            Locust results via OpenObserve API (if Secret set)

  On the laptop, outside the cluster
  Local healer (Python, every 10 s, operator kubeconfig) • pytest telemetry tests via port-forward :5080
  Browser: localhost:5080 OpenObserve UI • localhost:8089 Locust UI
```

### 4.1 Runtime flows

- **Logs:** app stdout, Agent, Gateway, OpenObserve default stream. Filter example: `k8s_container_name = log-generator`.
- **Traces:** trace-generator by OTLP to Gateway on 4318, OpenObserve default traces stream, filtered by `run_id`.
- **Metrics as logs (Fall design):** synthetic-metrics emits CPU/memory as log lines on the log path — there is no separate metrics pipeline yet.
- **Locust:** web traffic to httpbin inside the cluster (cluster DNS, no ingress); request rows to the `locust` stream and start/stop rows to `locust_runs` when the credentials Secret exists.
- **Events:** Kubernetes events, including failed probes, in the `k8s_events` stream.

### 4.2 Next environment (design intent)

Four school VMs, Ubuntu + K3s, one control node (stars 1) plus worker nodes, isolated local network, access by campus ID plus VPN, advisor-held admin access. Ports requested: 5080 and 5081 TCP plus a backup range of 10. The laptop design must lift to this cluster without changing namespaces or stream names.

## 5. Policies and tactics

### 5.1 Specific products used (as built)

| Area | Product / version where known |
|---|---|
| Containers / local K8s | Docker, Minikube, kubectl, Helm; K3s planned for VMs |
| Observability | OpenObserve Standalone (Helm chart `openobserve-standalone`, release `openobserve`); Enterprise v1.1.2, `enterprise.enabled=true`, image `o2cr.ai/openobserve/openobserve-enterprise:v1.1.2` |
| Collection | OpenTelemetry Collector via the `o2c` Helm release (Agent + Gateway) |
| Test target app | httpbin as stars-app |
| Load | Locust (Python) |
| Tests | pytest (Python 3.10+) |
| Source control | Git + GitHub; no GitHub Actions workflows exist yet |

### 5.2 Requirements traceability

Each SDD module in Section 6 maps to an SRD group: Infrastructure to FR-INF, generators to FR-GEN, observability to FR-OBS, tests to FR-TST, AI to FR-AI/FR-RCA, healer to FR-HEAL, release tooling to FR-REL/FR-DOC.

### 5.3 Testing the software

Three levels: guide testing (a non-author follows the guide end to end), the pytest telemetry suite on a live sandbox, and the biweekly wargame on a fresh cluster. See Section 10.

### 5.4 Engineering trade-offs

- Metrics-as-logs is simple and searchable today, at the cost of a real metrics model later.
- OpenObserve built-in anomaly detection gave a scored result quickly, at the cost of dependence on Enterprise behaviour (alert-grouping toggle missing in v1.1.2).
- A laptop healer is easy to demo, at the cost of operator kubeconfig privileges and no in-cluster audit sink.

### 5.5–5.10 Conventions, protocols, maintenance, interfaces, deliverables, abstraction

Conventions are in `CONTRIBUTING.md` (Section 2.2). Protocols: OTLP/HTTP for traces, HTTP for OpenObserve and Locust UIs/APIs, cluster DNS inside Minikube. Maintenance is by workstream ownership (CODEOWNERS) with sub-lead approval. Deliverables are the repo folders themselves plus tagged releases. Abstraction is deliberately shallow in Fall: generators, collector, store, detectors and healer are separate processes with stream and label contracts between them — those contracts, not internal code, are the stable design surface.

## 6. Detailed system design — Modules

### 6.1 Infrastructure (`infrastructure/`)

**Responsibilities:** Install the prerequisites and create the local cluster on three operating systems and on Ubuntu VMs. **Composition:** `README.md`, `SETUP.md`, `macsetup.sh`, `setup-windows.ps1`, `setup-ubuntu.sh`. The Ubuntu script also sets up user credentials for Git and OpenObserve. **Interactions:** Everything else assumes this module has produced a working Minikube/K3s cluster with Docker and Helm. **Constraints:** Scripts must be idempotent enough for a student to re-run after a failure, and must never embed real credentials. **Status:** As built; VM install was being applied by the advisor at the end of Fall.

### 6.2 Log generator (`apps/log-generator/`)

**Responsibilities:** Produce believable application logs and five on-demand failures. **Composition:** `deployment.yaml` plus README; heartbeat every 5 s; trigger by exec into the pod (for example the warn trigger queues `scenario=warn` with a new `run_id`). **Outputs:** stdout log lines in the agreed format, including `event=startup` and `event=ready`, gated by `/tmp/stars-started` and `/tmp/stars-ready` probe files. Exit codes carry meaning: connectivity failure uses a failing wget (exit 1); crash exits 42. **Interactions:** Collector Agent to OpenObserve; failure catalog TC-01 to TC-05 and TC-11; STARS Error Monitoring dashboard (7 SQL queries).

### 6.3 Synthetic metrics (`apps/synthetic-metrics/`)

**Responsibilities:** Produce a predictable CPU/memory signal with known anomalies as AI ground truth. **Composition:** `synthetic_metrics.py` (Python 3.12-slim), `deployment.yaml`, README. **Behaviour:** Sample every 5 s; CPU spike in the last minute of each 5-minute block; memory leak in minutes 35–50 of each hour; `ANOMALIES` switch for a clean baseline; readiness via a `/tmp/ready` file refreshed within 30 s. Restarting the app resets its schedule — tests must account for that. **Interactions:** Primary data source for anomaly detection and forecasting.

### 6.4 Trace generator (`apps/trace-generator/`)

**Responsibilities:** Produce distributed traces a real microservice call would make. **Composition:** `generator.py`, `job.yaml`, `requirements.txt`, `run.sh`; runs as a Kubernetes Job that self-deletes after 1 hour. **Behaviour:** 7 spans per trace across frontend, api, db and payment; about 2 traces/s (`RATE`, with `ERROR_RATE` and `EXTRA_DB_MS` overrides); scenarios normal (about 1% random failures), slow-db (about +800 ms on db spans) and payment-errors (about 70% failures, with the 503/502 span pattern recorded in TC-08). **Exports:** OTLP to the collector Gateway endpoint on 4318.

### 6.5 Locust traffic generator and stars-app (`apps/locust/`)

**Responsibilities:** Generate scalable user traffic and record it as telemetry. **Composition:** `locustfile.py`, `locust-deployment.yaml`, `queries.md`, `jobs/` (5-minute headless Jobs). **User classes:** NormalUser (1–3 s waits), HighTrafficUser (0.05–0.3 s), FailingUser (500, 404 and a 5 s delay against a 1 s client timeout). **Reference loads from the catalog:** normal 20 users at 2/s; high-traffic 200 at 20/s; failing 20 at 5/s; mixed 50 at 5/s. **Target:** stars-app (httpbin, port 80, readiness on `/get`). Infra failures can be injected mid-test by scaling stars-app to 0 and recovering it. **Limits:** One Locust process handles a few thousand req/s; larger loads need more Minikube CPU/memory or master/worker pods.

### 6.6 OpenObserve and Collector (`observability/`)

**Responsibilities:** Receive, store, search and present all telemetry. **Composition:** `install.md` (Standalone), `openobserve-enterprise-guide.md` (fresh Enterprise), `openobserve-in-place-enterprise-upgrade.md`, `collector.md`, `enterprise-values.yaml`, `o2c-values.yaml`, `values.example.yaml` (placeholders only; real values in `values.local.yaml`), `dashboards/error-generator-dashboard.json` and `log-generator-dashboard.json`. **Interfaces:** UI/API on 5080 by port-forward (`svc/openobserve-openobserve-standalone`); collector Gateway on 4318. **Status:** As built and end-to-end validated; a STARS Demo Dashboard export/import test and baseline visualisations remain planned work in the team's own README.

### 6.7 AI/ML (`ai/`)

**Composition:** `anomaly-detection/` (README, `REPORT.md`, `evaluate_anomalies.py`, `results/`), `forecasting/` (README, `forecast_v1.py`), `alert-grouping/` (`alert-grouping-guide.md`), plus `README.md` and `ai-diagram.png`.

- **Anomaly detection:** No custom model code — configuration of OpenObserve Enterprise Random Cut Forest. Rule `cpu-spike`: Logs/default stream, SQL averaging `cpu_percent` per 1-minute bucket, resolution 1 min, check every 1 min, look back 2 min, training window 1 day, retrain Never, sensitivity Auto (k = 6 sigma). Evaluation is custom code: `evaluate_anomalies.py` rescans thresholds 2–25 sigma and reports precision, recall, F1, false alarms/hr and delay against generator ground-truth markers.
- **Forecasting:** `forecast_v1.py`, stdlib-only Python. See Section 7 for its processing detail.
- **Alert grouping:** Guide and alert definitions only; grouping by shared dimensions (namespace/service) within 5 minutes. Automatic incident creation is not verified in Enterprise v1.1.2 — no Creates Incident toggle was present and the Incidents page was empty in testing.
- **Log patterns:** A method, not a module: compare the Patterns view with a SQL rule over the same window. Fall result — Patterns missed the new warn template, SQL flagged it — so the design pairs both.

### 6.8 Local healer (`automation/local-healer/`)

**Composition:** `local_healer.py`, `requirements.txt`, README; test target in `automation/crash-deployment.yaml` (BusyBox exiting with code 1, labelled `auto-heal=true`) with `crash-deployment.md`. **Behaviour:** Poll every 10 s; select pods that are controller-owned, labelled `auto-heal=true` with an `app` (or `app.kubernetes.io/name`) label, and in a failed state; delete the pod so the controller recreates it; count heals per app+namespace; block after 3 heals in 30 minutes; clear the block after 10 healthy minutes; emit a structured audit entry per heal or block. **Known limits (from the repo, kept deliberately):** no post-recovery check, no rollback, audit to terminal only, operator kubeconfig instead of a service account. **Spring design intent:** failure classification, pre-check, human gate, in-cluster running, audit to OpenObserve, and medium-risk actions behind approval.

### 6.9 Telemetry tests (`apps/tests/telemetry-validation/`)

**Composition:** `conftest.py`, `helpers.py`, `pytest.ini` (slow / very_slow markers), `requirements.txt`, `test_logs.py`, `test_metrics.py`, `test_openobserve.py`, `test_traces.py`, `test_locust.py`, `test_errors.py`, `test_readiness.py`, `test_load.py`, `test-results.xml`. **Design:** Tests talk to a live sandbox through kubectl and the OpenObserve search API via port-forward; they start the trace Job themselves. Suites are tiered (everyday / before-PR / full) so a PR check stays fast.

## 7. Lower-level component design (selected)

### 7.1 `forecast_v1.py` — `forecast_capacity`

**Classification:** Pure function / prototype script, Python 3.10+, standard library only. **Interface:** `forecast_capacity(samples, capacity, horizon_minutes=15)`. Samples are one reading per minute, oldest first, finite and non-negative; at least 10 readings are required. **Processing:** Fit a linear growth rate to the samples, project the value at the horizon, and compute minutes until 90% of capacity and until the limit. **Output:** JSON, for example `current_pct`, `forecast_pct`, `minutes_to_90_pct`, `minutes_to_limit` and `warning` (true when current or forecast reaches 90%). **Limitations:** Linear only — it will miss step changes and leaks that accelerate; built-in example data (500 to 680 MiB against a 1024 MiB limit) is illustrative, and wiring it to live OpenObserve data is Spring work.

### 7.2 `local_healer.py` — control loop

**Classification:** Polling controller script. **Constants as design parameters:** `CHECK_INTERVAL_SECONDS = 10`, `WINDOW_SECONDS = 30 min`, `MAX_HEALS_IN_WINDOW = 3`, `STABLE_RESET_SECONDS = 10 min`. **Processing detail per cycle:** list candidate pods, filter by label, ownership and state, look up the app's heal history in the window, then either delete the pod and record a heal, or record a block. **Restrictions:** Never act on a pod without `auto-heal=true`; never act on starting/terminating pods; never exceed the circuit breaker even if the pod is still failing.

### 7.3 `evaluate_anomalies.py`

**Classification:** Offline scoring script. **Inputs:** A time window (`--hours`) and the scored anomaly output for that window, plus generator ground truth (spike schedule and started/ended markers). **Processing:** Align flags to true spike minutes, count true/false positives and missed spikes, recompute precision/recall/F1 at thresholds from 2 to 25 sigma, and report the separation between the highest normal score (1.09 sigma in test01) and the lowest spike peak (14.45 sigma). **Performance note:** In test01 only 103 of about 119 minutes were scored (buckets skipped notice) — scoring coverage must be reported, not hidden.

### 7.4 Generator log format (contract)

Startup and readiness lines follow one format across apps: UTC time, `level=INFO`, `service` = app name, `event=startup` or `event=ready`, a message, and `run_id`. New generators must emit this format or the dashboards, tests and pattern rules that parse it will silently miss them.

## 8. User interface design

### 8.1 User interface overview

There is no custom UI in Fall 2026. The user interface is OpenObserve (search, dashboards, alerts, patterns, incidents), the Locust web UI, and the command line (kubectl triggers, port-forwards, pytest). This is a deliberate preliminary-design choice: build the telemetry and detection first, and only design a custom incident/RCA view (Outline dashboard 9) once RCA exists in Phase 4.

### 8.2 Screens that exist

- **STARS Error Monitoring dashboard:** total errors, warnings, connectivity failures, crashes and error categories over time (from the log-generator dashboard work).
- **Log Generator dashboard:** log volume and activity for the generator.
- **OpenObserve Logs / Traces search:** filtered by container, service and `run_id`.
- **Locust UI (:8089, class picker enabled):** choose a user class, start/stop a run, watch request and failure rates.

### 8.3 UI flow (operator investigating an error spike)

Error dashboard shows a spike, operator filters the default log stream by container and `run_id`, checks `k8s_events` for probe or scheduling causes, checks traces for the affected run, then follows the runbook. If the failing pod is labelled `auto-heal=true`, the healer's audit entries show whether it already acted or was blocked.

## 9. Database / data design

OpenObserve is the only data store; there is no application database to design in Fall. The design surface is therefore streams and fields:

| Stream | Contents | Key fields |
|---|---|---|
| Logs / default | All app logs, including synthetic-metrics CPU/memory lines | `_timestamp`, `k8s_container_name`, `body`, `run_id` in body |
| Traces / default | Trace-generator spans | `run_id`, service, span, duration |
| `k8s_events` | Kubernetes events (e.g. failed probes) | pod, namespace, reason |
| `locust` | One row per Locust request | `run_id`, scenario, status |
| `locust_runs` | Locust test start/stop rows | `run_id`, scenario |

**External dataset design (Aerospace mock data):** metadata and telemetry CSVs joined on `index`, as specified in SRD Section 5. An ingest design for those files must handle the R1–R3 and T1–T4 defects there; no such ingest pipeline is built yet. **Retention:** TBD per stream. Note from anomaly testing: training reads at least 21 days if the stream retains that much, so retention is a design decision with AI consequences, not just storage cost.

## 10. Requirements validation and verification

### 10.1 Design element — Fall evidence

| Design element | Fall evidence |
|---|---|
| Generators + collector + OpenObserve | Failure catalog TC-01 to TC-17 with observed results (28–29 Oct, Minikube) |
| Telemetry correctness | pytest: everyday 22/22 in the wargame dry run; Test 2 8/8 |
| Anomaly detection | test01: 23/23 spikes, 0 false alarms at 6 sigma, about 28 s delay (`REPORT.md`) |
| Local healer | Wargame dry run: 3 heals, then blocked; healthy pod untouched |
| Release design | Release requests #43–#47; PRs #41, #28, #44 merged to `dev`; #35 closed; v0.1.0 tag pending two fixes (see below) |

### 10.2 What blocks v0.1.0 (as of 30 Nov)

- **AI/ML release #47:** fix rollback to check out v0.0.0 for `ai/` and add deleting the cpu-spike rule.
- **Infrastructure release #45:** complete the worst-case rollback (full rollback with K3s uninstall), fill blank test descriptions, run on Ubuntu and post the result.

### 10.3 Design risks and Spring decisions needed

- **AI-to-Automation hand-off:** No contract exists yet for what AI sends Automation or how Automation acts on it. Jayden and Angel were tasked to agree it before winter break. Until then, RCA and medium-risk healing cannot be designed beyond intent.
- **Alert grouping:** Decide whether to change OpenObserve version/approach or implement grouping outside OpenObserve.
- **School VM sizing and install:** Confirm the 6 CPU / 8 GB request and complete the advisor-led install before designing for multi-node behaviour.
- **Healer hardening:** Service account, in-cluster deployment, audit sink in OpenObserve, and post-action validation are prerequisites for any risk tier above Low.
- **Documentation debt:** Update `system-overview.md` (issue #52, closed 30 Nov), fix the stale infrastructure README, resolve the error-generator naming, and finish the requirements/component inventories (#50, #51).

## 11. Glossary and references

Glossary as in the SRD, Appendix A. **References:** Drive SDD Template (19 pages) for structure; `stars-sandbox` on `dev` — `CONTRIBUTING.md`, `docs/architecture/system-overview.md`, `docs/release/release-checklist.md`, `docs/runbooks/` template, and every component README named in Section 6; Fall 2026 Presentation slides 19 and 25 for diagrams; anomaly-detection `REPORT.md` for Section 10 figures.

> **Preliminary status:** Sections describing RCA, medium/high/critical remediation, the AI-to-Automation hand-off, a custom incident UI, and mock-data ingest are design intent for Spring 2027. They must be revised after the Phase 3–4 designs are agreed, and this draft must not be cited as evidence that those components exist.
