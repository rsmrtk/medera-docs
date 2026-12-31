# ADR-0017: Writable /tmp for the PITR job

Status: accepted, 2026-12-31

## Context

The restore test on staging failed twice in the same way: `ERROR 1575: Decoding of base64 string failed` during binlog replay. Retries then failed with `Table 'liquibasechangelog' already exists`, because the replay had already been applied in part.

mariadb-operator starts the PITR job with the security context of the database, which has a read-only root filesystem, but without the `/tmp` volume. `mariadb-binlog` writes large row events to a temporary file. If it cannot, it prints a warning, cuts the event short and exits with code 0. The event that broke was a 139 KB form definition. The binlog itself was intact: archived files matched the source byte for byte, and the same replay with a writable `/tmp` passed.

## Options

| Option | Assessment |
|---|---|
| Kyverno `MutatingPolicy` adds an `emptyDir` at `/tmp` to PITR pods | One small policy, delivered through Git, does not weaken the pod |
| Disable the read-only root filesystem for the database | Weakens every database pod and breaks our own admission policy |
| `VOLUME /tmp` in our MariaDB image | Hidden behaviour of the runtime, needs our own build of the image |
| Full backup right after the first start | Replays less history, but any later large event breaks the restore again |

## Decision

A Kyverno `MutatingPolicy` for pods of jobs named `*-pitr`, with `failurePolicy: Fail`. `make test` checks that the pod gets `/tmp`; the weekly restore test checks the whole path.

## Cost

The restore depends on Kyverno. In a cluster without this policy, a restore with large events fails. Remove the policy when the operator mounts `/tmp` itself.
