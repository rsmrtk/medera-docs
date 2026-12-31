# Runbook: Medera is slow (MederaLatencyBudgetBurn*)

SLI: the share of backend requests through Envoy (route `/openmrs`) that take longer than 1 s. SLO: 95% are faster. The Grafana home page shows p50/p95/p99 and response classes. `k` is defined in [README.md](README.md).

1. One endpoint or all of them? Envoy logs in Grafana Explore, Loki: `{namespace="envoy-gateway-system"} |= "/openmrs/ws"`.
2. JVM: heap, GC and threads in the "JVM" dashboard. If the heap is at the limit and GC runs often, raise `-Xmx` in `deploy/base/app/backend.yaml` of `medera` together with the memory limit, through a pull request.
3. CPU: `k -n medera top pod`. There is no CPU limit on purpose (ADR-0012); if a node is overloaded, check `k top nodes`. Staging and prod share the CPU of one Mac: check whether a test is running on staging.
4. DB: slow queries.
   ```sh
   k -n medera exec <primary> -c mariadb -- sh -c 'mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" -e "SHOW FULL PROCESSLIST"'
   ```
5. Patient search is slow after a bulk import: the Lucene index is being rebuilt in the background. Wait for it.
