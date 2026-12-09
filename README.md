# 🛡️ Azure Sentinel SIEM Lab

A working **Microsoft Sentinel** SIEM that monitors a live, internet-facing Azure VM. Real bots hit this server every day. This lab collects their traffic, hunts through it with **KQL**, detects the behavior with **MITRE ATT&CK**-mapped analytics rules, investigates and closes real incidents, and **automatically triages and enriches** new incidents with threat intelligence (SOAR).

> **Status:** ✅ Complete. Data collection, threat hunting, detection rules, incident response, and response automation are all live.

The monitored website comes from my [Azure Cost Guardrails](https://github.com/powerup33/azure-cost-guardrails) project: an Ubuntu VM serving a static page from an nginx Docker container, with only port 80 open.

---

## 📌 Why I built this

Within **2 minutes** of my test website going live, an internet scanner found it. In the first **6 days**, the server received **1,892 requests**, and **717 of them (38%)** were bots hunting for passwords and config files (`.env`, `/admin/config.php`, `.git`, backups).

I first found these by reading raw logs by hand. This lab does what a SOC does instead: collect the logs centrally, query them, detect the behavior automatically, and respond to each incident with a documented decision.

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
        Sentinel -->|Analytics rules| Incidents[Incidents]
        Incidents -->|Automation rule| Playbook[Logic App playbook]
    end

    Playbook -->|IP lookup| AbuseIPDB[AbuseIPDB API]
    Playbook -->|Enrichment comment| Incidents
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
| Detection | Scheduled analytics rules, entity mapping, alert grouping, MITRE ATT&CK |
| Response automation (SOAR) | Sentinel automation rules, Azure Logic Apps playbook, managed identity |
| Query language | KQL (Kusto Query Language) |
| Threat intel | AbuseIPDB (web lookups and API) |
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

**Findings:**
- **Repeat visitors:** `91.92.40.12` and `187.108.1.142` were also among the top sources in my manual review of the first week's logs.
- **Rotating addresses:** IPs from the same network (`216.180.246.x`) appeared with different last numbers on different days. That's one scanner spreading its traffic across many addresses so no single IP looks busy.
- **A scanner came back:** the heaviest source from the first week (`77.90.185.243`, 464 requests) went quiet for a day after Sentinel came online, then returned with new bursts. It later triggered two incidents (see below).

### Query 2: Secrets-hunting probes
[`02-secrets-probes.kql`](queries/02-secrets-probes.kql) finds requests for sensitive files (`.env`, `config.php`, `.git`, backups) and shows which paths each IP tried and what the server returned.

![Secrets-hunting probes](screenshots/05-hunt-secrets-probes.png)

**Findings (7 days):**

| Source IP | Probes | Server responses |
|---|---|---|
| `77.90.185.243` | 158 | 404, 400, **200** |
| `67.215.176.114` | 94 | 404 |
| `187.108.1.142` | 46 (all `/admin/config.php`) | 404 |

### Investigating the 200 response
A **200** on a secrets probe could mean a file was exposed, so I checked every one:
- All four 200s were for `/` with an attack string in the **query string** (`/?phpinfo=-1`, `/?url=.env`). A static nginx site ignores query strings and returns the homepage.
- Every 200 response was **90 bytes**, exactly the size of my homepage. A leaked `.env` or `site.zip` would be a different size.
- The requests used a **fake, outdated user agent** (Safari 5 on Windows 7, in French), the same fingerprint I saw from `185.177.72.64` in the first week. That's more evidence the two IPs run the same tool.

**Verdict:** benign. **No data was exposed.**

![Investigating the 200 responses](screenshots/09-investigate-200.png)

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
- Other defenders report this IP scanning **port 5038** (Asterisk/VoIP management). My network security group only allows port 80, so those attempts were blocked at the network edge. **Sentinel can't see them**, because this lab doesn't collect network flow logs (a cost trade-off; see below). I later added an explicit `deny-5038-asterisk` NSG rule, which also served as the test for detection rule #2.

**Verdict:** True positive, malicious scanning. **Impact: none** (all 404).

---

## 🚨 Detection rules

Both are **scheduled analytics rules** that run every hour, map entities so incidents group by attacker or account, and group repeat alerts into **one incident per entity per 24 hours** to reduce alert fatigue.

| Rule | Detects | Entities | MITRE ATT&CK |
|---|---|---|---|
| **Secrets-hunting web probes (burst)** | An IP sending a burst of requests for sensitive files in the last hour. The alert shows the IP, probe count, and server responses, so a 200 stands out right away. | IP | T1595.003 Active Scanning: Wordlist Scanning |
| **Azure firewall rule or role assignment change** | Any successful NSG security rule write/delete or new role assignment | Account, IP | T1562.007 Disable or Modify Cloud Firewall; T1098.003 Additional Cloud Roles |

![Detection rule](screenshots/08-detection-rule.png)

---

## 🧾 Incidents investigated

Every incident was assigned, verified against evidence, documented with closing notes, and closed with a classification.

| # | Incident | What happened | Classification |
|---|---|---|---|
| 1 | NSG security rule write | I added `deny-5038-asterisk` to test rule #2. Caller and source IP verified as my own account and home connection. | Benign positive (security testing) |
| 2 | Secrets probing from `77.90.185.243` | Burst of `.env`, config, and backup probes. AbuseIPDB: **100/100, 2,039 reports** in 90 days. All sensitive-file probes returned 404. | **True positive**, no impact |
| 3 | NSG security rule write | My description edit to test the automation rule. Arrived already assigned, tagged, and active. | Benign positive (security testing) |
| 4–5 | Role assignments | My own role assignments while setting up the playbook's permissions. Rule #2 caught them, which confirmed the T1098.003 logic works. | Benign positive (security testing) |
| 6 | Secrets probing from `77.90.185.243` (again) | The same scanner's third burst since Dec 1. Auto-triaged and enriched by the playbook. No impact. | **True positive**, no impact |

![Incident attack graph](screenshots/10-incident-nsg-change.png)
![Closed incident with closing notes](screenshots/11-incident-closed.png)
![Closed true-positive incident](screenshots/16-incident-2-closed.png)
![Incident queue](screenshots/17-cases-queue.png)

**Example closing notes (Incident #2):**
> **Classification:** True positive (malicious scanning, no impact).
> **Enrichment:** AbuseIPDB score 100/100, 2,039 reports in 90 days. Same tool seen from 185.177.72.64 on Nov 30 (matching paths and fake Safari user agent).
> **Impact:** None. Every probe for a sensitive file returned 404; the only 200s were the 90-byte homepage.
> **Action:** Detection and automated enrichment worked as designed. Possible next step: block known scanner IPs with an NSG rule or WAF.

---

## 🤖 Response automation (SOAR)

New incidents from my rules now **triage themselves**: trigger → enrich → act → document.

**1. Automation rule: `auto-triage-new-incidents`**
When an incident is created by either of my analytics rules, it automatically:
1. Assigns the incident to me
2. Adds the tag `auto-triaged`
3. Sets the status to Active
4. Runs the enrichment playbook

![Automation rule](screenshots/15-automation-rule-with-playbook.png)
![Auto-triaged incident](screenshots/13-auto-triaged-incident.png)

**2. Playbook: `pb-enrich-ip-abuseipdb` (Azure Logic Apps)**

| Step | What it does |
|---|---|
| Microsoft Sentinel incident (trigger) | Receives the incident and its entities |
| Entities - Get IPs | Keeps only the IP addresses |
| For each IP → HTTP | Calls the AbuseIPDB `check` API (90-day window). Secure inputs/outputs keep the API key out of run history. |
| Parse JSON | Turns the response into fields: score, reports, country, ISP, last reported |
| Add comment to incident | Writes the enrichment onto the incident, so the analyst never has to look it up by hand |

The playbook uses a **system-assigned managed identity** with the **Microsoft Sentinel Responder** role on the lab's resource group, so no passwords are stored for the Sentinel connection.

![Playbook enrichment comment on Incident #2](screenshots/14-incident-enrichment-comment.png)

**Result on Incident #2:** `77.90.185.243`, abuse score **100/100**, **2,039 reports**, ISP IIC Rail Limited (GB), last reported minutes earlier. That's the lookup I used to do manually, now done in about 2 seconds for every new incident.

---

## 🧩 Problems I hit and how I solved them

| Problem | Cause | Fix |
|---|---|---|
| Azure agent couldn't read nginx logs | Logs lived inside the Docker container | Backed up logs, recreated the container with a volume mount to a host folder |
| Defender portal: "Failed to resolve table `WebAccessLogs_CL`" | The Defender portal hadn't picked up the new custom table yet | Ran the same query in the Log Analytics workspace, which recognized it immediately |
| Activity logs weren't arriving after assigning the Azure Policy | Policy remediation hadn't run yet | Created the diagnostic setting manually. My own Activity logs later showed the policy's remediation **failing with a Conflict** because the setting already existed, so no duplicate was created. |
| Couldn't save a query in Azure | Saved queries go to a default resource group, and my **tag-enforcement Azure Policy** (from my cost-guardrails project) blocked creating it without the required tag | Saved queries as `.kql` files in this repo instead |
| KQL syntax error in a regex | In KQL, `@"..."` strings don't treat `\"` as an escape | Wrapped those patterns in single-quoted strings (`@'...'`) |
| Incidents existed but the queue looked empty | The Defender **Cases** queue has a default **Priority score 15–100** filter, which hid my low-priority lab incidents | Confirmed with `SecurityAlert` / `SecurityIncident` KQL queries, then removed the filter. In a real SOC, a default filter like this can hide real alerts. |
| "Grant playbook permissions" failed: *service principal not found* | The service principal the button uses didn't exist yet in my new tenant | Assigned the role directly in **Access control (IAM)** on the resource group |
| Test run found no IPs | I started the playbook with the Logic App's **Run** button, which sends an **empty payload**; the run's raw headers showed `Content-Length: 0` | Ran it from the incident (**Run playbook**), so Sentinel passes in the incident and its entities |
| Country, ISP, and last-reported fields missing in the designer | The designer hides fields that can be `null` from dynamic content | Used expressions such as `coalesce(body('Parse_JSON')?['data']?['isp'], 'none')`, which also handle clean IPs |
| Email notification step | Microsoft's connector can't use a personal Gmail account in a Logic App that also has an HTTP action | Skipped email; the incident comment is where analysts work. Production would notify through Teams or a work mailbox. |

---

## 💰 Cost

- Sentinel's 31-day free trial had already ended on this workspace, so ingestion is pay-as-you-go. This site's logs are **well under 1 MB a day**, so the cost is pennies a month.
- **Daily ingestion cap: 0.1 GB** on the workspace, as a hard safety limit.
- **Budget alerts** at 50%, 80%, and 100% of $10/month, plus a forecast alert, by email and SMS.
- Azure Activity log ingestion is free in Sentinel.
- The playbook runs on **Logic Apps Consumption**, billed per action: a few cents at most for this lab's incident volume. AbuseIPDB's free API tier covers the lookups.

---

## ⚖️ Trade-offs (and what I'd do in production)

| Decision in this lab | Why | Production approach |
|---|---|---|
| No network flow logs | Extra cost for a demo | Enable VNet/NSG flow logs to see blocked port scans |
| No Entra ID sign-in logs | Requires an Entra ID P1/P2 license | Collect sign-in and audit logs to detect password spraying and account compromise |
| Workspace in Central US, VM in East US | Workspace already existed | Keep the workspace in the same region as most monitored resources |
| HTTP only (port 80) | Demo site with no domain or certificate | HTTPS only, with a WAF in front |
| AbuseIPDB API key stored in the Logic App (secure inputs/outputs on) | Simplest setup for a lab | Store the key in **Azure Key Vault** and read it with the playbook's managed identity |
| Playbook enriches and documents, but doesn't block IPs | Automatic blocking can lock out real users, and scanners rotate IPs | A human approves containment; a second playbook could add high-score IPs to a watchlist or NSG deny rule after approval |
| No email or Teams notification | Personal Gmail can't be used with the HTTP action | Teams or a shared SOC mailbox |

---

## 🗺️ Roadmap

- [x] Log Analytics workspace + Microsoft Sentinel, managed in the Defender portal
- [x] Azure Activity log connected
- [x] nginx access logs collected through the Azure Monitor Agent
- [x] KQL hunting: top sources and secrets-hunting probes
- [x] Threat-intel enrichment with AbuseIPDB
- [x] Scheduled detection rules mapped to MITRE ATT&CK (T1595.003; T1562.007 / T1098.003)
- [x] End-to-end incident investigations in the Defender portal (benign and true positive)
- [x] Response automation: automation rule + AbuseIPDB enrichment playbook
- [ ] Workbook (dashboard) for probe trends
- [ ] "Low and slow" detection for scanners like `187.108.1.142` that stay under the burst threshold
- [ ] Teams notification and Key Vault for the API key

---

## 💻 Skills demonstrated

Microsoft Sentinel | Microsoft Defender portal | KQL | Threat Hunting | Detection Engineering | MITRE ATT&CK | Incident Response | SOAR | Azure Logic Apps | Automation Rules | Threat Intelligence | Log Analytics | Azure Monitor Agent | Data Collection Rules | Azure Activity Logs | Managed Identities | Docker | Linux | SOC Analysis | Cost Management
