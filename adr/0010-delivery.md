# ADR-0010: pull-based delivery with Argo CD

Status: accepted (2026-12-28), updated for two environments (2026-12-31, ADR-0015).

## Decision
GitHub Actions have no cluster credentials and never connect to a cluster. CI checks manifests, then mirrors and signs images. Argo CD inside each cluster reads the public `medera-envs` repository.

- Staging: automatic sync, prune and self-heal.
- Prod: manual sync. Prune is off for state (DB, PVC).
- Rollback: `git revert`, then check that the Argo CD revision equals the SHA of the revert commit.

Limits:
- `scripts/platform-up.sh` installs Argo CD with Helm. Argo CD does not manage itself, so a failed sync cannot disable it.
- `admin` is disabled. Login uses the local `ops` account with a password from OpenBao. This simulates SSO: in production it is OIDC, and `ops` is removed.
- The `default` project is closed. `bootstrap` may only create Applications from `medera-envs`. `platform` may only create Kyverno policies. `medera` may only create the listed kinds in the `medera` namespace.
- AppProjects are applied by the script, so an application cannot widen its own limits with a commit.

## Cost
- A change reaches the cluster after the Argo CD polling delay. A webhook would need a tunnel to the local cluster.
- The Argo CD controller has the cluster rights from the chart. Narrowing them is a known gap.
