# ADR-0012: supply chain and accepted scanner risks

Status: accepted (2026-12-28), updated for branch-based trust (2026-12-31).

## Decision
- All images in the `medera` namespace come only from `ghcr.io/rsmrtk/medera/*` by digest. The list is `images/images.txt` in `medera-workflow`.
- For each image, `images.yml` runs trivy (gate: CRITICAL with a fix available), `crane copy` with the same digest, an SBOM (syft, SPDX) as a cosign attestation, and a keyless cosign signature through GitHub Actions OIDC. No signing key exists anywhere.
- In namespaces labelled `images.medera.io/verify=true`, Kyverno rejects any other registry (`trusted-registry`) and checks the signature and its Rekor entry (`verify-signatures`).
- The signature identity contains the branch. Staging trusts `images.yml@refs/heads/staging`, prod trusts only `images.yml@refs/heads/master`. An image that was signed only on staging cannot run in prod.
- Actions are pinned by full SHA, workflows start from `permissions: {}`, jobs get minimal rights. CI tools have fixed versions and are verified against the sha256 in `scripts/ci-tools.sh`.
- `scan-gate-selftest` scans nginx 1.16.1 and fails if the gate lets it through.

## Accepted risks
- `security/trivyignore.yaml`: CRITICAL findings in Spring 5.3 and Tomcat 9.0.120 of the upstream backend image (fixed only in a new OpenMRS core or base image) and in `gosu` of the mariadb image (never executed: the pod starts as uid 999). Every exception has `expired_at`; after that date CI fails again.
- checkov: CKV_K8S_11 (CPU limit), CKV_K8S_35 (secrets in env: upstream scripts read only env) and CKV_K8S_40 (uid below 10000: fixed uids of the images) are skipped.
- NetworkPolicy: egress of DB pods is open, because the operator agent calls the Kubernetes API and Garage. A precise rule needs a CiliumNetworkPolicy with `toEntities: kube-apiserver`. Frontend egress is fully denied; the backend reaches only the DB, DNS and the collector.
- The `monitoring` and `velero` namespaces are excluded from `workload-hardening`: upstream charts use tags, and node-exporter and the Velero node-agent need hostPath.
- Kyverno verifies signatures online (GHCR, Rekor, Sigstore TUF). Without internet, new pods in `medera` do not start.

## Checks
`scripts/test-supply-chain.sh`: Docker Hub is rejected, an unsigned image from our registry is rejected, a signed one is accepted.
