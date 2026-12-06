# 🛡️ Azure Sentinel SIEM Lab

A working **Microsoft Sentinel** SIEM that monitors a live, internet-facing Azure VM. Real bots hit this server every day; this lab collects their traffic, hunts through it with **KQL**, enriches findings with threat intelligence, and (next) turns the hunts into **MITRE ATT&CK**-mapped detection rules.

> **Status:** 🚧 In progress. Data collection and threat hunting are live; detection rules and incident response are next.

The monitored website comes from my [Azure Cost Guardrails](https://github.com/powerup33/azure-cost-guardrails) project: an Ubuntu VM serving a static page from an nginx Docker container, with only port 80 open.

---

## 📌 Why I built this

Within **2 minutes** of my test website going live, an internet scanner found it. In the first **6 days**, the server received **1,892 requests**, and **717 of them (38%)** were bots hunting for passwords and config files (`.env`, `/admin/config.php`, `.git`, backups).

I first found these by reading raw logs by hand. This lab does what a SOC does instead: collect the logs centrally, query them, and detect the behavior automatically.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    Bots[Internet scanners and bots] -->|HTTP :80| VM

    subgraph Azure[Azure subscription]
        subgraph VM[Ubuntu VM - East US]
            Nginx[nginx Docker container] -->|volume mount| LogFile[/opt/nginx-logs/access.log/]
            AMA[Azure Monitor Agent] -->|reads| LogFile
        end
        AMA -->|Data collection rule| LAW[(Log Analytics workspace<br/>Central US)]
        ActivityLog[Azure Activity log] -->|Diagnostic setting| LAW
        LAW --> Sentinel[Microsoft Sentinel]
    end

    Sentinel --> Defender[Microsoft Defender portal<br/>hunting, rules, incidents]
```

![Data collection rule: VM to custom log table to workspace](screenshots/00-dcr-visualizer.png)

---

## 🛠️ Technologies

| Area | Tools |
|---|---|
| SIEM | Microsoft Sentinel, Microsoft Defender portal (unified SecOps) |
| Log pipeline | Azure Monitor Agent, data collection rules (DCR), Log Analytics workspace, custom log table |
| Data sources | nginx access logs (custom text log), Azure Activity log |
| Query language | KQL (Kusto Query Language) |
| Threat intel | AbuseIPDB |
| Workload | Ubuntu 24.04 VM, Docker, nginx |
| Cost control | Azure budget alerts (email + SMS), workspace daily ingestion cap |

---

## 📥 Data sources

### 1. nginx access logs → `WebAccessLogs_CL`
- nginx originally logged inside Docker, where the Azure agent couldn't read the logs and **recreating the container would erase them.**
- I backed up 6 days of logs, then recreated the container with a **volume mount** (`-v /opt/nginx-logs:/var/log/nginx`) so logs are written to a file on the VM.
- A **data collection rule** with a *Custom Text Logs* source sends each line to a custom table, `WebAccessLogs_CL`, which I created with the Azure REST API.

![Agent heartbeat from the VM](screenshots/01-ama-heartbeat.png)
![nginx log lines arriving in Sentinel, including an /admin/config.php probe](screenshots/02-web-access-logs.png)

### 2. Azure Activity log → `AzureActivity`
- A subscription **diagnostic setting** sends the Activity log (who created, changed, or deleted what) to the workspace.
- Test: I tagged a resource group and confirmed the `TAGS/WRITE` event arrived in Sentinel.

![Diagnostic setting sending the Activity log to the workspace](screenshots/00-activity-diagnostic-setting.png)
![Azure Activity events in Sentinel](screenshots/03-azure-activity.png)

---

## 🔎 Threat hunting with KQL

All queries are in [`queries/`](queries).

### Query 1: Who is hitting the server?
[`01-top-ips.kql`](queries/01-top-ips.kql) pulls the client IP from each log line, excludes my own visits (using a `let` variable, so my home IP isn't stored in the query), and ranks the busiest sources.

![Top IPs](screenshots/04-hunt-top-ips.png)

**Findings (first 24 hours in Sentinel):**
- **Repeat visitors:** `91.92.40.12` (23 requests) and `187.108.1.142` (20) were also among the top sources in my manual review of the first week's logs.
- **Rotating addresses:** IPs from the same network (`216.180.246.x`) appeared with different last numbers on different days. That's one scanner spreading its traffic across many addresses so no single IP looks busy.
- **A scanner went quiet:** the heaviest source from the first week (`77.90.185.243`, 464 requests) disappeared after Sentinel came online, suggesting that scanning moved to new IPs.

### Query 2: Secrets-hunting probes
[`02-secrets-probes.kql`](queries/02-secrets-probes.kql) finds requests for sensitive files and shows which paths each IP tried and what the server returned.

![Secrets-hunting probes](screenshots/05-hunt-secrets-probes.png)

**Finding:** `187.108.1.142` requested `/admin/config.php` **19 times**. **Every probe returned 404**, so no file was exposed.

---

## 🌐 Threat intelligence: 187.108.1.142

| | |
|---|---|
| AbuseIPDB confidence | **100% (Critical)** |
| Reports | **3,991** from 475 distinct reporters |
| Active since | May 24, 2026, and still active (reported within the last hour) |
| Network | Fixed-line ISP, São Paulo, Brazil |
| Top categories | Port Scan, Web App Attack, Hacking, Bad Web Bot, Brute-Force |

![AbuseIPDB summary](screenshots/06-abuseipdb-187-108-1-142.png)
![AbuseIPDB report history](screenshots/07-abuseipdb-history.png)

**Analysis:**
- A residential/business ISP address usually means a **compromised device in a botnet**, not the attacker's own machine. Blocking the IP helps briefly, but botnets rotate IPs, so detections should target **behavior** (repeated probes), not a fixed IP list.
- Other defenders report this IP scanning **port 5038** (Asterisk/VoIP management). My network security group only allows port 80, so those attempts were blocked at the network edge. **Sentinel can't see them**, because this lab doesn't collect network flow logs (a cost trade-off; see below).

**Verdict:** True positive, malicious scanning. **Impact: none** (all 404). **Action:** monitor; optional block at the NSG.

---

## 🧩 Problems I hit and how I solved them

| Problem | Cause | Fix |
|---|---|---|
| Azure agent couldn't read nginx logs | Logs lived inside the Docker container | Backed up logs, recreated the container with a volume mount to a host folder |
| Defender portal: "Failed to resolve table `WebAccessLogs_CL`" | The Defender portal hadn't picked up the new custom table yet | Ran the same query in the Log Analytics workspace, which recognized it immediately |
| Activity logs weren't arriving after assigning the Azure Policy | Policy remediation hadn't run yet | Created the diagnostic setting manually. My own Activity logs later showed the policy's remediation **failing with a Conflict** because the setting already existed, so no duplicate was created. |
| Couldn't save a query in Azure | Saved queries go to a default resource group, and my **tag-enforcement Azure Policy** (from my cost-guardrails project) blocked creating it without the required tag | Saved queries as `.kql` files in this repo instead |
| KQL syntax error in a regex | In KQL, `@"..."` strings don't treat `\"` as an escape | Wrapped those patterns in single-quoted strings (`@'...'`) |

---

## 💰 Cost

- Sentinel's 31-day free trial had already ended on this workspace, so ingestion is pay-as-you-go. This site's logs are **well under 1 MB a day**, so the cost is pennies a month.
- **Daily ingestion cap: 0.1 GB** on the workspace, as a hard safety limit.
- **Budget alerts** at 50%, 80%, and 100% of $10/month, plus a forecast alert, by email and SMS.
- Azure Activity log ingestion is free in Sentinel.

---

## ⚖️ Trade-offs (and what I'd do in production)

| Decision in this lab | Why | Production approach |
|---|---|---|
| No network flow logs | Extra cost for a demo | Enable VNet/NSG flow logs to see blocked port scans |
| No Entra ID sign-in logs | Requires an Entra ID P1/P2 license | Collect sign-in and audit logs to detect password spraying and account compromise |
| Workspace in Central US, VM in East US | Workspace already existed | Keep the workspace in the same region as most monitored resources |
| HTTP only (port 80) | Demo site with no domain or certificate | HTTPS only, with a WAF in front |

---

## 🗺️ Roadmap

- [x] Log Analytics workspace + Microsoft Sentinel, managed in the Defender portal
- [x] Azure Activity log connected
- [x] nginx access logs collected through the Azure Monitor Agent
- [x] KQL hunting: top sources and secrets-hunting probes
- [x] Threat-intel enrichment with AbuseIPDB
- [ ] Scheduled detection rules mapped to MITRE ATT&CK (T1595.003 Wordlist Scanning; T1562.007 / T1098 for network-rule and role changes)
- [ ] End-to-end incident investigation in the Defender portal
- [ ] Workbook (dashboard) for probe trends

---

## 💻 Skills demonstrated

Microsoft Sentinel | Microsoft Defender portal | KQL | Threat Hunting | Threat Intelligence | Log Analytics | Azure Monitor Agent | Data Collection Rules | Azure Activity Logs | Docker | Linux | MITRE ATT&CK | SOC Analysis | Cost Management
