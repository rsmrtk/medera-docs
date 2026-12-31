# ADR-0001: k3d clusters on OrbStack

Status: accepted (2026-12-28).

## Context
Medera needs a local Kubernetes on an Apple M1 Max (arm64, 10 cores, 64 GB RAM) with at least 1 control plane and 3 workers.

## Options
| Option | For | Against |
|---|---|---|
| k3d | several nodes, built-in port load balancer, `--secrets-encryption`, light | k3s, not vanilla; Cilium needs a manual bpffs mount in the nodes |
| kind | vanilla Kubernetes, several nodes | no load balancer (needs MetalLB or cloud-provider-kind), heavier |
| Kubernetes in OrbStack | no setup | one node, the CNI cannot be replaced |

Criteria: several nodes, a replaceable CNI, ingress on host ports without extra components, memory use.

## Decision
k3d 5.9.0 with k3s v1.35.5 pinned by digest: 1 server (tainted, no workloads) and 3 agents labelled as zones `zone-a/b/c`. Traefik, flannel and the built-in NetworkPolicy controller are off because Envoy Gateway and Cilium replace them. The API and ingress ports listen only on 127.0.0.1. Scripts never switch the current context and always pass `--context`.

## Cost
- Zones are a simulation: all of them share one Mac, one disk and one network. In a cloud they are nodes in different AZs.
- One control plane: losing the server node stops the API. In a cloud this is a managed control plane (EKS, GKE) or 3 servers with etcd.
- k3s differs slightly from upstream (bundled components, sqlite instead of etcd on a single server).
