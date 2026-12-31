# ADR-0006: MariaDB with mariadb-operator

Status: accepted (2026-12-28).

## Facts
- Upstream uses MariaDB 10.11, `utf8mb4` / `utf8mb4_general_ci`, driver `com.mysql.jdbc.Driver`, and does not set `useSSL`.
- OpenMRS core 2.8.10 schema: 121 of 123 tables have a primary key (not `concept_name_tag_map` and `concept_proposal_tag_map`). No MyISAM. Liquibase calls `UUID()` 62 times.
- mariadb-operator 26.10.2: PITR (binlog archiving by the agent and replay) works only in the asynchronous replication topology, both for the source and for the restored instance. Replication needs at least 2 replicas. PITR needs MariaDB 10.8+.

## Options
- Galera: tables without a primary key and multi-master writes. Rejected.
- One instance with backups and PITR: impossible with this operator. Rejected.
- Asynchronous primary + 1 replica, `binlog_format=ROW`, PITR. Accepted.

## Decision
- `MariaDB medera-db`: 2 replicas, `autoFailover`, anti-affinity, PDB `maxUnavailable: 1`, `binlog_format=ROW`.
- TLS is mandatory (`tls.required`), with certificates from `cluster-internal-ca` through cert-manager.
- Users: `openmrs` (ALL on `openmrs.*` only), `monitoring` (PROCESS, REPLICATION CLIENT, SELECT), `canary` (CREATE/INSERT/SELECT on `dr_canary.*` and RELOAD for `FLUSH BINARY LOGS`). Passwords come from OpenBao through ESO; the `k8s.mariadb.com/watch` label on the Secret enables rotation.
- Backups: `PhysicalBackup` (mariadb-backup) every 6 h, kept for 7 days; `PointInTimeRecovery` archives the binlog. Both go to Garage over TLS with SSE-C.
- The `dr-canary` job writes a row and closes the binlog every 5 min. The agent archives only closed files (a cycle of about 10 min), and under low traffic a file would stay open for hours before reaching `max_binlog_size` (1 GB).
- The `restore-test` job (weekly and `make backup-test`) restores with PITR into an empty instance, compares the canary and `openmrs.patient` with the source, measures RTO and RPO, and cleans up.
- DB pods, the init container, the operator agent and backup jobs pass the Kyverno policy.

## Measured
On the predecessor of these clusters, with an empty DB: a full backup took 7 s; a PITR restore up to `BinlogsReplayed` had an RTO of 56 s and an RPO of 467 s. After forced deletion of the primary pod the DB accepted writes again in 19 s.

The RPO target with the canary is 15 min (5 min rotation plus the archiving cycle).

## Cost
- Double DB resources; the replica serves only failover, OpenMRS talks to the primary.
- mariadb-backup runs as the operator's root user. A separate backup user does not exist. Known gap.
- The restore test has `pods/exec` on the DB pods (limited by resourceNames) and creates a temporary 2-replica instance.
- `Ready` on a restored instance turns True before the binlog is replayed. Completion means `BinlogsReplayed`.
- Asynchronous replication can lose the last confirmed writes on failover. No HA guarantee is claimed.
