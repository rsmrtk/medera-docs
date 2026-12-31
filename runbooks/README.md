# Runbooks

Every alert links to one of these pages. In all commands `k` means `kubectl --context medera`; for staging use `medera-staging`.

```sh
k() { kubectl --context medera "$@"; }
```

| Alert | Runbook |
|---|---|
| `MederaAvailabilityBudgetBurn*` | [medera-availability.md](medera-availability.md) |
| `MederaLatencyBudgetBurn*` | [medera-latency.md](medera-latency.md) |
| `MederaSyntheticProbeMissing` | [monitoring-blind.md](monitoring-blind.md) |
| `MariaDBPhysicalBackupStale`, `DRCanaryStale`, `VeleroBackupStale` | [backup-stale.md](backup-stale.md) |
| `RestoreTestFailed` | [restore.md](restore.md) |
