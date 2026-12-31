# ADR-0015: five repositories, two clusters, two branches

Status: accepted (2026-12-31).

## Context
Medera started as one repository and one cluster. Game days, upgrades and tests hit the only environment and burned its error budget.

## Options for staging
| Option | For | Against |
|---|---|---|
| Namespace in the prod cluster | least memory | shares operators, CNI, Argo CD and nodes with prod; a broken upgrade or game day hits both |
| Separate cluster | full isolation, platform upgrades can be tested | twice the memory |

## Decision
**Two identical clusters**, `medera-staging` and `medera` (prod). Same nodes, resources, DB replica, backups, policies and SLOs. Each has its own Argo CD, OpenBao, Grafana and backup storage. Differences are limited to `medera-envs`: domain, ports, sync mode, trusted signer and alert receiver.

**Five repositories:**

| Repository | Holds | Changes when |
|---|---|---|
| `medera` | application manifests, branding, e2e test | the product changes |
| `medera-infra` | clusters, platform, monitoring, policies | the platform changes |
| `medera-envs` | what runs where | something is released |
| `medera-workflow` | CI, image mirror and signing | CI or images change |
| `medera-docs` | ADRs, runbooks, compliance | decisions or procedures change |

**Two branches** in each: `staging` and `master`. Changes go to `staging` first. `master` is only fast-forwarded, so the commit SHA stays the same.

**Promotion by SHA.** `medera-envs/<env>` pins `medera` and the policies by commit SHA. `promote.sh prod` copies the pins from staging and checks that they are on `master`, so prod runs what staging ran.

**Environment directories exist in both branches.** Merging `staging` into `master` therefore never carries staging settings into prod.

**One entry point.** Both clusters need ports 80 and 443. A small HAProxy routes by SNI without terminating TLS, so each cluster keeps its own certificate.

## Cost
- About 9 GiB of memory per cluster. The OrbStack VM limit is 40 GiB.
- A change that touches several repositories needs several pull requests in the right order.
- Both clusters share one Mac: isolation covers software failures, not hardware.
- The edge proxy is a shared point of failure.
