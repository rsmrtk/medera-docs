# ADR-0009: replicas and pod hardening

Status: accepted (2026-12-28).

## Decision
- Backend: 1 replica. State is in `/openmrs/data` on an RWO PVC, and OpenMRS has no cluster mode. Port 8080, `readOnlyRootFilesystem` with emptyDir volumes for the Tomcat directories, explicit `-Xmx`. startupProbe and readiness use `/openmrs/health/started`, liveness uses `/openmrs/health/alive`.
- If the DB disappears while OpenMRS starts, OpenMRS gives up and answers 503 until it is restarted. The startup probe finds this error in `openmrs.log` and stops the container, so Kubernetes starts it again and the start script waits for the DB. Lowering the 60 min limit was rejected: it could kill a long schema migration. Checked by `make test-db-loss`.
- Frontend: HPA, PDB, topology spread across zones. Upstream nginx runs as root on port 80 and writes to `/usr/share/nginx/html`. Instead of rebuilding the image, an init container copies the static files to an emptyDir and nginx runs as non-root on 8080 with its own config.
- Gateway: replaced by Envoy Gateway (ADR-0004).

## Cost
The backend is the application's single point of failure. The same is true in a cloud: OpenMRS does not scale horizontally without shared storage and sessions.
