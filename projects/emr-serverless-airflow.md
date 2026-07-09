# emr-serverless-airflow-dojo

## Summary

This dojo demonstrates a fictional **Data Platform Reliability** pattern for orchestrating Spark workloads on EMR Serverless using Airflow.

The focus is not only on submitting jobs. The focus is on reliability: idempotency, retries, backfill control, observability, cost guardrails, failure classification, and operational readiness.

This project is fictional and does not contain real datasets, customer data, production jobs, internal DAGs, proprietary business logic, cloud account details, or credentials.

## Problem statement

Data workloads often fail in ways that are different from stateless services. A retry may be safe, dangerous, expensive, or logically incorrect depending on how the workload handles input partitions, output paths, checkpoints, and downstream dependencies.

Common risks include:

- duplicate writes;
- unsafe retries;
- uncontrolled backfills;
- hidden partial failures;
- high cloud cost due to poor resource settings;
- weak observability for Spark jobs;
- unclear ownership between platform, data engineering, and application teams;
- lack of rollback or replay strategy.

This dojo explores how to design an orchestrated Spark workload with reliability controls from the beginning.

## Target persona

This project is designed for:

- Data Platform Reliability Engineers;
- Site Reliability Engineers working with data platforms;
- Cloud Infrastructure Engineers;
- Platform Engineers supporting batch workloads;
- engineers designing reliable Airflow and Spark operations.

It is not positioned as analytics dashboard development or DBA ownership.

## Goals

- Orchestrate synthetic Spark jobs using Airflow.
- Demonstrate safe retry patterns.
- Define idempotent input/output behavior.
- Control backfills explicitly.
- Add cost guardrails for serverless execution.
- Expose observability signals for job health.
- Separate platform concerns from business logic.
- Document operational readiness for data workloads.

## Non-goals

- Publishing real business transformations.
- Processing real datasets.
- Exposing cloud account IDs, IAM policies, buckets, or internal networks.
- Reusing proprietary DAGs or job definitions.
- Teaching generic SQL/reporting work.
- Building a full data warehouse product.

## Fictional architecture

```text
+-------------------+
| Airflow DAG       |
| scheduling/control|
+---------+---------+
          |
          v
+-------------------+       +--------------------+
| EMR Serverless    |------>| Spark job logs     |
| Spark execution   |       | metrics/events     |
+---------+---------+       +--------------------+
          |
          v
+-------------------+
| Synthetic storage |
| input/output data |
+---------+---------+
          |
          v
+-------------------+
| Observability     |
| metrics + alerts  |
+-------------------+
```

## Reliability design

### Idempotency

A job should be designed so that retrying it does not corrupt output.

Possible lab strategies:

- write to a temporary path first;
- validate output before promotion;
- use deterministic partition keys;
- avoid appending blindly to final destinations;
- store execution metadata;
- make the final commit explicit.

### Safe retries

Retries should be based on failure type.

Example classification:

| Failure type | Retry? | Notes |
|---|---:|---|
| transient infrastructure error | yes | Use bounded retries and backoff. |
| missing input partition | no | Requires upstream validation. |
| schema mismatch | no | Requires data contract review. |
| capacity throttling | maybe | Retry with backoff and cost guardrails. |
| output validation failure | no | Requires investigation before rerun. |

### Backfill control

Backfills should be explicit and bounded.

A safe backfill model should include:

- date-range validation;
- maximum partitions per run;
- approval flag for large reprocessing;
- cost estimation before execution;
- isolated output path for validation;
- clear replay strategy.

### Cost guardrails

Serverless does not mean costless.

The dojo should demonstrate:

- max execution time;
- worker limits;
- input size estimation;
- budget labels/tags;
- alerts on abnormal duration or resource usage;
- teardown guidance for cloud resources.

## Example fictional DAG flow

```text
validate_input_partition
        |
        v
estimate_cost_and_runtime
        |
        v
submit_emr_serverless_job
        |
        v
wait_for_completion
        |
        v
validate_output
        |
        v
promote_output_or_mark_failed
```

## Example synthetic Airflow task names

```python
validate_input_partition
estimate_execution_cost
submit_spark_job
wait_for_spark_job
collect_job_metrics
validate_output_contract
promote_validated_output
notify_on_failure
```

## Observability signals

Synthetic metrics and events may include:

- job duration;
- job state;
- retry count;
- input partition count;
- processed records;
- output validation result;
- estimated vs. actual cost;
- executor failure count;
- backfill size;
- SLA miss indicator.

## Reliability concepts demonstrated

- Data workload idempotency.
- Safe retries and backoff.
- Controlled backfill.
- Serverless cost guardrails.
- Spark job observability.
- Operational readiness for batch platforms.
- Separation of platform orchestration from business logic.

## Expected deliverables in future implementation

- Synthetic Airflow DAG.
- Local DAG validation workflow.
- Mock EMR Serverless job submission layer.
- Synthetic Spark job example.
- Backfill configuration file.
- Cost guardrail configuration.
- Runbook for failed jobs.
- Architecture diagram under `assets/diagrams/`.

## Success criteria

The dojo is successful if a reader can understand:

- why data platform reliability is not only about scheduling jobs;
- how idempotency changes retry safety;
- how backfills can be controlled instead of improvised;
- how observability improves batch workload operations;
- how cost guardrails fit into reliability engineering.

## Confidentiality boundary

This project must not include real datasets, production DAGs, business logic, cloud account IDs, IAM roles, bucket names, logs, screenshots, employer/client names, or proprietary data platform patterns.
