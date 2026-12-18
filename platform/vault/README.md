# Vault on K3s

Run from the repository root. Apply individual files in order. Do not apply the entire directory.
This is a fresh single-node deployment. Stop if Vault or VSO already exists. Check the current context, platform node, local storage and cert-manager first.

```bash
kubectl config current-context
kubectl get nodes -l workload=platform
kubectl get sc local-path
kubectl get ns
kubectl apply -f platform/vault/prerequisites.yaml
kubectl wait -n vault --for=condition=Ready certificate/vault-server --timeout=180s
```

Apply platform/argocd/root-app.yaml after the certificate is ready. The homelab root app discovers both applications. Check for sync errors. Vault stays unready until initialized and unsealed.

```bash
kubectl get applications -n argocd
kubectl get pods,pvc -n vault
kubectl get pods -n vault-secrets-operator
kubectl exec -n vault vault-0 -- vault status
```

Only if Initialized is false, initialize ONCE in a private terminal. Save the three shares separately and the root token in a secure password manager. Never paste them in chat, logs, Git or shell arguments. Enter two distinct shares interactively.

```bash
kubectl exec -it -n vault vault-0 -- vault operator init -key-shares=3 -key-threshold=2
kubectl exec -it -n vault vault-0 -- vault operator unseal
kubectl exec -it -n vault vault-0 -- vault operator unseal
kubectl exec -it -n vault vault-0 -- sh
```

Inside the pod, authenticate interactively without saving the token. Run once on a new Vault. Stop on errors.

```sh
export VAULT_TOKEN="$(vault login -no-store -token-only)"
vault secrets enable -path=secret kv-v2
vault auth enable kubernetes
vault write auth/kubernetes/config kubernetes_host=https://kubernetes.default.svc:443
vault policy write vault-check - <<'HCL'
path "secret/data/gitops-check" {
  capabilities = ["read"]
}
HCL
vault write auth/kubernetes/role/vault-check bound_service_account_names=vault-check bound_service_account_namespaces=vault-check audience=vault policies=vault-check ttl=15m
vault kv put secret/gitops-check marker=sync-ok
unset VAULT_TOKEN
exit
```

Back on the control plane, copy only the public CA certificate. Wait for VSO before applying the check.

```bash
CA=$(kubectl get secret vault-ca -n vault -o jsonpath='{.data.tls\.crt}') && test -n "$CA" && printf '{"apiVersion":"v1","kind":"Secret","metadata":{"name":"vault-ca-public","namespace":"vault-check"},"data":{"ca.crt":"%s"}}\n' "$CA" | kubectl apply -f -
kubectl apply -f platform/vault/check.yaml
kubectl wait -n vault-check --for=create secret/vault-check --timeout=180s
kubectl get secret vault-check -n vault-check -o jsonpath='{.data.marker}' | base64 -d
echo
```

Expect sync-ok. On failure inspect kubectl describe vaultstaticsecret check -n vault-check.
After a pod restart repeat only the two unseal commands. This local-path volume has no redundancy or enforced disk quota. Back up the data before storing real credentials. Plan CA distribution before CA renewal and reload Vault TLS after leaf renewal. Configure a limited admin login and revoke the initial root token before routine operation.
