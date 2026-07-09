# Security Policy

## Supported content

This repository contains portfolio documentation and, in future iterations, may include synthetic labs, example manifests, local automation, diagrams, and reproducible demo assets.

No real credentials, private architecture, production data, or confidential information should ever be committed.

## Reporting a security issue

If you find a security issue in this repository, please open a private security advisory when available or contact the repository owner through the public professional contact channel.

Please do not create a public issue containing secrets, exploit details, sensitive data, or information that could increase risk.

## Secret-handling policy

The repository must not contain:

- cloud access keys;
- API tokens;
- passwords;
- certificates or private keys;
- kubeconfigs;
- SSH keys;
- real Vault paths or secret engines;
- internal hostnames, URLs, domains, or IP ranges;
- production logs or traces;
- proprietary queries, dashboards, or runbooks.

Use only synthetic placeholders such as:

```text
example.local
cluster-a
service-demo
namespace-demo
REDACTED
```

## Demo environment expectations

All future labs should be designed to run in local or disposable environments. Any cloud deployment example must include explicit cost warnings, teardown instructions, and least-privilege guidance.
