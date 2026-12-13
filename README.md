<div align="center">

# Enterprise GitOps & Continuous Deployment Engineering

[![Argo CD](https://img.shields.io/badge/Argo_CD-Multi_Cluster_GitOps-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)](https://argo-cd.readthedocs.io/)
[![Flux CD](https://img.shields.io/badge/Flux_CD-v2_Reconciliation-5468FF?style=for-the-badge&logo=flux&logoColor=white)](https://fluxcd.io/)
[![Kustomize](https://img.shields.io/badge/Kustomize-dev_%7C_uat_%7C_preprod_%7C_prod-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kustomize.io/)
[![Argo Rollouts](https://img.shields.io/badge/Argo_Rollouts-Canary_%26_Blue--Green-00BFA5?style=for-the-badge)](https://argoproj.github.io/rollouts/)
[![Azure Key Vault](https://img.shields.io/badge/External_Secrets-Azure_Key_Vault-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://external-secrets.io/)

**Enterprise Pull-Based GitOps platform featuring Argo CD AppProjects & ApplicationSets, Flux CD v2 GitRepository/HelmRelease reconciliation, Kustomize multi-environment overlays (`dev -> uat -> preprod -> prod`), Progressive Delivery with Argo Rollouts (Canary & Blue-Green + Prometheus AnalysisTemplate), External Secrets Operator with Azure Key Vault Workload Identity, and PR-gated environment promotion.**

</div>

---

## GitOps & Progressive Delivery Architecture

```mermaid
flowchart LR
    CI["CI Pipeline (GitHub Actions / Azure DevOps)"] -->|"PR Promotion Workflow"| Git["GitOps Repo (main branch)"]
    Git -->|"Pull Sync (Self-Heal + Prune)"| Argo["Argo CD ApplicationSet"]
    Git -->|"Reconcile 1m"| Flux["Flux CD v2 Controller"]
    AKV["Azure Key Vault"] -->|"Workload Identity"| ESO["External Secrets Operator"]
    Argo -->|"dev -> uat -> preprod -> prod"| AKS["Multi-Cluster AKS"]
    AKS --> Rollouts["Argo Rollouts: Canary (10/30/60/100%) & Blue-Green"]
    Prom["Prometheus HTTP Success-Rate >= 99.5%"] -->|"AnalysisTemplate"| Rollouts
    Rollouts -->|"Auto-Abort on Breach"| Rollback["Automated Rollback to Stable ReplicaSet"]
```

---

## Repository Structure

```text
enterprise-gitops-progressive-delivery/
├── .gitignore
├── README.md
├── ci-workflows/github-actions/
│   └── gitops-pr-promotion.yml            # Automated Kustomize image tag PR promotion (copy to .github/workflows/)
├── argocd/
│   ├── install/argocd-values.yaml         # HA Argo CD Helm values & Entra ID RBAC
│   ├── projects/enterprise-appproject.yaml # Strict AppProject source/destination guardrails
│   └── applications/appset-multi-env-cluster.yaml # Matrix/List ApplicationSet across 4 envs
├── fluxcd/clusters/prod-aks/
│   ├── gitrepository.yaml                 # Flux GitRepository source
│   ├── kustomization.yaml                 # Flux Kustomization with Rollout health check
│   └── helmrelease.yaml                   # Flux HelmRelease with auto-rollback
├── apps/payments-api/
│   ├── base/                              # Rollout Canary, Blue-Green, Services, AnalysisTemplate
│   └── overlays/
│       ├── dev/kustomization.yaml
│       ├── uat/kustomization.yaml
│       ├── preprod/kustomization.yaml
│       └── prod/kustomization.yaml
├── secrets/
│   └── external-secrets-akv.yaml          # ClusterSecretStore & ExternalSecret for Azure KV
└── runbooks/
    └── gitops-operations-runbook.md       # Drift diff, git revert, Rollouts abort & ESO debug
```

---

## Quick Start

```bash
# 1. Bootstrap Argo CD AppProject & Multi-Env ApplicationSet
kubectl apply -f argocd/projects/enterprise-appproject.yaml
kubectl apply -f argocd/applications/appset-multi-env-cluster.yaml

# 2. Render Kustomize Overlay for Production Validation
kubectl kustomize apps/payments-api/overlays/prod

# 3. Monitor Progressive Canary Rollout
kubectl argo rollouts get rollout payments-api -n payments-prod --watch
```

---

## Author

**Kishan Maurya** — Senior DevSecOps & Azure Platform Engineer  
[LinkedIn](https://www.linkedin.com/in/kishan-devops) • [Email](mailto:Kishan.maurya4312@gmail.com)
