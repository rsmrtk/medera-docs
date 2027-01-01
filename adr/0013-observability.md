# ADR-0013: observability and SLOs

Status: accepted (2026-12-28).

## Decision
- kube-prometheus-stack (Prometheus, Alertmanager, Grafana, kube-state-metrics, node-exporter), Loki as a single process, Alloy and blackbox exporter in the `monitoring` namespace of each cluster. The Grafana password comes from OpenBao.
- Logs: Alloy reads all pod logs through the Kubernetes API (no hostPath) and writes to Loki, 7 days retention.
- OpenMRS JVM metrics: the OpenTelemetry Java agent in the upstream image sends OTLP to Alloy, which writes to Prometheus. Traces are off, as in upstream.
- Availability SLI: a synthetic check of `/openmrs/health/alive` through Envoy with TLS verification every 30 s. Latency SLI: the Envoy `upstream_rq_time` histogram for the `/openmrs` route.
- SLOs are targets, not claims: 99.5% availability over 30 days, 95% of requests faster than 1 s over 30 days.
- SLOs, budgets and burn rates count only business hours (Mon-Fri 09:00-18:00 Kyiv), because the Mac sleeps at other times. The gate is in UTC and has to be moved by one hour in summer. Other metrics are not gated.
- Prometheus keeps 35 days, longer than the SLO window. The 30-day availability counts a missing check as a failed one, because when the whole VM hangs, Prometheus hangs with it and records nothing.
- Multiwindow burn-rate alerts: page at 14.4x (1h and 5m) and 6x (6h and 30m), ticket at 1x (3d and 6h). Separate alerts cover stale backups, the DR canary, a failed restore test and missing probe data. Every alert has a `runbook_url`.
- Notifications: prod sends to Telegram. Staging has the same SLOs and alerts but no receiver, so tests and game days page no one. `make telegram` refuses to configure staging.

## Cost
- One instance of each component on a local disk: a simulation. In a cloud: Loki on S3, Prometheus with long-term storage, a 3-replica Alertmanager.
- The synthetic SLI sees one path only. Real user errors are visible in Envoy metrics, but there is no SLO on them because there are no real users.
