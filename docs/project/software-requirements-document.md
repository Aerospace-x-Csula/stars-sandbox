# Software Requirements Document (SRD)

**STARS AI-Powered Observability Platform — Sandbox, OpenObserve, AI Detection and Controlled Self-Healing**

- **Project:** STARS (CSULA Senior Design x The Aerospace Corporation)
- **Version:** 1.0 — For 4 December 2026 submission
- **Date:** 30 November 2026
- **Status:** Fall 2026 — Phases 0–2 complete in substance; Spring 2027 Phases 3–6 planned
- **Faculty advisor:** Prof. Zilong Ye, California State University, Los Angeles
- **Sponsor contacts:** Catherine Gronkiewicz, Lillian Shido, Denny Ly, Dearo Yam (The Aerospace Corporation)
- **Team leads:** Jonas Mendoza, Moises De Arcos
- **Sub-leads:** Infrastructure — Saw Rustom Dee; Observability — Moises De Arcos; Data/Test Engineering — Eric Castellon; AI/ML — Jayden Darling; Automation & Self-Healing — Angel Hurtado; Documentation & Release — Liam Peak

> This document states what the system must do. How it is built is in the companion Preliminary Software Design Document (SDD). Requirements are grounded in the Project Outline and Proposal, the repository as built on the `dev` branch, Slack decisions to 30 November 2026, and the Fall 2026 presentation draft. Where a target was not agreed with the sponsor, it is marked **TBD** — it is not invented here.

> This is the Markdown source for `docs/project/software-requirements-document.md`. The PDF submitted on 4 December 2026 is the submission copy of this document; this file is the version-controlled source of truth in the repository.

## Contents

1. Introduction
2. Overall description
3. External interface requirements
4. Functional requirements
5. Data and mock-data requirements
6. Non-functional requirements
7. Safety, security and business rules
8. Legal and ethical considerations
9. Verification, traceability and TBD list
- Appendix A — Glossary
- Appendix B — References

## Revision history

