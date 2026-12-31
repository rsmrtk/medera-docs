# Runbook: backups are stale (MariaDBPhysicalBackupStale, DRCanaryStale, VeleroBackupStale)

`k` is defined in [README.md](README.md).

## Full MariaDB backup (PhysicalBackup, every 6 h)
```sh
k -n medera get physicalbackup medera-db -o yaml | grep -A10 status
k -n medera get jobs --sort-by=.metadata.creationTimestamp | grep medera-db | tail -3
k -n medera get events | grep -iE 'backup|denied' | tail
```
- Rejected by Kyverno: the job does not match the policy (ADR-0011). The operator treats the immediate backup as done; the next one runs on schedule.
- S3 error: check Garage (`k -n garage get pods`, `k -n garage logs garage-0 -c garage`) and the keys in OpenBao `medera/s3-backup`.
- Unscheduled backup: delete the resource and sync the Medera application in Argo CD. `immediate: true` starts it.

## DR canary (every 5 min)
```sh
k -n medera get cronjob dr-canary
k -n medera get jobs | grep dr-canary | tail -3
k -n medera logs job/<latest>
```
Without the canary the binlog is not closed under low traffic, and RPO grows to hours (ADR-0006).

## Velero (daily at 02:30)
```sh
k -n velero get backups.velero.io --sort-by=.metadata.creationTimestamp | tail -3
k -n velero get backupstoragelocation default
k -n velero logs deploy/velero | grep -i error | tail
```
Manual run:
```sh
k -n velero create -f - <<'Y'
apiVersion: velero.io/v1
kind: Backup
metadata: { generateName: medera-data-manual-, namespace: velero }
spec:
  includedNamespaces: [medera]
  excludedResources: [secrets]
Y
```
