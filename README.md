# Leon Westermeir

**IT Consultant at Woodmark Consulting GmbH since October 2026 · Augsburg, Germany**

I build tools for teams that spend too much time checking spreadsheets, moving files and reconciling monthly reports. My background is in systems integration and International Information Systems (B.Sc.).

## Automatisierung für kleine Teams

Für ausgewählte Nebenprojekte automatisiere ich Excel- und CSV-Auswertungen oder setze einen klar abgegrenzten Ablauf in Microsoft 365 um. Zum Einstieg reichen eine Beschreibung des manuellen Schritts und ein Beispiel für das gewünschte Ergebnis. Bitte keine Kundendaten per E-Mail senden.

[Projekt anfragen](mailto:leon.westermeir@ibmw-engineering.com?subject=Projektanfrage%20Automatisierung) · [Interaktive Demo](https://operations-kpi-automation-demo.vercel.app/)

| Aufgabe | Beispiel zum Ausprobieren |
| --- | --- |
| Fehlerhafte Zeilen vor dem Monatsbericht erkennen | [Datenprüfung mit Python, FastAPI und Power Query](https://github.com/leonwwest/operations-kpi-automation-demo) |
| Microsoft-365-Konfiguration nachvollziehbar prüfen | [Tenant Guard mit synthetischen Testdaten](https://github.com/leonwwest/azure-m365-automation-lab) |
| Lagerbestände und Nachbestellungen überblicken | [SmartStock im Browser](https://leonwwest.github.io/smartstock-portfolio/) · [Code](https://github.com/leonwwest/smartstock-portfolio) |

These are personal examples. They contain no claims about my employer’s projects.

## Cloud and platform engineering

1. [Azure Platform IaC](https://github.com/leonwwest/azure-platform-iac-lab)<br>
   Terraform, AzureRM v5, secretless GitHub OIDC, policy tests, security scans and a protected apply
   path.
2. [GitOps Platform Lab](https://github.com/leonwwest/gitops-platform-lab)<br>
   Kubernetes Desired State, Argo CD reconciliation, Kustomize overlays, SLOs, observability and a
   tested recovery exercise.
3. [Incident Automation Lab](https://github.com/leonwwest/slow-ai-app-incident-lab)<br>
   Prometheus, Grafana, Loki and OpenTelemetry signals correlated into explainable, approval-safe
   incident triage.
4. [Azure & Microsoft 365 Tenant Guard](https://github.com/leonwwest/azure-m365-automation-lab)<br>
   Read-only inventory, deterministic governance checks, evidence exports and approval-gated
   remediation.

## DevOps proof map

| Capability | Inspectable evidence |
|---|---|
| Infrastructure as Code | Terraform modules, native policy tests, AzureRM contracts and documented teardown |
| CI/CD controls | Pull-request verification, security scans, OIDC plan identities and protected manual apply |
| Platform operations | Kubernetes, Kustomize, Argo CD self-healing and Git-based drift recovery |
| Observability | Prometheus metrics, Grafana dashboards, Loki logs, OpenTelemetry traces and SLO burn rates |
| Reliability | Failure injection, runbooks, recovery exercises and explicit production boundaries |
| Supply-chain safety | CodeQL, Trivy, Checkov, dependency audits, SHA-pinned actions and SPDX SBOMs |

## How I operate

- Git records the intended state; automation makes changes reviewable and repeatable.
- Short-lived identity and least privilege replace long-lived cloud credentials.
- Read-only discovery comes before any approval-gated change.
- Tests, execution captures and runbooks turn a demo into operational evidence.
- Limitations stay visible. These public labs do not claim customer or production-cluster usage.

Additional work is available in the
[engineering portfolio](https://github.com/leonwwest/leon-westermeir-portfolio), including data
quality automation, a private-AI platform lab and product engineering across Swift, Go and
Cloudflare Workers.
