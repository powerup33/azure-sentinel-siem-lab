# Azure Cost Guardrails 💸

> 🚧 **In progress:** Phase 1 guardrails and all three workloads are live. Phase 2 (Logic App summary + Static Web App dashboard) and a full Bicep deployment are next.

## The business problem
Most businesses don't find out they overspent on the cloud until the bill arrives. Charges are hard to trace back to a project, and cost reports list technical service names instead of anything a business owner can act on.

**Azure Cost Guardrails** shows a business where its cloud money goes, in plain categories like *Website*, *Backups* and *Monitoring*, and warns them before spending gets out of hand.

## Architecture
![Architecture diagram](docs/architecture.png)

All resources are deployed in **East US** and organized into one resource group per business category:

| Resource group | `category` tag | What runs there |
|---|---|---|
| `rg-costguard-core` | Monitoring | Cost export storage, budget, alerts |
| `rg-costguard-backup` | Backups | Versioned blob storage with lifecycle tiering |
| `rg-costguard-web` | Website | Ubuntu VM serving the site from an nginx Docker container |

## Phase 1: Guardrails ✅
| Feature | What it does for the business | Azure service |
|---|---|---|
| Budget alerts | Warns at 50%, 80% and 100% of a $10/month budget, plus a forecast alert, before the bill arrives | Cost Management Budgets |
| Required cost-category tag | Every resource group must say what it's for, so no spending goes untracked | Azure Policy (deny) |
| Tag passed down to resources | Every resource inherits its group's category automatically | Azure Policy (modify) + managed identity |
| Tag inheritance on cost data | Every charge is tied to a business category in reports | Cost Management tag inheritance |
| Daily cost export | A daily, auditable record of spending kept in the business's own storage | Cost Management Exports + Blob Storage |
| Automated cleanup | Old export files are deleted after 90 days, so storage costs stay near zero | Storage lifecycle management |
| Anomaly alerts | Flags unusual spending spikes automatically | Cost Management anomaly alerts |
| Weekly spending report | A cost summary in the owner's inbox every week | Cost analysis scheduled email |

### Proof it works
**Policy blocks a resource group without a cost category:**
![Policy deny](docs/screenshots/05-policy-deny-missing-tag.png)

**And allows it once the tag is added:**
![Policy allow](docs/screenshots/05-policy-allow-with-tag.png)

More screenshots are in [`docs/screenshots`](docs/screenshots).

## Workloads that generate real cost data ✅
A cost dashboard needs real spending to show, so I deployed small workloads in separate categories, kept under the $10/month budget.

### Backups
- Blob storage with **versioning** and **soft delete** (7 days) for blobs and containers
- Lifecycle rule scoped to `backups/`: **Cool after 30 days → Archive after 90 days → delete after 365 days**, so backup storage gets cheaper as data ages

![Backup lifecycle rule](docs/screenshots/10-backup-lifecycle.png)

### Website
- Ubuntu Server 24.04 VM (**Standard_B2ats_v2**, free-tier eligible)
- Bootstrapped with **cloud-init**: installs Docker and runs the official `nginx:alpine` container with the site files mounted **read-only**, and restarts it automatically after a reboot
- Only **port 80** open; **SSH (22) closed**; SSH key authentication only, no passwords
- Managed through **Azure Run Command** instead of SSH

![Website running](docs/screenshots/09-website-running.png)

**Real-world observation:** within about 2 minutes of going live, the nginx access logs showed a request from an automated internet scanner (`zgrab`). This confirmed the value of exposing only port 80, closing SSH, and using key-based authentication.

![Docker container running with nginx access logs](docs/screenshots/09-docker-ps.png)

## Security decisions
- Storage accounts: anonymous access disabled, TLS 1.2 minimum, secure transfer required, soft delete on
- Lifecycle rules scoped by prefix to only the files they manage (least privilege applies to automation too)
- Inherit-tag policy uses a system-assigned managed identity with only the Tag Contributor role
- Website VM: SSH key authentication only, port 22 closed, managed through Run Command; container mounts site files read-only

