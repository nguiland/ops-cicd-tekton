# Tenant resources for PipelineRuns

These manifests define resources Capsule copies from
`tekton-tenant-resources` into eligible tenant namespaces where PipelineRuns
run. Capsule replicates the PipelineRun service accounts and RoleBindings and
the cache-cleanup CronJob. The `GlobalTenantResource` in the Flux repository
also creates a Tekton Pruner namespace ConfigMap for those tenants. It retains
completed PipelineRuns and TaskRuns for one hour. Tekton Pruner is installed
cluster-wide from `install/pruner` and only prunes namespaces that receive
this ConfigMap.
The referenced ClusterRoles are cluster-scoped and remain defined under
`triggers/rbac`.

The Maven and Node cache PVCs are declared as `rawItems` by the
`GlobalTenantResource` in the Flux repository. Capsule creates a fresh claim in
each tenant namespace so each claim receives its own PersistentVolume; do not
replicate a bound source PVC across tenants.

## Cache lifecycle

These PVCs are mounted by name in PipelineRuns, so they remain after a task or
PipelineRun finishes. Later runs in the same tenant namespace can reuse the
same cache. The Maven local repository keeps downloaded artifacts. The Node
pipeline keeps each package's `node_modules` directory and clears other files
from that package's cache directory after a build. The weekly cleanup CronJob
deletes files that have not been modified in over 30 days, so older cache
entries may need to be downloaded again. Each tenant has its own claims and
does not share these caches with other tenants.

TriggerTemplates reference these Secrets in each PipelineRun namespace. This
repository does not create them, so the required Secrets must already exist
there:

- `forgejo-docker-config` for container and chart registry authentication
- `ssh-credentials` for Git access
- `maven-settings` for Maven builds

Keep these names in sync with the Secret references in the TriggerTemplates.
