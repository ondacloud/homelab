# OndaCloud Homelab

GitOps repository for OndaCloud Kubernetes infrastructure.

| Directory | Purpose |
| --- | --- |
| apps/ | Child Argo CD Applications watched by homelab on main |
| platform/ | Argo CD projects, root application and Vault prerequisites |
| observability/ | Monitoring and logging configuration |
| workloads/ | Workload manifests, including the GitOps check |

## Apply from the repository root

The Argo CD repository connection, cert-manager, local-path storage and a node labeled workload=platform are prerequisites.

```bash
kubectl apply -f platform/argocd/project.yaml
kubectl apply -f platform/vault/prerequisites.yaml
kubectl wait -n vault --for=condition=Ready certificate/vault-server --timeout=180s
kubectl apply -f platform/argocd/root-app.yaml
kubectl get applications -n argocd
```

For an existing cluster, reapply the root application to switch its source to apps/. See [Vault setup](platform/vault/README.md) before initializing Vault.