## Trade-offs (and what I'd change in production)
| Decision | Why | In production |
|---|---|---|
| Storage account key access left on | Some portal features break without it | Disable shared keys and use Entra ID authentication only |
| Public network access on the export storage account | Keeps Cost Management exports simple | Restrict to selected networks and trusted Azure services, or use a private endpoint |
| HTTP (80) only on the demo site | Static public page, no sensitive data, no domain for a certificate yet | HTTPS only: a domain, a TLS certificate, and HTTP redirected to HTTPS |
| Standard VM instead of Spot | The site must stay up for uptime monitoring, and free-tier hours apply to standard VMs | Spot only for interruptible work such as batch jobs |
| LRS redundancy | Demo data can be regenerated | ZRS or GRS for business-critical data |
| Built in the portal first | Learn each service before automating it | Deploy everything with Bicep (next phase) |

## Problems I hit and how I solved them
- **Billing scopes vs. governance scopes:** Azure has a billing hierarchy (billing account → billing profile) separate from the resource hierarchy (management group → subscription → resource group). I kept the project at the subscription scope for consistency with policies and future RBAC.
- **Finding the tag inheritance setting:** it was in a different place than expected, so I also added an Azure Policy that copies the tag onto each resource. Using both covers cost reports *and* the resources themselves.
- **Cost views can't group by tag before data exists:** I grouped by service at first and switched to the tag once workloads generated costs.
- **An export that never saved:** the first export didn't save, and I only found out when I went to delete it. Now I always check for the success message.

### VM deployment blocked: capacity vs. quota
Deploying the Website VM failed twice, for two different reasons:

| Attempt | What happened | Root cause | Type | Fix |
|---|---|---|---|---|
| 1. Standard_B1s | Size shown as retiring / not available, even though BS-family quota was 0 of 10 | Microsoft is retiring B-series v1 for new deployments | **Capacity / availability** | Switched to a current free-tier size (B2ats v2) |
| 2. Standard_B2ats_v2 | Preflight validation failed with `QuotaExceeded` (Basv2 limit: 0) | New subscription had 0 vCPU quota for the Basv2 and Bpsv2 families; the automatic increase was denied | **Quota** | Opened a support request for 2 Basv2 vCPUs in East US |

![Basv2 family quota at 0 vCPUs in East US](docs/screenshots/11-quota-basv2-zero.png)

**What I learned:** quota is *permission* to use vCPUs in a region; capacity is whether Azure *has* that size available. They produce different errors (`QuotaExceeded` vs. "not available" / `SkuNotAvailable`) and need different fixes. While waiting on approval, I built the Backups workload first so cost data kept accumulating.

**Resolution:** support approved the Basv2 quota increase (2 vCPUs) within two days, and the Website VM deployed successfully.

## Cost
- **Phase 1 guardrails: $0.** Cost Management, Policy, budgets and alerts are free, and export files are tiny.
- **Workloads: about $6/month expected.** The VM's compute hours are covered by the free tier; the disk and public IP are the main costs. Backup storage costs cents.
- The whole project is protected by its own **$10/month budget** with alerts.

## Roadmap
- [x] Phase 1: budgets, tagging policy, tag inheritance, daily export, anomaly alerts, weekly report
- [x] Backups workload: versioned blob storage with lifecycle tiering (Cool at 30 days, Archive at 90, delete at 365)
- [x] Website workload: Ubuntu VM (B2ats v2) serving the site from an nginx Docker container via cloud-init; HTTP only, no SSH port, managed with Run Command
- [ ] Cost analysis grouped by business category (waiting on a few days of data)
- [ ] Phase 2: weekly Logic App (managed identity) that summarizes costs by category
- [ ] Phase 2: Static Web App dashboard in plain business categories
- [ ] Custom Docker image published to Azure Container Registry
- [ ] Rebuild everything as Bicep for repeatable deployment

## Skills demonstrated
Azure Cost Management · Azure Policy · Managed identities · RBAC · Blob Storage security · Lifecycle management · Virtual machines · Quotas and capacity troubleshooting · Docker · cloud-init · Network security groups · FinOps · Governance and tagging strategy · Technical documentation
