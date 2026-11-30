# AWS to Azure migration: multi-subscription platform for 7 environments

A reference implementation of a migration I delivered. It moved infrastructure and CI/CD from **AWS and Bitbucket to Azure and Azure DevOps** across **seven environments**, onto a hub-and-spoke, multi-subscription design with private connectivity and centralized monitoring.

This repo rebuilds the target platform in Terraform, with no client code or identifiers.

## Before: AWS source architecture

![AWS source architecture](docs/images/before-aws.jpg)

CloudFront + WAF in front of an ALB, with a web service and backend API on ECS Fargate in private subnets across 2 availability zones. MongoDB Atlas was reached over AWS PrivateLink, and builds came from Bitbucket into ECR. The same stack was repeated across 7 environments.

## After: Azure target architecture

![Azure target architecture](docs/images/target-azure.jpg)

- **One Entra tenant**, **7 workload subscriptions** and **1 shared platform subscription**.
- **Platform subscription (hub):** hub VNet, private DNS zones and Azure Container Registry, shared by all environments.
- **Workload subscriptions (spokes):** a spoke VNet peered to the hub, a Container Apps environment running the backend APIs, Key Vault, Blob Storage, and a private endpoint to MongoDB Atlas on Azure.
- **Edge:** Azure Front Door Premium + WAF, which reaches the Container Apps over Private Link and serves the frontend from Azure Static Web Apps.
- **Observability:** Application Insights and Log Analytics feed into Azure Monitor.
- **Delivery:** Azure Repos (pull requests, sprint releases) → Azure Pipelines (build + security scan) → push images to ACR and deploy Container Apps per environment.

### Service mapping

| AWS (before) | Azure (after) |
| --- | --- |
| CloudFront + AWS WAF | Front Door Premium + WAF |
| S3 static frontend | Static Web Apps |
| ALB + ECS Fargate | Container Apps (VNet-integrated, Private Link) |
| ECR | Azure Container Registry |
| Secrets Manager | Key Vault |
| S3 application storage | Blob Storage |
| CloudWatch | Application Insights + Log Analytics + Azure Monitor |
| PrivateLink to MongoDB Atlas | Private endpoint to MongoDB Atlas on Azure |
| Bitbucket + its pipelines | Azure Repos + Azure Pipelines |

## Repository layout

```
modules/
  hub-network/        # hub VNet, private DNS zones, peering
  spoke-network/      # spoke VNet, subnets, NSGs
  container-apps/     # environment + apps, managed identity, scaling rules
  front-door/         # Front Door Premium, WAF policy, Private Link origins
  key-vault/          # vault, RBAC, private endpoint
  registry/           # ACR with private endpoint
  monitoring/         # Log Analytics, Application Insights, alerts
envs/
  platform/           # shared hub subscription
  dev/ ... prod/      # one folder per workload subscription
pipelines/
  infra.yml           # terraform fmt / validate / plan, apply with approvals
  app.yml             # build once, scan, push to ACR, deploy per environment
docs/
  images/
```

## Quick start

```bash
az login
cd envs/platform && terraform init && terraform apply
cd ../dev         && terraform init && terraform apply
```

Terraform state is kept in an Azure Storage backend with locking.

## Design decisions

| Decision | Why |
| --- | --- |
| Subscription per environment | Hard isolation for access, quota and cost, with clean per-environment billing |
| Hub-and-spoke networking | Shared DNS, registry and connectivity live in one place, and spokes stay isolated |
| Container Apps instead of AKS | The ECS Fargate workloads map across directly without the cost of running a cluster |
| Private Link everywhere | APIs and the database are never exposed to the public internet |
| Build once, promote the same image | What was tested is exactly what reaches production |

## Author

Ehsan Alahi · [linkedin.com/in/ehsan-alahi-bb398b181](https://www.linkedin.com/in/ehsan-alahi-bb398b181/)