| Version | Date | Description |
|---|---|---|
| 0.1 | Nov 2026 | Requirements and component inventories commissioned (GitHub issues #50 and #51, due 27 Nov). |
| 1.0 | 30 Nov 2026 | First complete SRD for the 4 Dec deadline, synthesised from all four project sources. |

## How to read this document

- **Sponsor and advisor** — read Sections 1, 2 and 7 for scope, boundaries and safety.
- **Sub-leads** — read Section 4 for your workstream requirements and Section 9 for how each will be verified.
- **New team members** — start with Sections 1–3, then the glossary in Appendix A.

## Sources used

- STARS Project Outline & Technical Work Plan (21 sections, 24 weeks) and Project Proposal (26 Aug 2026), Google Drive.
- Mock-data documentation, Error Datasets manifest (R1–R3, T1–T4) and `EXAMPLE_ERRORS.md` (19 failure classes), Google Drive.
- GitHub repository `Aerospace-x-Csula/stars-sandbox`, `dev` branch — README, CONTRIBUTING, component READMEs, failure catalog TC-01 to TC-17, telemetry tests, AI reports.
- Slack workspace Aerospace x CSULA — all 11 public channels to 30 Nov 2026, including liaison meeting recaps 18 Sep–6 Nov.
- STARS Fall 2026 Presentation (Draft) — 40 slides.

## 1. Introduction

### 1.1 Purpose

This SRD defines the requirements for an AI-powered observability platform built for STARS 2.0 in a sandbox that represents STARS infrastructure without touching production STARS. It is the agreement against which the Fall 2026 work is judged and the Spring 2027 work (Phases 3–6) is planned.

### 1.2 Product scope

STARS 2.0 is The Aerospace Corporation's data analytics platform — a web-based microservice suite providing independent mission assurance for launches. It runs on virtual machines and Kubernetes. Today, when infrastructure problems occur, operations teams investigate and remediate manually. That is reactive, slow, creates alert fatigue, and allows preventable disruptions.

The capstone must build, end to end: observe a representative environment, detect abnormal behaviour, correlate evidence and explain likely causes, and heal only the safe, approved cases — with human approval, audit and rollback for anything riskier — and document every important decision so STARS can evaluate the result for production.

### 1.3 Definitions

See Appendix A. Key terms on first use: **Telemetry** — logs, metrics and traces. **OpenObserve** — the open-source observability platform used as the central store, search and dashboard system. **RCA** — root-cause analysis. **Wargame** — the biweekly Monday leads meeting that deploys `dev` on a fresh cluster and runs acceptance tests before anything reaches `main`. **run_id** — a tag (letters, digits, underscore, hyphen; up to 64 characters) identifying one test or generator run.

**Team size note:** The Proposal and Outline plan for 10 students. The actual Fall 2026 roster is 12 students in six workstreams. Requirements in this SRD are written for the actual team structure.

## 2. Overall description

### 2.1 Product perspective

The system is a sandbox, not a replacement for existing STARS monitoring. It has five layers: (1) infrastructure — laptops with Minikube today, four school VMs with K3s next; (2) sample applications that generate realistic telemetry and failures; (3) telemetry collection into OpenObserve; (4) AI detection, forecasting, alert grouping and RCA; (5) controlled remediation. Documentation and the release process wrap all five.

### 2.2 Product functions (summary)

- Reproducible sandbox provisioning and rebuild from code.
- Log, metric, trace and traffic generation, with a failure catalog.
- Collection, storage, search and dashboards in OpenObserve.
- Anomaly detection, resource forecasting, log-pattern detection and alert grouping.
- Evidence-based RCA (Spring, Phase 4).
- Low-risk self-healing now; guarded medium/high-risk remediation later.
- Biweekly releases through `dev`, wargames, release requests and rollback.

### 2.3 User classes

| User | Needs |
|---|---|
| STARS operations team | Trustworthy health view, fewer noisy alerts, evidence for a cause, safe fixes. |
| Aerospace liaisons / sponsors | Progress, diagrams, demos, a production-evaluation package. |
| Student operators / component leads | Fresh-cluster setup that works, runbooks, acceptance tests, rollback commands. |
| New student (onboarding) | One prerequisites checklist, local-setup guide, common-errors guide. |
| Faculty advisor | Verifiable progress, test evidence, presentation and handoff material. |

### 2.4 Operating environment (as built)

Developer laptops (Windows, macOS, Linux) running Docker and Minikube; namespace `stars` for applications and OpenObserve, `openobserve-collector` for collectors; OpenObserve UI on port 5080 and Locust UI on port 8089 via port-forward. Next environment: four school VMs (Ubuntu, K3s, one control node plus workers, campus/VPN access, no student admin access). Cloud is not the current plan — see Section 2.6.

### 2.5 Phases and the Environment Readiness Gate

| Phase | Weeks | Exit in brief |
|---|---|---|
| 0 Kickoff & Design | 1 | Approved architecture and backlog; workflow operational. |
| 1 Sandbox Foundation | 2–5 | Readiness Gate below (the Outline's phase table leaves this cell blank). |
| 2 OpenObserve & Baseline Observability | 6–8 | Reliable platform, documented telemetry flows. |
| 3 AI Monitoring | 9–13 | AI features evaluated on defined datasets/scenarios. |
| 4 RCA & Agentic Automation | 14–18 | Controlled self-healing passes scenario tests. |
| 5 Advanced Features | 19–21 | 2–3 selected features with demos and docs. |
| 6 Hardening & Handoff | 22–24 | Production-evaluation package and handoff. |

**Readiness Gate** — all must be demonstrable before advanced AI work: a new member can clone the repo and follow onboarding; VMs/Kubernetes can be rebuilt from documented automation; sample apps deploy and are reachable; apps produce logs and metrics under normal load; telemetry reaches OpenObserve consistently and can be queried; at least one failure can be injected and observed; dashboards show trustworthy baseline data; secrets/permissions are documented with no credentials in Git; backup/recovery expectations are documented; limitations and open setup issues are tracked.

### 2.6 Assumptions, dependencies and a reversed decision

- Minikube (or K3s) is sufficient for Phases 0–1; multi-node behaviour is revisited with the VM cluster.
- School VMs are live but smaller than needed; a request for 6 CPUs and 8 GB RAM per VM was made by the advisor. Student admin access is not available — the advisor installs software from the team's install document.
- **Hosting decision changed:** 30 Oct guidance said AWS only (EKS). On 15 Nov the team recorded that Aerospace cannot pay for AWS, so the project uses school servers instead. Any AWS requirement in older documents is superseded.
- AI models: Claude / Anthropic / OpenAI are acceptable for now; models from China (e.g. DeepSeek) are not. The design must stay model-agnostic because the rules change.
- No production or sensitive data is used. Mock and synthetic data only, unless a data-handling process is approved.

## 3. External interface requirements

### 3.1 User interfaces

- OpenObserve UI (browser, `localhost:5080` via port-forward): search logs, metrics and traces; dashboards including STARS Error Monitoring; alerts and, in Enterprise, anomaly, log-pattern and incidents views.
- Locust UI (`localhost:8089`): select a traffic scenario/class and view live load results.
- Dashboards required (8–10+, value-driven, Outline Section 12): system health overview; VM health; Kubernetes cluster health; pod/container health and restarts; application health, errors and latency; logs and patterns; network/service health; capacity/forecasting; incident/RCA view; self-healing actions, approvals and audit history. Fall 2026 delivers the error-monitoring and log-generator dashboards; the rest are phased.
- Per-error-type and per-pod views: liaison feedback (16 Oct) requires panels per error type and a pod status view where pods signal warning/error and clicking a pod opens its logs. This is a requirement, not a nice-to-have.

### 3.2 Hardware interfaces

No bespoke hardware. The system runs on laptops and on the four school VMs. Sizing assumptions must be documented for any new environment.

### 3.3 Software interfaces

| Interface | Requirement |
|---|---|
| Kubernetes API / kubectl | Deploy, inspect and (for the healer) delete controller-managed pods. |
| OpenTelemetry Collector | Gateway receives traces by OTLP/HTTP on 4318; Agent reads container stdout logs; both forward to OpenObserve. |
| OpenObserve API | Search/ingest used by tests; Locust results sent to the API when the credentials Secret is set. |
| GitHub | Issues, project board, PRs, CODEOWNERS, release-request issues. |
| Helm | OpenObserve standalone chart (release `openobserve`) and collector chart (release `o2c`). |

### 3.4 Communications interfaces

OpenObserve UI 5080/TCP and ingest 5081/TCP were requested for the school VMs, plus a backup range of 10 ports. Internal cluster DNS names follow the `*.stars.svc.cluster.local` pattern in examples. Firewall rules must never allow `0.0.0.0/0` — IP allowlists only (AWS guidance, retained as a general security rule).

## 4. Functional requirements — Sandbox and telemetry

Priority: **M** = must for the phase named, **S** = should, **C** = could. Status at 30 Nov 2026 is stated honestly.

### FR-INF — Infrastructure

- **FR-INF-01 (M, Phase 1, Done):** Provide setup for Windows, macOS and Linux laptops and for Ubuntu school VMs (scripts: `macsetup`, `setup-windows`, `setup-ubuntu`) installing Git, Docker, Minikube/K3s, kubectl, Helm and OpenObserve credentials handling.
- **FR-INF-02 (M, Phase 1, Done in Minikube; In progress on VMs):** The whole sandbox must be rebuildable from the repository on a fresh cluster by following the READMEs — verified at wargames, not assumed.
- **FR-INF-03 (M, Phase 6):** Provide a K3s cluster on the four school VMs (one control node, rest workers) — target release v0.2.0, 11 Dec liaison cycle.

### FR-GEN — Telemetry generators (Data/Test)

- **FR-GEN-01 Log generator:** Heartbeat every 5 s; on-demand scenarios warn, error, error-spike (20 errors), connectivity failure and crash (exit 42); `AUTO_SPIKE` bursts of 20 errors across five categories; every run tagged with `run_id`.
- **FR-GEN-02 Synthetic metrics:** CPU and memory readings every 5 s (normal about 25% CPU, 55% memory); CPU spike to about 80% in the last minute of every 5 minutes; memory leak climbing 55% to 85% during minutes 35–50 of each hour; `ANOMALIES=off` must produce purely normal data for baselines.
- **FR-GEN-03 Trace generator:** OpenTelemetry traces across four pretend services (frontend, api, db, payment), about 2 traces/s, 7 spans per trace; scenarios normal, slow-db (about +800 ms) and payment-errors; each run tagged with `run_id`.
- **FR-GEN-04 Traffic generator (Locust):** Scenarios normal, high-traffic, failing and mixed against stars-app (httpbin); results to OpenObserve `locust` and `locust_runs` streams when credentials are set.
- **FR-GEN-05 Probes and identity:** Every long-running app must have startup/readiness probes and emit `event=startup` / `event=ready` log lines in the agreed format with service name and `run_id`.

### FR-OBS — Observability

- **FR-OBS-01 (M, Phase 2, Done):** Deploy OpenObserve (Standalone; Enterprise v1.1.2 where Enterprise features are tested) via Helm in namespace `stars`, reachable at `localhost:5080`.
- **FR-OBS-02 (M, Phase 2, Done):** Collectors must ship container logs (Agent) and traces (Gateway, OTLP/HTTP 4318) into OpenObserve streams: `default` (logs and traces), `k8s_events`, `locust` and `locust_runs`.
- **FR-OBS-03 (M):** Telemetry must be searchable by service/container, by `run_id` and by time; timestamps, host/pod/service identity and correlation fields must be validated (Outline Work Package B).
- **FR-OBS-04 (S):** Maintain a telemetry inventory: source, signal, collection method, fields/tags, expected rate, retention and owner. Retention values are TBD per stream.
- **FR-OBS-05 (S):** Installation, Enterprise fresh-install, in-place Enterprise upgrade and collector guides must be tested by a team member who did not write them (end-to-end validation, as done in Fall).

### FR-TST — Failure catalog and automated tests

- **FR-TST-01 (M, Done):** Maintain a failure catalog with trigger, expected output and pass/fail rules. Fall catalog: 17 cases TC-01 to TC-17 covering log scenarios, traces, CPU spike, memory leak, automatic spikes, four Locust scenarios and probe behaviour.
- **FR-TST-02 (M, Done):** A pytest telemetry-validation suite must run the catalog against a live sandbox and save results (`test-results.xml`) as evidence. Expected counts in the repo: Everyday 22 passed / 6 deselected; Before PR 27 passed / 1 deselected; Full 28 passed. Without OpenObserve login, 8 tests skip.
- **FR-TST-03 (M):** The 12 Outline failure scenarios (crash-loop, unhealthy pod, CPU saturation, memory/OOM, disk threshold, network failure, error-rate spike, latency, bad deployment, cascading dependency failure, telemetry pipeline failure, traffic surge) must each have a catalog entry or an explicit deferral note. Fall covers most via TC-01 to TC-17; disk, latency-as-injected-fault and bad-deployment entries need confirming in Spring.
- **FR-TST-04 (S):** Windows/PowerShell equivalents for grep-based checks and Locust steps must be tested — recorded as untested in Fall.

### FR-AI — AI / ML

- **FR-AI-01 Anomaly detection (M, Phase 3, Evaluated in Fall):** Learn normal behaviour from a clean baseline, then flag anomalies. Fall evidence: OpenObserve Enterprise anomaly detection (Random Cut Forest), trained on 24 h of clean CPU data, caught 23 of 23 injected CPU spikes with 0 false alarms at the default 6-sigma sensitivity, average delay about 28 s. This is one easy, synthetic test — it must not be read as a general accuracy claim. Harder tests (10–15% CPU deviations, memory-leak rule) are required next.
- **FR-AI-02 Forecasting (M, Phase 3, Prototype done):** Forecast slow resource exhaustion (memory, disk) and warn before a limit. Prototype `forecast_v1.py`: linear projection, 15-minute horizon, warning at 90% of capacity, JSON output with minutes-to-90% and minutes-to-limit.
- **FR-AI-03 Alert grouping (M, Phase 3, Partial):** Group related alerts into one incident by shared dimensions (e.g. namespace, service) within a time window; unrelated alerts stay separate. Blocker: in OpenObserve Enterprise v1.1.2 the Creates Incident toggle was not present and automatic incident creation was not confirmed — this requirement is not yet verified.
- **FR-AI-04 Log patterns (S, Done as study):** Detect new log templates. Fall finding: the Patterns view missed a new warn template while a SQL rule flagged it (count 0 on baseline, 30 after the warn run). Requirements must therefore not rely on the Patterns view alone.
- **FR-AI-05 Evaluation (M):** Every AI feature must define, before tuning, its dataset, ground truth and metrics (precision, recall, F1, false alarms per hour, detection delay, forecast accuracy). Rule-based and AI detection must be separable so improvement can be measured.

### FR-RCA — Root-cause analysis (Phase 4, Not built)

- Return ranked hypotheses with supporting evidence, confidence, impact, timeline and a recommended action — never a single unexplained answer, and never treated as authoritative without validation.
- Correlate logs, metrics, traces and recent changes; link every claim back to evidence.
- Measure accuracy against known ground truth from injected incidents.

### FR-HEAL — Self-healing (Low risk done; higher tiers researched only)

- **FR-HEAL-01:** Restart a failed pod only when it is controller-managed, labelled `auto-heal=true`, and not starting/terminating. Fall healer checks every 10 s and deletes the pod so its controller recreates it.
- **FR-HEAL-02 Guardrails:** At most 3 heals per app+namespace in 30 minutes; the block clears after 10 healthy minutes. After the limit, stop and flag for a person.
- **FR-HEAL-03 Audit:** Every heal or block must produce a structured audit entry (trigger, evidence, decision, action, result). Fall limitation: entries print to terminal only — sending them to OpenObserve is required in Spring.
- **FR-HEAL-04 (Spring):** Add pre-checks, post-action validation, failure classification and a human-in-the-loop gate before any medium-risk action. At least two tested remediation actions are required by the Outline, and five or more tested actions for the Phase 4 exit / final success criteria.

### FR-ALERT — Alerting and correlation

- Severity is judged by share of the platform affected, not by one app alone; liaison guidance (16 Oct): about 25% of the platform affected is already high.
- Repeated symptoms from one cause must collapse into one incident where grouping works (see FR-AI-03 blocker); alert correlation must demonstrate a measurable reduction in duplicate/noisy alerts on a test dataset. No numeric reduction target has been agreed — TBD.
- Pod restarted and now fine = keep watching. Pod restarted and the same errors keep returning = a person must look. The system must distinguish these two states.
- The platform must recognise the 19 sanitised failure classes in `EXAMPLE_ERRORS.md` (scrape failure, FailedScheduling, HTTP 500/502, buffer overflow, CPU/memory/disk thresholds, slow database queries, InstanceDown, queue backlog, connection refused/timeout/reset, 401/403, CrashLoop/OOMKilled, DNS, TLS, malformed data, connection-pool exhaustion, replica failover, clock skew, retry exhaustion) as detectable or explicitly out of scope per class in Spring planning.

### FR-REL — Release and configuration

- Team branches per workstream; PRs go to `dev` (integration, default branch), never directly to `main`. `main` receives changes only after a wargame passes.
- One PR per team every two weeks; sub-lead approves as code owner, then a team lead (Jonas or Moises) gives final approval. `dev` needs two approvals including the code owner.
- One release request per team per wargame (POC, issue, PR link, risk Low/Medium/High with worst case, breaking changes, dependencies, acceptance tests run on a fresh cluster, copy-and-paste rollback).
- Versioning: MAJOR.MINOR.PATCH, staying at 0.x until handoff 1.0.0; platform tags on `main`, component tags as `folder/v-version`. (`CONTRIBUTING.md` is authoritative where older meeting notes differ.)
- Pre-PR checklist: naming rules followed, component README updated, diagram added/updated, works on a fresh cluster.

### FR-DOC — Documentation and handoff

- Maintain: system overview and architecture diagrams; onboarding (prerequisites, local setup, common setup errors, PR guide); component READMEs; runbooks using the 15-section template; release checklist (47 items); ADRs for significant decisions.
- Final handoff package (Outline Section 20): tagged repo, diagrams, Helm/manifests/scripts, generators, OpenObserve config and dashboards, AI config and evaluation notes, RCA/remediation code, test suite, security/RBAC and secrets docs, runbooks, onboarding and deployment guides, test report, known limitations and next steps.

## 5. Data and mock-data requirements

### 5.1 STARS mock data (Aerospace-provided)

Two linked files describe the same stream. **Metadata** — what is being measured: one row per channel with timestamp, type, group, index, name, description, unit of measure and rate (Hz). **Telemetry** — what was measured: timestamp, index, value and `bvalue` (status/quality flag). The join key is `index`. Dataset 1 telemetry is 13.63 GB and Dataset 2 (2 days) is 8.21 GB — the SRD does not require loading either file in full for Fall deliverables; schema and sampled rows are the basis here.

### 5.2 Error datasets — required detections

Baseline: 2,000,000 telemetry rows, 81,957 indices.

| ID | Defect | Required behaviour |
|---|---|---|
| R1 | 20 telemetry rows use orphan indices 99999001–99999020, absent from metadata | Flag or reject as unknown signals |
| R2 | 10 metadata rows (88888801–88888810) never sampled | Ignore or flag as defined but never sampled |
| R3 | Index 55367 defined twice with conflicting group/name/rate | Detect ambiguous/duplicate definition |
| T1 | Rows 1–175 timestamps reversed (non-monotonic) | Flag non-monotonic time |
| T2 | 15 rows duplicated verbatim from row 1,000,001 | Detect / deduplicate |
| T3 | 30 consecutive samples removed for the busiest index (107080) | Detect a gap larger than the declared sample interval |
| T4 | Index 6719 (declared 1.0 Hz) gains 20 extra samples 1 ms apart | Flag samples faster than the configured rate |

The combined pair contains all seven defects and serves as the general smoke test. Whether these Aerospace mock datasets, the team's synthetic generators, or both are the primary AI test data was left open on 16 Oct — TBD, to confirm with liaisons.

### 5.3 Logical data requirements

- Streams, `run_id` tagging and the startup/ready log format are the logical schema for sandbox telemetry (see SDD Section 9).
- No secrets in data or Git: real values live in gitignored `*.local.yaml` or the `openobserve-credentials` Secret; only placeholder example files are committed.
- Audit data for remediation must record trigger, evidence, decision, action, result and approval (retention TBD).

## 6. Non-functional requirements

| Attribute | Requirement (source-grounded) |
|---|---|
| Reproducibility | A student who did not build a component can rebuild it from the repo on a fresh cluster. No required configuration may exist only on one laptop. Setup must work across Windows, macOS and Linux. |
| Reliability | Telemetry reaches OpenObserve consistently and remains queryable; dashboards show trustworthy baseline data; backup/recovery expectations for the sandbox are documented. |
| Performance — observed, not promised | Fall observations to use as baselines, not guarantees: healer recovery about 10 s in demo; anomaly delay about 28 s at 6-sigma; Locust high-traffic run 333,732 requests, 0 failures, about 1,113 req/s on a laptop cluster. Database baseline in examples: low hundreds of ms is normal; sustained multi-second averages indicate degradation. |
| Measurability | AI and alerting claims must be measured against ground truth (Section 4, FR-AI-05). The acceptable false-positive rate is TBD — to be agreed with STARS, per the Outline. Do not substitute the Fall 0-false-alarm result as the target. |
| Usability | Onboarding must be one clear checklist before deep setup; documents must be simple to follow while technically accurate; dashboards must answer an operational question per panel. |
| Cost | Any cloud design must state sizing, requests/limits and scale-down behaviour. Fall pricing research (EKS control plane about $73/month; nodes about $25–$82/month) is retained as reference only, since AWS funding is not available. |
| Maintainability | Conventional Commits, lowercase-dash file names, `.yaml` not `.yml`, one subfolder per component, a README per component, documentation updated in the same PR as the change it describes. |
| Portability | What works on Minikube must move to K3s on the school VMs without a redesign: same namespaces, manifests and guides, with differences documented. |

### 6.1 Safety requirements

- No unsupervised autonomous changes to production systems — out of scope unless STARS explicitly approves.
- Remediation is a controlled action system, not unrestricted cluster access for an AI: least privilege, bounded actions, pre/post checks, timeout, rollback, audit.
- Risk tiers (Outline Section 10): **Low** — restart failed pod, automatic only when pre/post checks pass. **Medium** — bounded scaling within strict min/max, and clearing explicitly defined temporary paths, automatic within limits and logged. **High** — rollback deployment, human approval initially. **Critical** — production/broad cluster actions, human approval required, not part of unsupervised student experimentation.

## 7. Safety, security and business rules

### 7.1 Security requirements

- No passwords, tokens or real secrets in Git, issues, PRs or Slack. Example values files carry placeholders only.
- Kubernetes Secrets plus least-privilege service accounts and RBAC; permissions documented per component. Fall limitation to fix: the local healer currently uses the operator's kubeconfig with no dedicated service account.
- Authentication/authorization failures (401/403, expired tokens) must be visible as a distinct error category, including the known pattern where a proxied dashboard needs a separate admin-UI login.
- AI model rule: Claude/Anthropic/OpenAI acceptable; no models from China; stay model-agnostic.

### 7.2 Business rules

- Work only in the sandbox; never experiment against production STARS.
- AI-generated root causes are hypotheses, not truth, until validated against evidence.
- Releases are biweekly and gated by wargames; a failed component is reverted on `dev` and retried at the next wargame.
- Biweekly mentor meetings with STARS; weekly team syncs; one prioritised backlog with workstream epics.

### 7.3 Design and implementation constraints

- Team capacity: 12 students, about 5–10 hours per student per week over 24 weeks, with midterm and holiday interruptions.
- School VMs: faculty-only admin access, isolated local network, VM-to-VM traffic allowed, do not connect the VMs to AWS.
- OpenObserve Enterprise v1.1.2 limits what alert grouping can do today (FR-AI-03). Enterprise licensing review by Aerospace is still open.
- Secrets, naming and branching conventions in `CONTRIBUTING.md` are constraints, not preferences.

### 7.4 Legal and ethical considerations

Only mock/synthetic data is used, so no personal or proprietary production data is processed in the sandbox. Sanitised example logs in Drive are explicitly fictional and must stay that way in demos. Autonomous remediation raises accountability questions that the guardrail, approval and audit requirements exist to answer: a person must be able to see who or what acted, on what evidence, and how to undo it. AI outputs must be presented with confidence and limitations, never as certain fact.

## 8. Requirements validation and verification

- Each phase ends with a demo and a written exit-criteria review.
- Acceptance for a release = the Release Request acceptance tests pass at a wargame on a fresh cluster, existing functionality still operates, no release-blocking defects remain, logs/metrics/health checks behave as expected, evidence is documented, and rollback is reviewed and ready.
- Telemetry requirements are verified by the pytest suite and saved `test-results.xml`; AI requirements by the evaluation method in FR-AI-05; healing by scenario tests including an unsuccessful-remediation case.

## 9. Verification, traceability and open items

### 9.1 Traceability (summary)

| Requirement group | Main source | Verified by |
|---|---|---|
| FR-INF | Outline Sections 6–8; Slack VM decisions | Fresh-cluster wargame; VM install report |
| FR-GEN / FR-TST | `apps/` READMEs; failure catalog | TC-01 to TC-17; pytest suite |
| FR-OBS | `observability/` guides; Outline Package B | End-to-end validation by another member |
| FR-AI | `ai/` READMEs and `REPORT.md` | Precision/recall/F1, delay, false alarms/hr |
| FR-HEAL | `automation/` README; Outline Section 10 | Crash-deployment scenario; audit entries |
| FR-REL / FR-DOC | `CONTRIBUTING.md`; release checklist | Wargame record; checklist review |

### 9.2 To be determined (TBD) — do not assume

1. Acceptable false-alarm / false-positive rate for anomaly detection.
2. Alert-noise reduction numeric target.
3. Retention per OpenObserve stream; audit-log retention.
4. Whether Aerospace mock data, synthetic generators, or both are the primary AI test set.
5. Real medium/high-risk failure descriptions from Aerospace (examples promised; mock error data delivered 12 Nov).
6. AI-to-Automation hand-off contract (what AI sends, how Automation acts) — to be agreed before winter break.
7. OpenObserve Enterprise licence review outcome; incident-creation path for alert grouping.
8. Final VM sizing (6 CPU / 8 GB request outcome) and whether any 24/7 running is needed.
9. Which features the AI model should use besides log volume (advisor question, still open).
10. Phase 5 selection of 2–3 advanced features.

## Appendix A — Glossary (short)

**ADR** — architecture decision record. **IaC** — infrastructure as code. **K3s** — lightweight Kubernetes. **Minikube** — single-computer Kubernetes. **OTLP** — OpenTelemetry protocol. **Pod** — one running copy of an app. **PR** — pull request. **PVC** — persistent volume claim. **RCA** — root-cause analysis. **RBAC** — role-based access control. **SRD/SRS** — software requirements document/specification. **SDD** — software design document. **STARS** — The Aerospace Corporation's launch mission-assurance data platform (project context). **Wargame** — biweekly fresh-cluster release test.

## Appendix B — References

Project Outline & Proposal; `CONTRIBUTING.md`; component READMEs (`dev`); `ERROR_MANIFEST.md`; `EXAMPLE_ERRORS.md`; anomaly `REPORT.md`; Fall 2026 Presentation (40 slides); Slack recaps 18 Sep–6 Nov 2026.
