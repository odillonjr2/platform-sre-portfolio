# Architecture Principles

This document defines the architecture principles used across the portfolio dojos.

The purpose is not to create perfect reference architectures. The purpose is to make technical reasoning explicit, safe, reproducible, and useful for platform and reliability discussions.

## 1. Reliability is designed before failure happens

Reliable systems are not created only by reacting to incidents. They are designed with expected failure modes, degraded states, ownership boundaries, and recovery paths.

Each project should make clear:

- what can fail;
- how failure is detected;
- what recovery action is allowed;
- what action requires human approval;
- what data proves the system recovered;
- what blast radius is acceptable.

## 2. Observability is a platform capability

Observability should not be treated as a collection of random dashboards created after problems occur.

A platform-oriented observability model should include:

- standard telemetry conventions;
- ownership metadata;
- golden signals and service-level indicators;
- dashboard templates;
- alert quality standards;
- runbook links;
- escalation paths;
- environment and service classification;
- GitOps-based change management.

## 3. Automation must be safe, bounded, and explainable

Automation should reduce repetitive work and response time, but uncontrolled automation can make incidents worse.

Every automated action should define:

- trigger conditions;
- minimum signal duration;
- rate limits;
- rollback or stop conditions;
- audit trail;
- ownership;
- alerting behavior;
- manual override;
- expected and unexpected outcomes.

## 4. Prefer sustained signals over single events

Single log lines, transient errors, and short spikes are usually poor triggers for remediation.

The dojos prefer sustained signals such as:

- error rate over a time window;
- repeated authentication failures;
- degraded readiness over multiple checks;
- queue or consumer lag trends;
- saturation over a defined period;
- missing heartbeat or stale telemetry.

This reduces false positives and avoids unnecessary restarts, failovers, or scaling events.

## 5. GitOps is a governance and repeatability mechanism

GitOps is not just “YAML in a repository”. It is a way to make platform changes reviewable, auditable, reproducible, and easier to roll back.

Portfolio examples should prefer GitOps for:

- dashboards;
- alert rules;
- runbook metadata;
- service ownership declarations;
- KEDA ScaledObjects;
- Kubernetes manifests;
- Airflow DAG configuration;
- environment-specific overlays;
- architecture documentation.

## 6. Architecture decisions are trade-offs

No architecture is universally correct.

For example:

- a stretched Kubernetes cluster may simplify deployment but increase sensitivity to latency and quorum issues;
- multi-cluster architecture may improve failure-domain isolation but increase operational complexity;
- automated remediation may reduce recovery time but increase risk if the trigger is wrong;
- retries may improve resilience but amplify load if backoff and idempotency are poorly designed;
- cost guardrails may protect budgets but must not hide real capacity requirements.

Each dojo should document trade-offs clearly.

## 7. Ownership must be explicit

A reliable platform needs clear ownership. Ambiguous ownership creates slow incident response, duplicated work, and fragile systems.

Examples of ownership metadata include:

- service owner;
- technical owner;
- business criticality;
- escalation path;
- runbook link;
- dashboard link;
- alert routing;
- dependency map;
- maintenance window expectations.

## 8. Reproducibility matters

A portfolio lab should be easy to understand and eventually easy to run.

Whenever code is added, the project should include:

- prerequisites;
- local setup;
- expected output;
- teardown steps;
- synthetic data generation;
- known limitations;
- cost warnings for cloud resources;
- troubleshooting notes.

## 9. Security and confidentiality are part of architecture

Public portfolio work must be designed with confidentiality boundaries.

The architecture must avoid:

- real secrets;
- real domains;
- real account IDs;
- real customer data;
- employer-specific names;
- screenshots from internal systems;
- proprietary workflows;
- private incident details.

The default model is fictional, synthetic, and safe.

## 10. Operational clarity is a deliverable

A good platform deliverable is not only the code. It also includes the operational model around it.

Each project should aim to include:

- architecture diagram;
- decision record;
- runbook;
- alerting strategy;
- failure scenarios;
- test plan;
- rollback plan;
- ownership model;
- limitations and future improvements.
