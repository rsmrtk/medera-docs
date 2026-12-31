# ADR-0011: admission policies with Kyverno ValidatingPolicy

Status: accepted (2026-12-28).

## Options
- Gatekeeper (Rego): powerful, but a separate policy language and one more engine.
- Kyverno ClusterPolicy (the old YAML format): being replaced by the CEL format in Kyverno 1.20.
- Kyverno ValidatingPolicy (CEL, `policies.kyverno.io/v1`): the same language as built-in ValidatingAdmissionPolicy, plus autogen for controllers and image signature checks in one engine.

## Decision
Kyverno 1.20 with the `workload-hardening` policy in Deny mode:
- images only by digest `@sha256:`, which also rules out `latest`;
- `requests.cpu`, `requests.memory` and `limits.memory` are mandatory. A CPU limit is not required on purpose: it causes throttling and does not protect from neighbours better than requests do;
- `runAsNonRoot`, `readOnlyRootFilesystem`, `capabilities.drop: [ALL]`. PSA restricted already checks non-root and drop ALL; this is the second barrier.

The policy covers every namespace except system and platform ones, so a new namespace is covered automatically. Image signatures are described in ADR-0012. The policies live in `medera-infra`; `medera-envs` pins their version per environment.

`scripts/test-policy.sh` checks that a correct pod is accepted and every violation is rejected.

## Cost
- Platform charts use images by tag, so their namespaces are excluded.
- One admission controller replica: if it fails, the webhook with failurePolicy Fail blocks new pods in the covered namespaces. Production needs 3 replicas and a PDB.
