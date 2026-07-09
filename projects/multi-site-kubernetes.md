# multi-site-kubernetes-dojo

## Summary

This dojo explores Kubernetes architecture across two fictional failure domains or network sites.

The lab compares two strategies:

1. **Stretched cluster** — one Kubernetes control plane or cluster spanning multiple sites.
2. **Multi-cluster** — independent clusters per site with higher-level routing, deployment intent, and failure-domain isolation.

The goal is to reason about latency, quorum, storage, routing, failure domains, operational complexity, and deployment intent.

This project is fictional and safe. It does not reproduce any real production topology, internal network, private architecture, or employer/client environment.

## Problem statement

Running workloads across multiple sites can improve availability, but it can also introduce new failure modes. A design that looks resilient on a diagram may fail under latency, quorum loss, storage inconsistency, routing split-brain, or unclear operational ownership.

Common mistakes include:

- treating two sites as one simple capacity pool;
- ignoring control-plane quorum requirements;
- assuming storage works the same across latency boundaries;
- failing to define traffic-routing behavior during partial outages;
- mixing disaster recovery goals with active-active architecture claims;
- deploying workloads without expressing placement intent;
- ignoring operational complexity.

This dojo makes those trade-offs explicit.

## Target persona

This project is designed for:

- Platform Engineers;
- Site Reliability Engineers;
- Kubernetes Engineers;
- Cloud Infrastructure Engineers;
- architects evaluating multi-site or multi-region patterns.

It is not positioned as telecom support or generic network support.

## Goals

- Simulate two fictional network/failure domains.
- Compare stretched cluster and multi-cluster approaches.
- Document latency, quorum, storage, routing, and failover trade-offs.
- Demonstrate intent-based deployment thinking.
- Define failure scenarios and expected behavior.
- Make the operational model explicit.

## Non-goals

- Publishing real network diagrams.
- Exposing real cluster names, IP ranges, domains, ingress rules, or routing paths.
- Recreating any employer/client architecture.
- Claiming that one pattern is always correct.
- Building a production disaster recovery platform.

## Fictional topology

```text
+-----------------------------+       +-----------------------------+
| site-a                      |       | site-b                      |
| fictional failure domain    |       | fictional failure domain    |
|                             |       |                             |
| workloads                   |       | workloads                   |
| ingress-a                   |       | ingress-b                   |
| storage-a                   |       | storage-b                   |
+--------------+--------------+       +--------------+--------------+
               |                                     |
               +-------------- network --------------+
```

## Architecture option 1: stretched cluster

A stretched cluster attempts to operate as a single Kubernetes cluster across multiple sites.

### Potential benefits

- one cluster abstraction;
- one deployment target;
- simpler application-facing model;
- shared scheduling surface;
- fewer cluster-level objects to manage.

### Risks and trade-offs

- control-plane quorum sensitivity;
- network latency affecting cluster behavior;
- storage consistency challenges;
- failure-domain coupling;
- harder blast-radius isolation;
- risk of treating remote capacity as local capacity;
- complex troubleshooting during partial network failures.

### Questions to answer

- Where does the control plane run?
- What happens when the inter-site link degrades?
- Can etcd maintain quorum safely?
- Is storage synchronous, asynchronous, replicated, or site-local?
- Are workloads allowed to move between sites automatically?
- What is the expected behavior during split-brain conditions?

## Architecture option 2: multi-cluster

A multi-cluster model runs independent clusters per site and uses higher-level routing, deployment, observability, and policy layers.

### Potential benefits

- stronger failure-domain isolation;
- independent cluster lifecycle;
- site-local control planes;
- clearer blast-radius boundaries;
- easier partial failover reasoning;
- better alignment with site-local storage and networking.

### Risks and trade-offs

- more operational complexity;
- duplicated platform components;
- cross-cluster service discovery challenges;
- deployment consistency concerns;
- higher need for automation and standards;
- more complex observability and incident workflows.

### Questions to answer

- How is deployment intent expressed?
- Which services run active-active, active-passive, or single-site?
- How is traffic routed during partial failure?
- How are secrets and configuration synchronized safely?
- How are dashboards, alerts, and runbooks standardized across clusters?
- What happens when one site is healthy but the global routing layer is degraded?

## Intent-based deployment

The dojo should avoid deploying workloads randomly across sites. Workload placement should express intent.

Example synthetic placement policies:

```yaml
service: api-demo
placement:
  mode: active-active
  sites:
    - site-a
    - site-b
  failover: controlled
  storage_dependency: site-local
  latency_sensitivity: medium
```

```yaml
service: ledger-demo
placement:
  mode: active-passive
  primary_site: site-a
  secondary_site: site-b
  failover: manual-approval
  storage_dependency: strongly-consistent
  latency_sensitivity: high
```

## Failure scenarios

The lab should eventually simulate:

- site-a workload failure;
- site-b workload failure;
- inter-site latency increase;
- inter-site packet loss;
- ingress failure in one site;
- storage unavailability in one site;
- control-plane degradation;
- partial routing failure;
- configuration drift between sites;
- observability gap during failover.

## Evaluation dimensions

| Dimension | Stretched cluster | Multi-cluster |
|---|---|---|
| Operational simplicity | Higher at first | Lower at first |
| Failure-domain isolation | Weaker | Stronger |
| Control-plane dependency | Shared | Site-local |
| Storage complexity | High across sites | Usually clearer per site |
| Deployment consistency | Simpler target | Requires automation |
| Blast radius | Larger | More contained |
| Routing complexity | May be hidden | Must be explicit |
| Incident reasoning | Can be ambiguous | More explicit but broader |

## Reliability concepts demonstrated

- Failure-domain modeling.
- Quorum awareness.
- Network-latency impact.
- Storage locality and consistency trade-offs.
- Active-active vs. active-passive design.
- Intent-based deployment.
- Routing and failover strategy.
- Operational complexity as an architecture cost.

## Expected deliverables in future implementation

- Local simulation using lightweight Kubernetes clusters.
- Network latency and packet-loss simulation.
- Example workload placement definitions.
- Failure-scenario scripts.
- Architecture decision records comparing both models.
- Diagrams under `assets/diagrams/`.
- Runbook for partial site failure.
- Observability dashboard mockups using synthetic metrics.

## Success criteria

The dojo is successful if it helps a reader understand:

- why multi-site Kubernetes is not only a scheduling problem;
- when stretched clusters become risky;
- why multi-cluster designs improve isolation but increase platform complexity;
- how latency, quorum, storage, and routing influence reliability;
- how deployment intent makes architecture behavior clearer.

## Confidentiality boundary

This project must not include real network diagrams, IP ranges, cluster names, domains, routing policies, storage configuration, employer/client names, incident details, screenshots, or proprietary architecture decisions.
