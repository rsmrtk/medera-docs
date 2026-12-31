# ADR-0007: S3 storage for backups

Status: accepted (2026-12-28), Garage.

## Options
- MinIO: rejected by the owner (the community edition was cut down and images are no longer published).
- Garage 2.6.0: light, SigV4, SSE-C. No Object Lock, no versioning, no built-in TLS.
- SeaweedFS: fallback.

## Decision
Garage, one node per cluster, `replication_factor = 1`.
- S3 listens only on `127.0.0.1` inside the pod; an nginx TLS proxy on 3443 with a certificate from `cluster-internal-ca` is the only way in. Clients refuse SSE-C without TLS.
- The admin API needs a token from OpenBao. `scripts/garage-bootstrap.sh` creates the layout, buckets and keys through the API. S3 keys go to OpenBao and reach consumers through ESO.
- Buckets: `medera-db` (prefixes `physical/` and `binlog/`, SSE-C) and `velero` (a Kopia repository encrypted with a password from OpenBao).
- Velero with the AWS plugin and Kopia backs up the `/openmrs/data` volume. Its namespace has PSA `privileged` and is excluded from Kyverno, because the node-agent reads volumes through hostPath as root.

## Cost
- Without Object Lock a backup can be deleted with the same credentials. There are no immutable backups locally. Known gap. In a cloud: S3 with Object Lock in a separate account.
- The storage is on the same disk as the cluster and disappears with `make down`. It simulates separate storage.
- Garage is not ready before the first layout (`/health` returns 503), so the bootstrap waits for Running, not Ready.
