# Escape PostgreSQL 16 to 18 staged migration

This is a two-stage logical migration. It preserves the original PostgreSQL 16 StatefulSet and PVC as a recovery source. Never change the PostgreSQL image on the existing data directory.

## Preconditions

- Confirm `escape` and `root-app` are Synced/Healthy at the same recorded Argo revision, source database and application Pods are ready, and the encrypted backup and restore test are current.
- Confirm the official PG18 image digest in `values.yaml` against upstream release notes. The current candidate is PostgreSQL 18.7.
- Rehearse database restore and Escape login/read/write checks against the isolated PG18 copy. Confirm the source has no custom roles beyond `postgres`; the migration stream copies database objects, not global roles. If that changes, extend and rehearse the migration before enabling it.
- The Escape chart has a NetworkPolicy. The optional migration Pod uses a separate label and a dedicated policy that permits only the two PostgreSQL endpoints and the verified CoreDNS Pods on DNS ports; the database policy grants this exact Pod ingress on PostgreSQL only during the copy stage.

## Stage 1: provision and copy

1. In a reviewed Git change set `postgresql18.enabled: true`; leave `migrationJob.enabled: false` and keep `backend.databaseHost: escape-postgresql`. This creates a separate `escape-postgresql18` Service, StatefulSet and `pgdata18-escape-postgresql18-0` claim. Do not alter the existing PG16 StatefulSet/PVC.
2. Wait until PG18 and its claim are Ready/Bound. Verify the image ID is the manifest for the pinned OCI digest.
3. For the cutover copy window, set `backend.replicas: 0` and `postgresql18.migrationJob.enabled: true` in the same reviewed values change. Helm refuses to render the migration Job unless replicas are zero. The backend Deployment receives sync wave -1; the candidate database and its restricted NetworkPolicy are wave 0 and the copy Job is wave 1, so Argo waits for the write boundary and target readiness first.
4. The wave-3 Escape seed hook is suppressed during the copy window so it cannot write to PG16 after the snapshot. Confirm all backend replicas have terminated and Argo reports the candidate database healthy before allowing the copy Job to run. The Job first refuses to run if the target database already contains user tables, views, materialized views, or sequences. It uses `pg_dump` 18 against the PG16 server and streams the custom-format archive directly to `pg_restore` 18; `pipefail` makes either side's failure fail the Job. It writes no plaintext dump file. If the Job fails after a partial restore, do not rerun it against that database: preserve the failure evidence and partial PG18 claim, keep backend stopped until the failure is assessed, and route the app back to the untouched PG16 source only if no PG18 writes were accepted. A retry requires a separately named clean PG18 target and an updated recorded scope; do not delete the existing candidate claim as part of automatic recovery. Inspect only Job completion and sanitized events/logs.
5. Validate the copied database on PG18 and the existing backend image against the candidate database before proceeding. Keep the backend stopped until this passes.

## Stage 2: switch and accept

1. In a separate reviewed Git change set disable `postgresql18.migrationJob.enabled`, set `backend.databaseHost: escape-postgresql18`, and restore `backend.replicas: 1`. Keep `postgresql18.enabled: true` and preserve the PG16 resources.
2. The seed hook uses backend.databaseHost and is wave 1; the backend Deployment is wave 2 for this candidate-host stage, so its idempotent demo-data refresh completes before API traffic resumes. Wait for Argo sync/health and verify the backend image identity, PG18 server version, health endpoint, login, reads and a disposable write with rollback. Record exact Git revision and Pod image IDs.
3. Keep the original PG16 StatefulSet/PVC untouched for the agreed retention window. Do not re-point a backend that has accepted new writes to stale PG16 data. If a post-switch issue occurs, first preserve the PG18 claim and take an encrypted PG18 backup; recover the PG18 service or establish a tested data-reconciliation path before routing writes elsewhere.

## Recovery and cleanup

Before the backend is switched, abort by disabling the migration Job and candidate PG18 resource while keeping the original PG16 claim intact. Do not delete or overwrite `pgdata-escape-postgresql-0` or its PV. After the backend is switched, preserve both database claims. A simple chart rollback to PG16 is safe only before any PG18 writes have been accepted; after that, a rollback must include reconciliation of the newer data and a validated recovery sequence. Never infer that changing the image tag or reverting Git alone restores database compatibility.

The temporary rehearsal claim and Pod `luc25-pg18-rehearsal` are separate from these production names and may be removed only after recording restore evidence and verifying their exact ownership.
