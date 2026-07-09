# Platform SRE Portfolio

Public technical portfolio focused on **Platform Engineering**, **Site Reliability Engineering**, **Cloud Infrastructure**, and **Reliability Engineering**.

This repository contains fictional, safe, reproducible technical laboratories designed to demonstrate engineering judgment, operational maturity, automation practices, and reliability-oriented architecture. It does **not** contain real production data, employer/client names, internal architectures, credentials, proprietary workflows, or confidential information.

## Positioning

I use the term **DevOps** as a methodology and cultural operating model, not as a job title.

My professional positioning is centered on:

- Platform Engineering
- Site Reliability Engineering
- Cloud Infrastructure Engineering
- Reliability Engineering
- Observability, automation, and operational excellence
- Kubernetes, cloud-native platforms, GitOps, and controlled remediation
- Incident learning, resilience, platform standards, and engineering enablement

This portfolio is intentionally **not** positioned as full-stack development, DBA ownership, N1/N2 support, telecom support, generic infrastructure support, or “do-everything IT”.

## Repository goals

The goal of this repository is to show how I think about technical systems in a safe and public way:

- how platform capabilities can be standardized and exposed to engineering teams;
- how observability can become a product instead of an afterthought;
- how remediation can be driven by sustained signals rather than blind restarts;
- how data platform workloads can be made reliable, observable, idempotent, and cost-aware;
- how Kubernetes architecture choices change under latency, quorum, storage, routing, and failure-domain constraints.

Every project is written as a **dojo**: a controlled learning environment with fictional components, reproducible scenarios, explicit assumptions, and clear boundaries.

## Projects

| Project | Area | Summary |
|---|---|---|
| [observability-control-plane-dojo](projects/observability-control-plane.md) | Platform Engineering / Observability | Standardizes dashboards, alerts, runbooks, ownership metadata, and observability workflows through GitOps. |
| [keda-vault-self-healing-dojo](projects/keda-vault-self-healing.md) | Kubernetes / SRE | Demonstrates controlled remediation based on sustained Vault/secret failure metrics using Prometheus and KEDA, avoiding blind cron restarts. |
| [emr-serverless-airflow-dojo](projects/emr-serverless-airflow.md) | Data Platform Reliability | Orchestrates Spark workloads on EMR Serverless with Airflow, focusing on idempotency, observability, safe retries, controlled backfills, and cost guardrails. |
| [multi-site-kubernetes-dojo](projects/multi-site-kubernetes.md) | Kubernetes Architecture / Reliability | Simulates two network/failure domains and compares stretched cluster vs. multi-cluster strategies. |

## Documentation

- [About this portfolio](docs/about.md)
- [Career positioning](docs/career-positioning.md)
- [Architecture principles](docs/architecture-principles.md)
- [Disclaimer](DISCLAIMER.md)
- [Security policy](SECURITY.md)

## Repository structure

```text
platform-sre-portfolio/
├── README.md
├── LICENSE
├── DISCLAIMER.md
├── SECURITY.md
├── docs/
│   ├── about.md
│   ├── career-positioning.md
│   └── architecture-principles.md
├── projects/
│   ├── observability-control-plane.md
│   ├── keda-vault-self-healing.md
│   ├── emr-serverless-airflow.md
│   └── multi-site-kubernetes.md
└── assets/
    ├── diagrams/
    └── images/
```

## Safety and confidentiality model

This repository follows a strict public-portfolio safety model:

- no real employer/client names;
- no production incidents;
- no internal platform diagrams;
- no real service names, namespaces, domains, buckets, queues, databases, clusters, or account IDs;
- no credentials, secrets, tokens, certificates, private keys, or access patterns;
- no proprietary runbooks, alerts, dashboards, queries, or internal workflows;
- no screenshots from private tools;
- no data extracted from production systems;
- no claim that any fictitious architecture represents a real environment.

All examples are fictional and designed only to communicate engineering practices.

## How to use this repository

Readers can use this portfolio in three ways:

1. **As a technical profile** — to understand my engineering positioning and problem-solving style.
2. **As a set of reproducible labs** — to explore reliability scenarios with safe, synthetic inputs.
3. **As a discussion anchor** — to support interviews, architecture conversations, technical mentoring, and engineering decision reviews.

Future iterations may include Terraform modules, Kubernetes manifests, local Docker Compose scenarios, diagrams, sample dashboards, synthetic metrics, CI workflows, and runbook templates.

## Licensing

This repository uses a mixed licensing model:

- **Code and automation assets:** Apache License 2.0.
- **Project documentation:** Creative Commons Attribution 4.0 International (CC BY 4.0).
- **Personal portfolio content, branding, narrative texts, and case-study-style writing:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0).

See [LICENSE](LICENSE) for details.

## Contact

This repository is designed for professional portfolio review and technical discussion. For collaboration, technical conversations, or career-related contact, use the public contact channels listed in my professional profile.
