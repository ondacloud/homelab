# Staged Argo CD applications

The homelab root reads apps/ with recurse: false. Keep it non-recursive.
Each child uses manual sync. No credentials belong in Git. Do not apply this directory as a batch.

| Application | Namespace | Prepare before promotion |
| --- | --- | --- |
| argocd-image-updater | argocd | Controller only. Define ImageUpdater CRs after choosing images, tag rules and a separate write-back credential. Keep the GitOps reader read-only. |
| monitoring | monitoring | Check local-path, disk space and the platform label. Create grafana-admin with admin-user and admin-password. Includes Grafana, Prometheus, node-exporter and kube-state-metrics. Alertmanager disabled. Local volumes have no replica. |
| authentik | authentik | Prepare PostgreSQL and authentik-config with AUTHENTIK_SECRET_KEY, AUTHENTIK_POSTGRESQL__HOST, AUTHENTIK_POSTGRESQL__PORT, AUTHENTIK_POSTGRESQL__NAME, AUTHENTIK_POSTGRESQL__USER and AUTHENTIK_POSTGRESQL__PASSWORD. Keep the signing secret stable. Configure trusted HTTPS and OIDC separately. |
| velero | velero | Replace both REPLACE_ fields in platform/velero/values.yaml with the OCI bucket and Object Storage namespace. Create velero-oci with key cloud containing an AWS credentials file using OCI customer secret keys. Validate S3 compatibility and a test restore before enabling schedules. No PV data backup, snapshots or schedules enabled. |

## Promote one application

Run from the repository root. Check for existing installations first. Only trusted administrators should manage projects, especially the argocd target and cluster RBAC.

```bash
name=argocd-image-updater
kubectl get applications -n argocd
helm list -A
kubectl get nodes -l workload=platform
kubectl get storageclass local-path
kubectl apply -f "platform/argocd/projects/$name.yaml"
```

Provision the prerequisites above in the destination namespace. On a feature branch move only the selected file with git mv "apps/pending/$name.yaml" "apps/$name.yaml". Commit the move and any non-secret values changes, open a PR and merge after review. Wait for homelab to reconcile.

```bash
kubectl describe application "$name" -n argocd
argocd app diff "$name" --port-forward --port-forward-namespace argocd --plaintext
```

Review generated resources, CRDs, webhook permissions and target namespaces. A diff exit status of 1 indicates differences. Resolve errors before syncing.

```bash
argocd app sync "$name" --port-forward --port-forward-namespace argocd --plaintext
kubectl get applications -n argocd
```

No public routes are created. For Argo CD SSO, configure an Authentik OIDC provider and reference its client secret from Argo CD after verifying the external URL. Keep the local admin until SSO is tested.
