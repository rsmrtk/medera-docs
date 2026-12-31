# Runbook: restore from backup (RestoreTestFailed, data loss)

`k` is defined in [README.md](README.md). Before deleting anything, save the state: `k -n medera get all,pvc,mariadb -o yaml > /tmp/state.yaml`.

## The restore test failed
```sh
k -n medera logs job/<restore-test-...>
make backup-test ENV=prod
```
The log shows the failed step: no `lastRecoverableTime` (binlog archiving does not work), the restore did not reach `BinlogsReplayed`, or row counts differ. Any of these means the backup cannot be trusted right now.

## Restore the DB to a point in time (PITR)
1. Choose a time before the incident (UTC), not later than `lastRecoverableTime`:
   `k -n medera get pointintimerecovery medera-db -o jsonpath='{.status.lastRecoverableTime}'`.
2. Stop writes: `k -n medera scale deploy/backend --replicas=0`.
3. Create a new instance with PITR, as in `deploy/components/dr/restore-test.sh` of `medera`: `bootstrapFrom.pointInTimeRecoveryRef` and `targetRecoveryTime`, replication on, 2 replicas. Wait for `BinlogsReplayed`, not only for `Ready`. If the PITR job fails with `Decoding of base64 string failed`, check that its pod has `/tmp`: `k get mutatingpolicy pitr-restore-tmp` ([ADR-0017](../adr/0017-pitr-restore-tmp.md)).
4. Compare `SELECT COUNT(*) FROM openmrs.patient` and the latest records with what you expect.
5. Point the backend at the new instance (`OMRS_DB_HOSTNAME` = `<new>-primary`) through a pull request. Do not delete the old instance until the result is verified.
6. `k -n medera scale deploy/backend --replicas=1`, then `make test-app ENV=prod`.

On staging, self-heal reverts manual scaling. Turn off automatic sync of `medera-staging` in Argo CD first and turn it on again afterwards.

## Restore the /openmrs/data volume (Velero)
Delete the PVC only if the volume is lost or damaged.
```sh
k -n velero get backups.velero.io
k -n medera delete deploy backend
k -n medera delete pvc medera-data
k -n velero create -f - <<'Y'
apiVersion: velero.io/v1
kind: Restore
metadata: { generateName: medera-data-, namespace: velero }
spec:
  backupName: <backup name>
  includedResources: [deployments, replicasets, pods, persistentvolumeclaims, persistentvolumes]
Y
```
Velero restores the volume data with the backend pod. After `Completed`, sync the application in Argo CD and run `make test-app ENV=prod`. `make dr-drill` performs the same steps and measures RTO and RPO.
