# Runbook: no synthetic check data (MederaSyntheticProbeMissing)

Without `probe_success` the availability alerts do not fire even in a full outage. `k` is defined in [README.md](README.md).

1. `k -n monitoring get pods`: blackbox, Prometheus and the operator must be Running.
2. `k -n monitoring get probe medera -o yaml`: the target must contain the current Envoy service name (`k -n envoy-gateway-system get svc -l gateway.envoyproxy.io/owning-gateway-name=edge`). The name changes when the gateway is recreated; `make platform` sets it again.
3. Prometheus UI, Status, Targets: `probe/monitoring/medera`.
4. All targets on other nodes are down: Cilium has stale node IPs after an OrbStack restart. Run `make bootstrap`.
