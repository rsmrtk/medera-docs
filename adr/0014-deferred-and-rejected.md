# ADR-0014: deferred and rejected

Status: accepted (2026-12-28), updated 2026-12-31.

| Item | Decision | Reason | What it would take |
|---|---|---|---|
| Route 53 DNS-01 and an IAM policy for the zone | rejected | The owner excluded AWS; a local root CA issues the certificates (ADR-0003) | An approved IAM policy for `_acme-challenge` TXT records and an ACME ClusterIssuer |
| WAF (OWASP CRS) | deferred | Coraza for Envoy Gateway is only a dynamic module tagged `0.6.0-dev` (ADR-0004) | A stable release or a separate WAF in front of the gateway |
| Rate limit | done, local | `BackendTrafficPolicy` limits each Envoy pod; OpenMRS locks an account after 7 failed logins | A global per-IP limit needs the rate limit service and Redis |
| PVC encryption | simulated | local-path does not encrypt volumes; FileVault encrypts the Mac disk | A StorageClass with KMS encryption in a cloud |
| Separate backup user with minimal rights | partial | The operator takes physical backups as root | A logical backup with a separate user, if the operator supports it |
| Default deny egress for all pods | partial | Limited for frontend and backend; MariaDB pods call the Kubernetes API and Garage (ADR-0012) | CiliumNetworkPolicy with `toEntities: kube-apiserver` |
| grype | rejected | trivy is already the CI gate; a second scanner repeats the same CVE data | |
| Trivy Operator | deferred | The weekly rescan in CI covers new CVEs for a small fixed image set | More images or a need for in-cluster reports |
| Falco | deferred | It needs an eBPF driver on the nodes; here nodes are containers in the OrbStack VM, and detections without a response process add nothing | Cloud nodes, Falco and falcosidekick |
| helm lint, tflint | not applicable | There are no own Helm charts and no Terraform | |
| Traces | deferred | Upstream turns them off; Tempo adds one more stateful component | Tempo and `OTEL_TRACES_EXPORTER=otlp` |
| Automatic promotion between repositories | deferred | It needs a token with write access to `medera-envs`; `scripts/promote.sh` is enough for one person | A GitHub App with rights to `medera-envs` only |
| Branch protection | deferred | Direct pushes are allowed while one person works on the project | Rulesets that require a pull request and a green `check` |
