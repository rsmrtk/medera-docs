# Runbook: Medera is unavailable (MederaAvailabilityBudgetBurn*)

The alert counts failed synthetic checks of `GET https://medera.rsmrtk-camp.online/openmrs/health/alive` (blackbox through Envoy, TLS, route, backend). SLO: 99.5% over 30 days, business hours only. The dashboard is the Grafana home page. `k` is defined in [README.md](README.md).

## 1. Where the path breaks (2 min)
```sh
k -n monitoring port-forward svc/blackbox-prometheus-blackbox-exporter 9115 &
svc=$(k -n envoy-gateway-system get svc -l gateway.envoyproxy.io/owning-gateway-name=edge -o jsonpath='{.items[0].metadata.name}')
curl -s "localhost:9115/probe?module=https_medera&target=https://$svc.envoy-gateway-system.svc/openmrs/health/alive&debug=true" | tail -30
```
- TLS error: certificate `wildcard-rsmrtk-camp` (`k -n ingress get certificate`), cert-manager.
- 503 from Envoy without an upstream: the backend is not ready, go to step 2.
- 404: the route (`k -n medera get httproute medera -o yaml`, conditions `Accepted` and `ResolvedRefs`).
- The probe is fine but the browser fails: the shared edge proxy (`docker logs medera-edge`) or dnsmasq. Run `make shared ENV=prod`.
- Everything hung, metrics have a gap and load is in the hundreds: the OrbStack VM got no CPU time from the Mac. Look at what runs on the Mac (`grep 'health check failed' ~/.orbstack/log/vmgr.log` shows when). Close it, then check the DB replica and the backend.
- Everything timed out after an OrbStack restart: stale Cilium node IPs. Run `make bootstrap ENV=prod`.

## 2. Backend
```sh
k -n medera get pods -l app.kubernetes.io/name=medera-backend
k -n medera logs deploy/backend --tail=200
k -n medera get events --sort-by=.lastTimestamp | tail -20
```
- `CrashLoopBackOff` or `OOMKilled`: memory limit 3Gi, `-Xmx2g`. Check `lastState`.
- Long startup (the startup probe allows 60 min): normal after a schema update, check the Liquibase log.
- `Listener.contextInitialized ... Failed to obtain JDBC connection`: the DB was lost during the start. The startup probe restarts the container by itself.
- `Communications link failure`: go to step 3.
- Rejected at admission (`verify-signatures`, `trusted-registry`): the image is not from the mirror or is not signed for this environment (ADR-0012).

## 3. Database
```sh
k -n medera get mariadb medera-db
k -n medera get mariadb medera-db -o jsonpath='{.status.currentPrimary}'
k -n medera get pods -l app.kubernetes.io/name=mariadb
```
The primary is down and no failover happened: `k -n mariadb-operator logs deploy/mariadb-operator`. Data is damaged: [restore.md](restore.md).

## 4. Rollback
If the failure started after a change in Git: revert the promotion commit in `medera-envs`, push, sync `medera-prod` in Argo CD, and check that `status.sync.revision` equals the SHA of the revert commit.

## After the incident
Write a postmortem if more than 20% of the monthly budget was used.
