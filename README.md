# Tekton resources

This repository contains the Tekton Pipelines and Triggers resources used to
run build and deployment pipelines in tenant namespaces.

## Repository layout

- `catalog/` contains the Pipelines and Tasks shared through Tekton's Cluster
  Resolver in the `tekton-catalog` namespace.
- `triggers/` contains the central EventListeners, TriggerBindings,
  TriggerTemplates, and their RBAC in the `tekton-triggers` namespace. The
  TriggerTemplates create PipelineRuns in the namespace supplied by each
  triggering event.
- `tenant-resources/` contains resources that Capsule distributes to eligible
  tenant namespaces, including the PipelineRun retention policy and build
  support resources. See its [README](tenant-resources/README.md) for details.
- `install/` contains the Tekton Pipelines, Triggers, Dashboard, Interceptor,
  and pinned Tekton Pruner installation manifests.
