# ADR-0008: secrets with External Secrets and OpenBao

Status: accepted (2026-12-28).

## Options
- SOPS + age: simple, but encrypted secrets live in Git, rotation needs a commit, and the age key has to be kept somewhere.
- External Secrets Operator + OpenBao: no secrets in Git at all, rotation without a commit, access audit.

## Decision
ESO + OpenBao, a separate instance in each cluster.
- One OpenBao pod, storage on a PVC, TLS from `cluster-internal-ca`.
- Unsealing: `seal "static"` with a 32-byte key. The bootstrap script generates it once in `~/.config/medera/<env>/bao/seal.key` and passes it to the cluster as a Secret. This simulates a KMS: in a cloud it is `seal "awskms"` or similar, and the key never sits next to the data.
- The recovery key and root token stay in `~/.config/medera/<env>/bao/init.json` (mode 600). In production the root token is revoked right after setup and administrators log in with OIDC.
- Every purpose (platform, storage, medera, velero, monitoring) has its own ClusterSecretStore, ServiceAccount, OpenBao role and kv prefix, and a list of allowed namespaces.
- Consumers read the root CA from OpenBao. The source stays in a file on the Mac, because OpenBao disappears together with the cluster.

DB password rotation: write the new password to OpenBao, ESO updates the Secret, the operator changes the user, restart the backend. The backend also writes the password to `/openmrs/data/openmrs-runtime.properties`, so a volume backup contains a secret.

## Cost
OpenBao runs in the same cluster as its consumers with one replica. If the pod fails, secrets stop updating, while existing Secrets keep working. In production: raft HA with 3 nodes or a managed secret manager.
