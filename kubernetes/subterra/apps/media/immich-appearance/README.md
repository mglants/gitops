# Immich Appearance on Subterra

The API and six CPU workers run in media. The scheduler spreads workers evenly across eligible hosts. Each worker requests 500m CPU and 512Mi memory, with a 3Gi memory limit and no CPU limit. The API serves the review console through the internal HTTPS gateway. The extension has its own PostgreSQL cluster and never mounts the Immich library. The image includes NanoDet. Event scopes use OSNet-AIN x1.0 to rank cached representative crops on the API. Workers keep the base descriptor to preserve detection IDs and existing reviews.

## Activation

Provision the following fields in the 1Password item `immich-appearance` in the Subterra vault. Do not put their values in Git or Helm.

| Field | Contents |
| --- | --- |
| IMMICH_KEY | Scoped API key for the album organizer |
| OWNER_ID | UUID returned by Immich GET /api/users/me for that key |
| OIDC_CLIENT_SECRET | Confidential client secret for the Authentik application |

Grant user.read, person.read, face.read, asset.read, asset.view, asset.download and album.read. Include albumAsset.create and albumAsset.delete for confirmed publication and withdrawal. The tag picker also needs tag.read. Keep the same owner and server URL for the lifetime of the database.

The secrets Kustomization waits for both ExternalSecrets. The application depends on it and Immich. The worker receives only the Immich credentials and its database connection. Only the API mounts the OIDC client secret. Updating a shared credential triggers workload reload through Reloader.

## Check the rollout

```sh
kubectl -n flux-system get kustomization cluster-apps-immich-appearance-secrets cluster-apps-immich-appearance
kubectl -n media get externalsecret immich-appearance immich-appearance-admin
kubectl -n media get postgrescluster appearance-pgsql
kubectl -n media get deploy,svc -l app.kubernetes.io/instance=immich-appearance
kubectl -n media get helmrelease immich-appearance
kubectl -n media get httproute immich-appearance -o yaml
```

Check that both controllers are Ready, the HTTPRoute is accepted with resolved references, and the internal URL redirects to Authentik. Sign in as an authorized group member. No scope is created on installation. Only scan an authorized source album. Keep manually confirmed publication destinations private and separate from event sources.

The ServiceMonitor uses appearance-api and appearance-worker job labels. Long jobs can affect readiness. Inspect worker logs and progress before retrying. Scale workers through the HelmRelease. The API and workers share one budget of 25 Immich requests per second. Adjust the rps anchor for both roles together. Monitor appearance_budget_wait_seconds and appearance_rate_limited_total during event scans.

## Private thumbnail cache

Both roles enable 128 MiB of disposable representative JPEGs in migration 018. The seven-day expiry and detection deletion limit retention. Protect database storage and exclude review_thumbnail data from logical dumps. Keep both roles on compatible versions before running the scope-specific backfill command in a worker. The 5 GiB input cap and 12 GiB scratch limit allow two concurrent original clips plus preview space in the API.

## Updates and recovery

Change each controller’s commit tag and matching digest together after the Forgejo CPU smoke test passes. The API and workers are pinned separately to allow review-only updates without interrupting jobs. Coordinate both images for schema and model changes. The manifest currently resolves anonymously. Configure a separate read-only image pull secret if the registry requires authentication. Confirm database migration compatibility before rolling back an image.

The PostgresCluster is protected from Flux pruning and uses a separate pgBackRest path. Physical backups can contain obsolete publication requests. Before restoring, stop both roles, isolate the restored database from Immich and follow the extension recovery guide for physical snapshots. Reconcile publication intent before enabling writes. Retire the database and backups separately when decommissioning.

## Authentik

Use application slug and confidential client ID `immich-appearance`. Register the strict callback `https://appearance.ur30.dev/auth/callback` with RS256, S256 PKCE and the per-provider issuer. Include `groups` in the ID token for openid and profile. Bind the app to `immich-appearance-admins`. Every admitted user can administer the same organizer's scopes. Verify discovery, allowed and denied access, and local sign-out. Local sessions expire in one hour.

Before rollout confirm the pinned image includes migration 017 and the provider is available. Keep the prior ADMIN_PASSWORD in 1Password for rollback. To roll back authentication restore the previous ExternalSecret and API password mount, switch AUTH_MODE to basic and remove OIDC egress. Leave the extension database in place.


## Event model

On a new installation, provision the 128 MiB models claim and place the pinned OSNet-AIN x1.0 export at its root as `osnet-ain.onnx` before starting the API. Use the Appearance repository's optional model installer and verify SHA-256 `f11a8fa82c3980f13f563210ddf197346bbd8d1bd0dca364c4ad6c4e39794116`. The API mounts the claim read-only and refuses to start with a missing or unexpected model. No model bytes belong in Git. Remove EVENT_AIN_MODEL to roll back event ranking. Keep OSNET_MODEL unset on both roles. The index lives in the extension database and is deleted with its detections.
