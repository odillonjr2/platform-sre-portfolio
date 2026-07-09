# keda-vault-self-healing-dojo

## Summary

This dojo demonstrates a fictional **Kubernetes/SRE** pattern for controlled remediation when an application enters a sustained secret or Vault-related failure state.

The core idea is to avoid blind periodic restarts. Instead of restarting workloads by cron, the system reacts only when Prometheus metrics indicate a sustained and actionable failure condition.

This project is fictional and safe. It does not include real Vault paths, real application names, real incident details, proprietary plugins, credentials, or production configuration.

## Problem statement

Some workloads depend on secrets or tokens retrieved from a secret-management system. When authentication, renewal, or secret-fetching behavior fails, the application may remain degraded until the process is restarted or the failure condition is remediated.

A naive response is to restart workloads on a schedule. That approach is risky because:

- it restarts healthy pods unnecessarily;
- it hides the real failure mode;
- it can create avoidable disruption;
- it may increase incident noise;
- it does not prove the system was actually unhealthy;
- it can conflict with deployments, autoscaling, or maintenance windows.

This dojo explores a safer remediation pattern based on sustained metrics.

## Target persona

This project is designed for:

- Site Reliability Engineers;
- Platform Engineers;
- Kubernetes Engineers;
- Cloud Infrastructure Engineers;
- engineers designing automated remediation guardrails.

It is not positioned as manual N1/N2 restart support.

## Goals

- Detect sustained Vault/secret-related failure signals using synthetic metrics.
- Use Prometheus as the decision signal source.
- Use KEDA as a controlled event-driven remediation mechanism.
- Avoid blind cron restarts.
- Define safety windows, cooldowns, and guardrails.
- Make remediation observable and auditable.
- Document when automation should stop and require human review.

## Non-goals

- Publishing real Vault configuration.
- Exposing internal token renewal behavior.
- Recreating any proprietary connector or plugin.
- Automating unsafe production restarts.
- Treating restart as the only valid remediation.
- Bypassing Kubernetes RBAC, security controls, or ownership boundaries.

## Fictional architecture

```text
+-----------------------+
| demo application pod  |
| emits synthetic metric|
+-----------+-----------+
            |
            v
+-----------------------+       +-----------------------+
| Prometheus            |<------| synthetic exporter    |
| stores failure signal |       | creates demo failures |
+-----------+-----------+       +-----------------------+
            |
            v
+-----------------------+
| KEDA ScaledObject     |
| Prometheus trigger    |
+-----------+-----------+
            |
            v
+-----------------------+
| controlled action     |
| scale/remediate path  |
+-----------------------+
```

## Signal design

The remediation should be triggered only by a sustained signal, not by a single log line or transient error.

Example synthetic signals:

```text
vault_secret_fetch_failures_total
vault_token_renewal_failures_total
application_secret_age_seconds
application_secret_last_success_timestamp
application_readiness_degraded_due_to_secret
```

Example Prometheus-style condition:

```promql
increase(vault_secret_fetch_failures_total{app="demo-app"}[10m]) > 5
```

A safer condition could combine multiple signals:

```promql
increase(vault_secret_fetch_failures_total{app="demo-app"}[10m]) > 5
and
application_readiness_degraded_due_to_secret{app="demo-app"} == 1
```

## Remediation model

The dojo should demonstrate remediation as a controlled path, not a magic restart button.

Possible remediation actions in a lab environment:

- scale a demo deployment down and back up;
- restart only pods that match a safe label selector;
- trigger a synthetic recovery workflow;
- annotate the workload with remediation metadata;
- emit an event for audit and visibility.

## Guardrails

Any automated remediation must include guardrails:

- minimum failure duration;
- cooldown period;
- maximum remediation attempts per time window;
- namespace allowlist;
- label-based targeting;
- opt-in annotation;
- maintenance-window awareness;
- alert when remediation fails;
- stop condition requiring human review;
- audit trail.

## Example fictional KEDA trigger

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: demo-secret-failure-remediation
  namespace: demo
spec:
  scaleTargetRef:
    name: demo-remediation-worker
  cooldownPeriod: 600
  minReplicaCount: 0
  maxReplicaCount: 1
  triggers:
    - type: prometheus
      metadata:
        serverAddress: http://prometheus.demo.svc:9090
        metricName: sustained_secret_failure
        threshold: "1"
        query: |
          increase(vault_secret_fetch_failures_total{app="demo-app"}[10m]) > 5
```

This example is synthetic and intentionally incomplete. A real implementation would require security review, RBAC design, ownership approval, audit logging, and production-specific testing.

## Reliability concepts demonstrated

- Sustained-signal remediation.
- KEDA event-driven scaling.
- Prometheus-based control signals.
- Safe automation boundaries.
- Reduction of blind restarts.
- Operational auditability.
- Failure-mode-driven platform design.

## Expected deliverables in future implementation

- Synthetic metric exporter.
- Demo Kubernetes deployment.
- Prometheus rules.
- KEDA ScaledObject.
- Remediation worker with dry-run mode.
- Runbook explaining detection, action, rollback, and escalation.
- Failure-injection script for lab use.
- Diagram under `assets/diagrams/`.

## Success criteria

The dojo is successful if it demonstrates:

- why cron-based restarts are a weak remediation strategy;
- how sustained metrics improve remediation quality;
- how KEDA can connect observability signals to controlled actions;
- how guardrails prevent automation from becoming a new source of risk;
- how to explain the difference between symptom mitigation and root-cause resolution.

## Confidentiality boundary

This project must not include real Vault configuration, real secret paths, real errors from production logs, internal architecture, proprietary application behavior, screenshots, employer/client names, or operational incidents.
