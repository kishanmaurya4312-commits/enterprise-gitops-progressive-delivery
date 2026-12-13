# GitOps Production Operations, Drift & Rollback Runbook

## 1. Configuration Drift Detection & Self-Heal Verification
- Check Argo CD application sync state:
  ```bash
  argocd app list
  argocd app diff payments-api-prod
  argocd app sync payments-api-prod
  ```
- Check Flux CD reconciliation:
  ```bash
  flux get kustomizations --all-namespaces
  flux reconcile kustomization payments-api-prod --with-source
  ```

## 2. Instant GitOps Rollback & Version Recovery
- **Git-level rollback (Audit-compliant):**
  ```bash
  git revert <bad-commit-sha> --no-edit
  git push origin main
  ```
- **Argo Rollouts immediate abort & rollback:**
  ```bash
  kubectl argo rollouts abort payments-api -n payments-prod
  kubectl argo rollouts undo payments-api -n payments-prod
  kubectl argo rollouts get rollout payments-api -n payments-prod --watch
  ```

## 3. External Secrets Operator (Azure Key Vault) Sync Failure
```bash
kubectl describe externalsecret payments-db-credentials -n payments-prod
kubectl logs -n external-secrets deploy/external-secrets --tail=100
```
Verify the AKS OIDC issuer matches the Federated Identity Credential on the `external-secrets-sa` Managed Identity.
