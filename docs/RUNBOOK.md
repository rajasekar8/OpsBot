# OpsBot runbook: set up, use and benefit from every feature

This is the complete hands-on guide for OpsBot 1.1.47. For each feature it says **what it is**, **how to set it up**, **how to use it** and **what you gain**. The shorter [Guide](GUIDE.md) gives the day-to-day flow; [FEATURES.md](../FEATURES.md) lists everything in one table.

**How to find a page.** Every page named here is in the menu on the left. If you do not see it, type its name into **Find a page** at the top of the menu, or switch on **Show all pages** at the bottom of the menu (the Simple view hides pages you have not used).

**Who may do what.** On your own PC you are the admin. On a shared OpsBot (section 12) every action is checked against a role:

| Role | Can |
|---|---|
| Viewer | See every page, ask the assistant, export. |
| Operator | Also acknowledge alerts, add notes, run runbooks and plugins, ask A2A agents, decide proposals. |
| Admin | Also connect tools, set up the AI, write runbooks, approve scripts and plugins, add MCP servers and A2A agents, start crypto scans, manage accounts. |

**Rules that hold everywhere**
- Reading is free; every change in a real system waits for a person's click, or for an admin's approval given in advance for that exact case.
- The AI and all MCP tools only read.
- "Could not check" is never shown as "everything is fine".
- Logins and keys are encrypted by Windows for your user on this PC; every action is written to History.

Contents
1. [Install and first start](#1-install-and-first-start)
2. [Connect your tools](#2-connect-your-tools)
3. [Connect an AI](#3-connect-an-ai)
4. [Watch: overview, alerts, dashboards, wall](#4-watch-overview-alerts-dashboards-wall)
5. [Investigate](#5-investigate)
6. [The AI Employee](#6-the-ai-employee)
7. [Automation: runbooks, plans, workflows, maintenance](#7-automation-runbooks-plans-workflows-maintenance)
8. [Reach other tools: MCP, A2A, plugins, ServiceNow tickets](#8-reach-other-tools-mcp-a2a-plugins-servicenow-tickets)
9. [Security posture and post-quantum readiness](#9-security-posture-and-post-quantum-readiness)
10. [AI you can check: trust, evaluations, Mission Control](#10-ai-you-can-check-trust-evaluations-mission-control)
11. [Mail, Teams and sending events out](#11-mail-teams-and-sending-events-out)
12. [One OpsBot for the team (IIS, accounts, passkeys)](#12-one-opsbot-for-the-team-iis-accounts-passkeys)
13. [Safety, data and what leaves your network](#13-safety-data-and-what-leaves-your-network)
14. [When something goes wrong](#14-when-something-goes-wrong)
15. [Benefits by role](#15-benefits-by-role)

---

## 1. Install and first start

**Set up**
1. Download `opsbot.exe` and `opsbot.exe.sha256` from the [latest release](../../../releases/latest).
2. Check the file: `Get-FileHash .\opsbot.exe -Algorithm SHA256` must print the value in `opsbot.exe.sha256`.
3. Start it. Windows SmartScreen may ask on the first start: **More info → Run anyway** (after checking the hash).
4. Needs Windows 10, 11 or Server 2016 and later, 64-bit, with Microsoft Edge WebView2 (part of Windows 11 and current Windows 10).

**Try it safely first:** `opsbot.exe --demo` opens an invented company with 41 devices in three cities. The yellow bar walks you through it; **Start the fault** breaks something on purpose so you can watch alerts, root cause, the AI Employee and the wall react. Nothing real is touched.

**Other ways to start**

| Command | What it does |
|---|---|
| `opsbot.exe` | The desktop window. |
| `opsbot.exe --demo` | The invented company. |
| `opsbot.exe --background` | Starts without a window (icon beside the clock); used by "Start with Windows". |
| `opsbot.exe --mcp-stdio` | MCP server over stdio for AI apps (set up by *Connect AI*). |

**Benefit:** one file, nothing to install, no database server, no agent on your devices. Settings and logins carry over when you replace the EXE with a newer one.

---

## 2. Connect your tools

Page **Providers**. Each tool is optional. Your connected tools stand first, under **Connected**; all others wait under **Add a tool**, with a search box (type a name like *Jira*, or what it is). Pick the tool, enter its address and sign-in, press **Connect**. OpsBot tests the connection first and shows clear words if it fails.

**Only your tools show:** once a tool is connected, its chip appears on the Overview, its page in the menu (also in the Simple view), its alerts in the alert rules, its tiles on the Dashboards page, and its tools in the assistant, in AI apps over MCP, in the REST API and on OpsBot's A2A agent card. **More tools** in the menu shows the pages of the others.

**Light on each tool:** the same question within seconds is asked once, whoever asks it. Each connected tool's card says, for example, *Last hour: 12 calls to Zabbix, 30 more answered from what OpsBot had just read (71% saved)*.

**Ask your tool teams for a read-only account.** OpsBot reads; the few changes it can make (acknowledge, notes, mute, unmanage, incidents) need extra rights only if you want them.

| Tool | Address | Sign-in choices | What OpsBot reads |
|---|---|---|---|
| SolarWinds Orion | server name or IP | user and password, API token | nodes, alerts, interfaces, volumes, NCM configs, routing tables, custom properties, groups |
| ServiceNow | `company.service-now.com` | OAuth refresh token, OAuth user and password, OAuth client id and secret, user and password, API key | incidents, changes, CMDB, events and alerts, problems, knowledge, flows |
| Splunk | `https://splunk.company.com:8089` | token, user and password | searches, saved searches, data health |
| Microsoft SCOM | `http://scom.company.com/OperationsManager` | your Windows account, user and password | alerts, health per device |
| Dynatrace | `https://<env>.live.dynatrace.com` | API token | problems, hosts, network cards |
| Datadog | region | API key and application key | monitors, hosts, SNMP interfaces |
| AppDynamics | controller address | API client, user and password | applications, health rules, violations |
| ThousandEyes | ThousandEyes cloud | OAuth bearer token (optionally only some account groups) | tests and alerts |
| Azure | Azure cloud | app registration (tenant, client id, secret, optionally only some subscriptions) | Monitor alerts, Resource Health, Sentinel incidents |
| Amazon CloudWatch | AWS region set | access key (and session token), regions | alarms, metrics |
| NetBox | NetBox address | API token, or key and secret (4.5+) | devices, sites, prefixes, cables |
| Cisco DNA Center | server address | user and password, token | devices, Assurance health, interface traffic, Command Runner |
| Infoblox | grid manager | user and password | DNS, DHCP and IPAM records |
| CrowdStrike | cloud region | API client | hosts and detections |
| PagerDuty | US or EU service region | API key (read-only is enough) | open incidents, who acknowledged |
| Zabbix 5.0 to 7.x | `https://zabbix.company.com/zabbix` | API token (5.4 and later), user and password | problems with host, severity and acknowledgement |
| Prometheus / Alertmanager | Alertmanager or Prometheus address | none, user and password, bearer token | firing alerts (Alertmanager leaves out silenced ones) |
| Grafana | Grafana address (also Grafana Cloud) | service account token, role Viewer | firing alerts of Grafana Alerting |
| New Relic | US or EU data center | user key (NRAK-) and account ID | open issues of the last 7 days |
| Nagios Core 4 | `https://monitor.company.com/nagios` | the web sign-in | hosts down, services with a problem |
| Nagios XI | `https://monitor.company.com/nagiosxi` | the user's API key | hosts down, services with a problem |
| PRTG | PRTG web address | API key, or user name and passhash | sensors down, warning or unusual |
| Jira Service Management | `https://company.atlassian.net` or your Jira | Cloud: e-mail and API token; Data Center: personal access token, or user and password | open requests of one project, optionally only some types |
| SQL Server, PostgreSQL | page **Query Studio** | user and password | one checked SELECT at a time, always undone |

**Certificates:** the first connection remembers the server's certificate; later connections compare it before any password is sent. If a certificate really changed (renewed), the connection is refused with words that say so; an admin connects the tool again on **Providers** to trust the new one.

**Check ServiceNow:** right after **Connect**, the ServiceNow card says how many areas the account may read. Page **ServiceNow**, tab **Check the connection**: **Check ServiceNow** lists what works in OpsBot now, what the account may read, and a ready **message for your ServiceNow admin** with exactly what to allow (Copy). Connection errors come with a plain fix (password, locked account, proxy, certificate, a sleeping developer instance).

**Benefit:** one place for every console; the health of each connection is on page **Health** with its circuit breaker, so a slow tool never slows the rest.

---

## 3. Connect an AI

Page **Assistant**, card **AI service** (also offered by the first-start helper).

**Choices**

| Choice | When to use |
|---|---|
| Anthropic Claude, OpenAI, Azure OpenAI | Best answers; alert texts and device names go to that service (see *Hide names*). |
| Local: Ollama, llama.cpp (OpsBot can start it with a `.gguf` file), LM Studio, vLLM, Jan | Nothing leaves your network. |
| Local: Foundry Local | Microsoft's local AI on the GPU or NPU of this PC. |
| No AI | Root cause, findings, path checks and the AI Employee still work with fixed rules. |

**Set up:** choose the kind, enter the address (prefilled for local ones), the key and the model name, press **Save**. *Find local AI* looks for local servers on this PC.

**More settings**
- **Backup AI** (Assistant → *Backup AI and confidence of the answers*): a second service that answers when the first fails, and the answer says so.
- **Hide names from online AI:** device names, addresses, people and sites leave as stand-ins (`device-0001`, `ip-0002`) and come back real in the answer.
- **Embeddings** (page **Knowledge (RAG)**): search by meaning, from the same AI or a separate embedding model; **rerank by a local AI** is optional. Both are off until an admin switches them on.
- **Confidence floor** (same place): answers below it are held back and say what is missing.

**Benefit:** you choose between best quality and air-gapped; OpsBot is useful even with no AI at all.

---

## 4. Watch: overview, alerts, dashboards, wall

### Overview
**Use:** opens first. One sentence for the state, key numbers (nodes up, incidents, interfaces down, events), open incidents, node health, full volumes, busiest nodes. Refreshes every minute.
**Benefit:** the morning question "is anything on fire?" in five seconds.

### Alerts
**Use:** every open alert of every connected tool, grouped into incidents with the reason.
- **One root alert instead of forty:** a device that is down and everything behind it or depending on it are one incident led by the root. If several devices behind one quiet device are down, that device is named as the likely root. This uses the links OpsBot knows (Network Map); without links, alerts are grouped by similarity as before.
- **Acknowledge** or **Add a note** (operators; a preview first, written to History).
- **Find root cause** and **Draft a mail** on every incident.
**Benefit:** fewer tickets for one fault, the right device first.

### Dashboards
**Set up:** the easiest way is **Pick from your tools**: tick the ready tiles of one connected tool or several (or **Tick all**), press **Make my dashboard**, and it shows at once with your data; change anything, then **Save this dashboard** (it is under *Your own*). Or pick one of nine ready ones, build your own by hand, have an AI draft one, or ask in the assistant ("Create a dashboard with SolarWinds and ServiceNow data").
**Use:** full screen with refresh; save as one web page to share.

### Wall Display
**Use:** for the NOC screen; open the page or add `#wall` to the address. One word for the state, clock, six tiles, incidents, the live map and the AI team in turn, today's events; *CANNOT CHECK* in red. Glass or terminal look.
**Benefit:** the room sees what OpsBot sees, including what it could not check.

### Timeline and History
- **Timeline:** alerts, events, changes, tickets and log errors of all tools on one line of time, with what happened shortly before an alert on the same device.
- **History:** everything that happened, searchable, with curves, Excel and CSV. Each line is sealed with the one before, so a changed line shows. Optionally kept in **SQL Server or PostgreSQL** too (History settings). **Unusual values** quietly lists values of the last day that do not fit their usual hour.

### Monitoring hygiene
**Use:** page **Monitoring hygiene** (eye icon). A report on the monitoring itself, in six parts: AppDynamics agents down or old; AppDynamics health rules that are off or have no policy acting on them; hosts with no Splunk events in 24 hours that were seen in the 7 days before; alerts that never fired (needs Splunk's MCP server with its tool allowed, otherwise "not checked"); the ten noisiest alert rules from OpsBot's history; ThousandEyes tests without an alert rule. Each part says **checked**, **checked in part**, **could not check** or **not connected**. Viewers read and run it; Excel export.
**Set up (admins):** the weekly day and hour, and a mail address if the report should be mailed.
**Benefit:** you learn that a host went quiet or a rule was switched off before an incident shows it.

### Health
**Use:** each connection with calls, errors, cache and circuit breaker; why a tool is slow.

---

## 5. Investigate

### Assistant
**Use:** ask in your own words: *"Why is erp-db-01 slow?"*, *"What changed before the shop went down?"*, *"Morning check please"*. The Commander picks specialists, they read the tools in parallel, the AI writes the answer.
Under every answer: **confidence** with the reason for each point lost, the **evidence receipt** (what was read, how old, what could not be checked), *See how this was made* (Mission Control) and *Not right? Make it a test case*.
Metric and anomaly questions (*"Show the CPU of erp-db-01 for 7 days"*) come with a chart: **PNG**, **SVG** or **CSV** to keep. With SolarWinds custom properties, ask *"How many nodes per Site?"* or *"servers in Berlin"*: the answer counts or finds nodes by any custom property, also without an AI. The card **Try asking** beside the chat shows questions that work.
**Several steps at once:** *"Which nodes are down, then show the open alerts on them"* or a numbered list. The plan box shows the steps; what step 1 finds goes into step 2.
**Changes from the chat:** *"Acknowledge them"*, *"Mute web-01 for 2 hours"*, *"Email the open alerts to noc@example.com"*, *"Restart the print spooler on erp-db-01"* each give an **action card**: what would happen, on which devices, and a button that opens the page's own confirmation, filled in. Nothing changes before the click.
**Any page:** *"Open the network twin"*, *"where do I mute nodes?"*, *"I want to share OpsBot with my team"* give a card with **Open**.
**Follow-ups:** after a question, *"and web-02?"* or *"what about yesterday?"* is enough; the answer starts with *Understood as: ...*.
**Benefit:** one question instead of ten consoles, and an answer you can check.

### Root Cause
**Use:** on an incident press **Find root cause**, or open the page and choose a device or alert. Ten hypotheses ranked by evidence, five whys, the timeline; no AI needed. With Dynatrace connected, the root cause entity of an open problem counts as evidence (section *Dynatrace root cause* in the report).

### Path Checker
**Use:** enter a host and ports. Each hop shows delay and loss; internet hops show their provider, country and contacts. The verdict names the place: own network, firewall, provider, application or target. **Watch** repeats it every 5 minutes to daily and reports changes.
**Benefit:** "is it the network?" answered with evidence for the ticket (HTML/SVG export).

**Deep discover (Paris traceroute):** beside **Check**, for networks with several paths (load balancing, ECMP). It sends 8 flows; each keeps its own packet fields at every hop, so routers that balance load send it the same way each time, while different flows can take different branches. The result is a graph: every router per hop, where the way splits and joins, which flows took which branch, and the delay at each router. It needs administrator rights: if OpsBot does not have them, the page asks and Windows shows its administrator prompt for a short helper that runs only the trace; without administrator rights it says so, and the normal check still works. If Windows Firewall blocks the routers' answers, OpsBot adds a temporary rule for ICMPv4 "time exceeded" and "unreachable" for that trace only and removes it afterwards; where a company policy does not allow that, the result asks you to allow those answers (or ask IT).

### Network Map
**Use:** links between devices (zoom, drag, full screen); **Find by neighbours** walks CDP/LLDP hop by hop through NCM or an SSH login; world map of sites; relations with *what needs this* and *what loses its way if this fails*; the links over time.

### Network Twin
**Set up:** built from saved data only (NCM configurations, SolarWinds routing tables, NetBox, DNA Center); no device is polled by a timer.
**Use:** each refresh is a snapshot compared with the one before; **Path model A to B** walks the routing tables with no packet sent; **Deep poll** asks one device with read-only commands, through NCM, DNA Center, a saved SSH login or a login typed for that one poll.
**One connection:** click a line on the map: only that connection and its two devices stay lit. Double-click it (or press Enter): both ends with their ports (live use, speed and errors from SolarWinds), every hop with VRF, route, protocol, next hop and the way out, whether the link is a **single point of failure** and what would be cut off, and what to look at. **Ctrl+click** two devices for the way between them, hop by hop. **Esc** or **Show all again** brings the whole map back.
**Benefit:** what-if and "what changed?" without touching production.

### Performance
**Use:** anomalies, CPU and memory history, and interface traffic from SolarWinds, DNA Center, Dynatrace or Datadog (choose under *Interfaces from*). Whether a value is unusual is judged first by an allowed Dynatrace baseline tool (page MCP and A2A), otherwise against the same hour of the 14 days before; with less history than 7 days it says so. Every answer starts with *Method: ...*.

### Device logins (page Settings)
**What:** the SSH and SNMP logins for devices, saved once and used by runbooks, neighbour discovery, the twin's deep poll and the SNMP tests.
**Set up (admins):** page **Settings** → **Device logins (SSH and SNMP)**.
- **SSH:** name, user, password or private key, **Save SSH login**. Key pairs (also post-quantum) and the devices' known keys stay on **Runbooks → Logins for SSH**; it is the same list.
- **SNMP:** name; **SNMP v2c** with the community, or **SNMP v3** with the user, **SHA** or **SHA-256**, the authentication password, **AES-128** and the privacy password (8 or more characters); the port (161); **Save SNMP login**.
**Use:** **Test (reads only)** with addresses: the name, description and model of each, or *Could not check* with the reason. Runbooks: the step **Read over SNMP**. Adding nodes: **Test SNMP from this PC**.
**Ask your network team for:** a read-only SNMP v3 user (SHA or SHA-256, AES-128), or a read-only community; UDP 161 open from this PC to the devices.
**Benefit:** one place for device logins, and a quick answer to "does SNMP work from here?" before a device is added.

### Dark and light look (top bar)
**What:** the look of the page. **Set up:** nothing; the half-filled circle in the top bar switches Dark → Light → As Windows (follows the Windows setting, also while the page is open). Each person's choice stays in their own browser; the sign-in page uses it too.
**Benefit:** comfortable in a dark operations room and in a bright office, with text that stays easy to read in both.

### Company look (page Settings, admins)
**What:** your company's emblem and colours on every page and on the sign-in page. **Set up:** page **Settings** → **Company look**: choose the emblem (PNG or JPEG, at most 256 KB; a wide picture about four times as wide as high looks best), pick the main colour and the top bar colour (or type the exact code such as #0055A4), and choose the look everyone starts with. **Save colours**. *Back to OpsBot's own look* (two clicks) removes everything.
**Good to know:** if your colour would be hard to read in one look, OpsBot uses the nearest readable shade there and Settings tells you; red, amber and green keep their meaning; each person can still switch dark or light; every change is written to History.
**Benefit:** OpsBot looks like part of your company's own tools.

### Live reachability checks (page Settings)
**What:** whether OpsBot pings and tests devices itself. **On** (the default): it does, as described below. **Off**: OpsBot sends no ping, TCP or SSH check of its own; up, down and reachability come only from the connected monitoring tools (SolarWinds, Catalyst Center / DNA Center and others), and a device no tool knows shows "No data from monitoring tools", never "down".
**Set up:** page **Settings** → **Live reachability checks** (operators and admins). Every change is written to History with who changed it and when. The chip beside LIVE in the top bar always says where device status comes from: "Live checks" or "Status from monitoring tools".
**With Off:** Network tools, IP sweep and Path Checker refuse with a clear note; the IP monitor shows each host's status from the tools; Where am I does not probe; runbook ping, route, port and certificate steps end the run with the tools' status ("not finished" when no tool knows the device); the assistant and MCP apps get the tools' status; the AI Employee adds "Status from monitoring tools" to each case; Discover and deep polls over SSH are refused (through NCM or DNA Center they still work). Runbook SSH and script steps, the crypto posture scan and Page Test are not reachability checks and still run.
**Benefit:** a team that may not send probes from this PC (security policy, firewalls, alarms on ping sweeps) can still use OpsBot, with every status clearly marked as coming from the monitoring tools.

### Is it really down?

**What:** a device-down alert or ticket checked as L1 does, and the note for the ticket.
**Set up:** page *Is it really down?* → Settings (admins): an SSH login (it runs `uptime`, or `show version` on a network device) and/or an SNMP login (sysUpTime) from the saved device logins; the ports tried when ping is not answered (22, 443, 3389, 80); slow ping (300 ms); the trace route (on); more CMDB fields to show; the resolution code for a false alert (*Solution provided* at first). Connect ServiceNow for the ticket and the CMDB, or add the ServiceNow AI agent (page *MCP and A2A*, tool *ServiceNow*, allowed for the assistant) or allow a ServiceNow MCP query tool.
**Use:** type a device or an incident number and click *Check*, or click *Is it really down?* on a down alert (Alerts page) or a down device (IP monitor). Read the verdict, then *Write the note to INC...*, or for a false alert *Write and resolve as false alert*.
**Gain:** a false ticket closed in a minute with the evidence an engineer would collect (ping, trace route, uptime), and the CI owner known at once.

### The AI Employee and node-down alerts

**Set up:** AI Employee → job description: *Initial check of every node-down alert* (on at first); *Write the note without asking* and *resolve a false alert after a second check* (admins, off at first); *Tell the CI owner*: Off, Ask me first or Agentic, a Teams flow to one person and/or mail, how often; *Agentic* for the owner's answers.
**Use:** decisions appear at the top of the AI Employee page and as buttons in its Teams cards and mails: *Write the note*, *Resolve as false alert*, *Tell the CI owner*, *Tell this person*, *Run the fix*.
**Gain:** node-down alerts checked, documented and owned without an engineer starting the same steps by hand.

### Network Tools, IP Monitor, Where am I
- **Network Tools:** ping, trace route, DNS, ports, certificate, connection quality, **IP sweep** of a range (all ports of a host are tested at once; public addresses need a tick that you may scan them).
- **IP Monitor:** a list of hosts checked in rounds: *How it checks* (ping only, smart: ping then ports then the monitoring tools, ports only, or the tools only; per device in the CSV with Method and Ports), pings per check, wait, down after N rounds, a quick second look at down devices. Each device shows its state and *Why*; changes are kept. *Tell me*: a Teams channel, mail, History and the Alerts list, once or again while down, with *Send a test*.
- **Where am I:** live picture of this PC, its gateway, DNS, the way out and your tools.

### Page Test and Page Monitor
**Use:** enter an address; OpsBot opens it like a visitor (headless Edge) and shows every request with DNS, connect, TLS, server and download time, failures in clear words, the certificate and security headers, and **how the page is built** (own APIs, CDN, sign-in, payment, analytics, third parties). PDF, PNG and Excel. **Page Monitor** repeats a test from every minute to daily, tests twice before it reports, keeps a picture and tells by mail or Teams.

### Inventory and Compare
- **Inventory:** one search across every tool for a device, serial or address.
- **Compare:** SolarWinds, NetBox, DNA Center and ServiceNow side by side: missing, retired but live, written differently.

### Query Studio
**Use:** SQL, SWQL, SPL and ServiceNow queries run read-only (write verbs are refused before sending); KQL, Logs Insights, DQL and Datadog queries are built for copying. Build from lists or ask in words.

### Knowledge (RAG)
**Set up:** add your documents folder (Word, PDF, text, Markdown, CSV, JSON, logs; PDFs are read in the background); switch on search by meaning and rerank if you want them.
**Use:** the assistant cites your runbooks and articles; *How it works* shows every step of the search (keywords, meaning, fusion, rerank).

### Tool pages
ServiceNow, Splunk, SCOM, AppDynamics, ThousandEyes, Azure, CloudWatch, NetBox and DNA Center each have their own page with the views that tool is good at (for example the ServiceNow change calendar with conflicts).
**AppDynamics:** open an application for its business transactions with slow, very slow and stalled calls and the 95th percentile ("no data" when the controller has none), errors by name, snapshots of failed and slow calls (masked, the query part of addresses hidden), and health rules with the policies acting on them; **Nodes** per tier shows CPU, memory and JVM/CLR numbers, **Details** per database its numbers. A part that cannot be read says "could not check".

---

## 6. The AI Employee

Page **AI Employee**. It watches alerts, opens one case per incident and works it, like a junior engineer who never sleeps.

**Set up (tab Job description)**
1. **Who it is:** name, role, time zone.
2. **Working hours:** shift start, end and days; what to do outside the shift (only critical, rest, or as usual); shift handover.
3. **What it looks after:** watch interval, which severity opens a case, only devices or alerts with certain words, what to ignore, first checks ("Can the device be reached?"), path checks and the TCP ports to test.
4. **How your team works:** team rules it follows in every conclusion (no passwords here), and whether an AI writes the conclusions.
5. **Past cases:** look back (days, default 10, 0 = off, at most 90) and how many similar cases to use (default 2, at most 5); for *familiar or new*: the days looked at (default 30), from which share an alert is frequent (20%) or rare (5%), and the minutes before an alert searched for its probable origin (15).
   **Business impact (admins):** one line per name, `critical: name`, `high: name` or `normal: name` (# for comments); a name is matched as a whole word in the case's device, title, alerts and objects.
6. **Reports, mail and Teams:** daily report time, mail address, Teams channel, whether every case is mailed or posted.
7. **Troubleshoot mode** and *acknowledge without asking* (admins).
8. **When nobody reacts:** remind after N hours, escalate after N hours to a mail address and/or Teams channel, and optionally **also open a ServiceNow incident** (needs ServiceNow tickets, section 8.4).
   **Advanced** (folded): each newer behaviour has its own switch, on at first: evidence first for the writer, order by severity, the report writer, case focus on the root device, look again when a case grows (minutes, 0 = never), scores, side by side reading. **Deep investigation** is off at first: when on, the employee tests its likely causes in rounds (at most 4 rounds, 12 reads, 180 seconds) with read-only checks it picks from a fixed menu.
9. Press **Save job description**, then **Start work**. *Go on working when the window is closed* and *Start with Windows* keep it running.

**Use**
- **Today:** what it is doing now; the row *It can ask:* shows every A2A agent and MCP server it can use, each with a status icon.
- **Cases:** one per incident with the findings of the specialists, the path check, your runbooks' results, **similar past cases** (what a person wrote helped first, its own earlier conclusions marked "not confirmed"), and the answers of the **A2A agents** of the tools behind the case (only agents an admin allowed). Each case also says whether its alert is **new, rare, occasional or frequent** on that device and names its **probable origin** (the alert most often seen shortly before it); with AppDynamics or Dynatrace it adds their detail and **about how many users are affected**. Open cases are ordered by **business impact**, then users affected. Write **what helped** into a case: next time it starts from it.
- **Tasks:** in words ("Check all disks every Monday at 9 Berlin time and mail me") or from ready ones.
- **Decisions:** what it wants to change waits at the top with a preview: Yes, No, or change it first. The same decision comes as one-time buttons in the Teams card and the mail.
- **Journal:** everything it did.
- **Right or Wrong:** on a solved case (also as a one-time link in the mail). Right makes its conclusion a confirmed lesson; Wrong keeps it out of past cases and offers it to Evaluations.
- **Reports in pictures:** post-mortem, daily report and handover show time charts and pies beside the words, also in the mail.

**Troubleshoot mode:** every case goes through acknowledge → root cause → sign in and check (runbooks) → test → fix → verify → tell → close. A fix runbook runs by itself only where an admin approved it in advance for that kind of alert (at most 3 times a day per device), is checked afterwards and rolled back if the check finds a problem.

**Benefit:** the first 15 minutes of every incident done before anyone opens a console; nothing changes without a person or an admin's prior yes.

---

## 7. Automation: runbooks, plans, workflows, maintenance

### Runbooks
Page **Runbooks**. Admins write them, operators run them; the AI can do neither.

**Set up a login (admins, Logins for SSH)**
- A read-only account on the devices, with a password or a private key.
- **Make a new key pair:** an ed25519 key, or with *Post-quantum hybrid key* an **ssh-mldsa44-ed25519** key **plus** an ed25519 key. Put both public keys into `authorized_keys` on the devices. Devices with OpenSSH 10.6 or newer take the post-quantum key; older ones take the ed25519 key by themselves, in the same connection.
- Device keys are remembered at the first sign-in by a person; a changed key stops the login.

**Write a runbook**
1. **New runbook:** name, what it is for, alerts it answers (words).
2. **Steps:** Ping, Trace route, Port test, Look up the name, Check the certificate, SSH commands, **Read over SNMP** (with a login from Settings, Device logins), Script (PowerShell or Python on this PC, Bash on the device), **Ask an agent (A2A)**, **Plugin**, Wait. `{device}` becomes the device of the run.
3. **Rules after each step:** *if the result contains / does not contain / fits the pattern / worked / did not work / the number is over or under …* then go to step N, end fine, or end with a problem.
4. **Commands that may change something** must be allowed with the tick *These commands may change something*; scripts need *I read this script and approve it* (a changed script needs it again).
5. **Troubleshoot mode:** *Fixes these alerts*, *Approved in advance*, a rollback runbook and the runbook that checks the fix.
6. **When it fails:** nothing; *offer a ServiceNow incident* (a button on the run opens it); or *open a ServiceNow incident by itself* (approved in advance).
7. **Save the runbook.**

**Use:** run by hand for a device, as a task, for new alerts, or by the AI Employee. Each run shows every step with its output and why it went where it went.
**Benefit:** your team's checks written once, run the same way every time, with the evidence kept.

### Plans
**Use:** several checks with one result (morning check, a device, a site, security, before a change); your own or drafted by AI.

### Workflows
**Use:** rules for alerts by similarity: mail, Teams, a report or an approved script. Also where mail, Teams and event forwarding are set up (section 11).

### Maintenance (SolarWinds)
**Use:** mute or unmanage nodes now, later or repeating, in any time zone, with a preview of what you will not see; add and remove nodes from Excel/CSV lists; change log.
**Add nodes:** enter up to 20 addresses and press **Check** (already in SolarWinds? answers ping?). **Test SNMP first** lets SolarWinds try the chosen credentials without adding anything: you see which addresses answer, with name and model, and the test is removed again. Fill in **Custom properties for the new nodes** (one field per custom property of your SolarWinds; empty ones are left out): they are set on each node once it is added and read back; the result says *set* or *not set* with the reason.

### NCM Configs
**Use:** configuration changes, configurations with secrets hidden, line-by-line compare, read-only commands on up to 10 devices.

### Drafts & Checks
**Use:** change plans with impact, conflicts, risk and rollback; problem records from repeated alerts; knowledge articles from transcripts or solved tickets; mail drafts; risky commands flagged. Drafts only; nothing is sent by itself.

---

## 8. Reach other tools: MCP, A2A, plugins, ServiceNow tickets

### 8.1 Connect AI: OpsBot as an MCP server
**What:** Claude Desktop, Claude Code, Cursor, VS Code, Codex and other MCP apps read every connected tool through OpsBot's read-only tools: those of the tools you connected, and OpsBot's own (44 with every tool connected).
**Set up:** page **Connect AI**: switch it on, choose stdio (the app starts OpsBot) or HTTP (local, with a key), press the button for your app; OpsBot writes the app's settings. Every call appears live with the app, time and result.
**Benefit:** your AI app of choice gets your operations data without each app needing its own connectors.

### 8.2 MCP client: OpsBot uses other tools' MCP servers
**What:** many tools offer their own MCP server. OpsBot connects to it, lists its tools, and the assistant can use the ones an admin allowed.
**Set up (admins), page MCP and A2A** (hub icon at the top):
1. **Add an MCP server:** a name; transport **HTTP** (the server's https address; plain http only on this PC) or **stdio** (a program on this PC and its arguments). For HTTP choose the **sign-in**: none, a token or API key, **OAuth client credentials** (client id and secret of the vendor's OAuth app; no person needed), or **OAuth sign-in by a person** (press **Sign in**, sign in on the vendor's page once; OpsBot keeps the refresh token encrypted and renews the access token by itself). OpsBot finds the vendor's authorization server from the server itself, as the MCP authorization spec describes; leave the client id empty where the vendor lets OpsBot register itself.
2. Save: OpsBot connects (status icon) and lists its tools.
3. Tick the tools the assistant may use and press **Save the allowed tools**. Only tools the server marks as read-only can be allowed.
**Use:** ask the assistant as usual; it calls an allowed tool when it helps. Results are cut, masked and written to History. Tool lists refresh every 10 minutes.
**Vendor AI as specialists:** known read-only tools of the Dynatrace, Datadog, Splunk and ThousandEyes MCP servers are used by OpsBot's own specialists (Log, Application, Cause, Path) once allowed. Beside each tool the page says which specialist uses it, "would use it once allowed", or that it may change something and no specialist uses it. If the vendor's server cannot be reached, that specialist reports "could not check".
**Benefit:** a new tool or a new vendor capability without waiting for a new OpsBot version.

### 8.3 A2A: OpsBot and other AI agents
**What:** A2A (agent to agent) lets OpsBot ask the AI agent of another tool in plain language (for example a ServiceNow AI agent) and lets other agents ask OpsBot.

**What to ask the other team for** (the same list is on the page, ready to forward):
- the address of the agent's **card** (`agent-card.json`), or the domain it is served on;
- how OpsBot signs in: none, a **token**, or **OAuth client credentials** (token address, client id and secret, scope);
- a service account that may only read;
- this PC's address allowed through their firewall, if they limit callers.

For **ServiceNow AI Agents** the card is usually at `https://<instance>/api/sn_aia/a2a/v2/agent_card/id/<agent id>`; sign-in is OAuth client credentials through Application Registry with scope `a2aauthscope`; the agent must be published for A2A.

**Set up (admins), page MCP and A2A → A2A agents → Add an A2A agent**
1. **Name**, **Agent card or domain** (a domain gets `/.well-known/agent-card.json` added).
2. **Belongs to the tool** (ServiceNow, SolarWinds, AWS … or *any*): the AI Employee asks this agent about cases from that tool.
3. **Sign-in:** none, a token, or OAuth (token address, client id, scope, secret; the secret is encrypted by Windows).
4. Tick **The assistant and the AI employee may ask this agent** if they should use it.
5. **Add and read its card.** A green icon with *A2A 1.0* or *A2A 0.3* means connected; a red one shows the error.

You never enter a version: the card says which versions the agent speaks, and OpsBot uses the highest one both know (1.0, 0.3 or 0.2).

**No card?** If the team gives only the agent's address and its A2A version, tick **The team gave no agent card, only the agent's address and A2A version**, enter the address (https; the JSON-RPC address of the agent) and choose the version (1.0, 0.3 or 0.2). OpsBot then speaks exactly that version. A card is still better: it also tells OpsBot the agent's skills.

**Use**
- Type a question into the agent's **Ask** box (operators) to test it.
- The assistant uses the tool *ask_agent* for allowed agents.
- Runbooks: step **Ask an agent (A2A)** with a question; `{device}` is filled in.
- The AI Employee asks the allowed agents of a case's tools (at most 3) and adds each answer as a finding.
Every question goes out marked as a question that only reads and is written to History; answers are cut and masked.

**Let other agents ask OpsBot (admins)**
1. Press **Make OpsBot's A2A key**; the key is shown once. A new key ends the old one.
2. Give the other team OpsBot's card address (`<OpsBot address>/.well-known/agent-card.json`) and the key; their agent sends it in the header `X-OpsBot-A2A-Key`.
3. Without a key, OpsBot does not answer agents. Agents get the read-only assistant, as a viewer, in their own A2A version. The card names each connected tool as a skill, so an agent knows what it can ask.

**Benefit:** OpsBot's story of an incident includes what the other tool's own AI knows (for example past tickets and fixes in ServiceNow), and other platforms' agents can use OpsBot's view of your infrastructure.

### 8.4 ServiceNow tickets (option)
**What:** off by default; OpsBot then only reads ServiceNow. Switched on, OpsBot can open incidents, add work notes and list the open tickets of a server. It is the first plugin (section 8.5), built into OpsBot.

**What to ask your ServiceNow team for** (on the page with the reason for each):
- an integration service account for OpsBot: **OAuth through Application Registry (client credentials)** preferred, otherwise a user and password;
- **Table API** access (`/api/now/table`);
- **read** on the incident and CMDB (`cmdb_ci`) tables;
- **create and update** on the incident table (work notes);
- this PC's address allowed, if the instance limits callers;
- the **assignment group** and **category** OpsBot's incidents should get.

**Set up (admins), page MCP and A2A → ServiceNow tickets**
1. Tick **Let OpsBot open and update incidents in ServiceNow**.
2. Enter the instance address, the sign-in (OAuth client id and secret, or user and password), the assignment group and the category; **Save**.
3. Press **Test (reads one incident, writes nothing)**.

**Use**
- Runbooks: **When it fails** → *offer a ServiceNow incident* (the run shows **Open a ServiceNow incident**) or *open one by itself*.
- AI Employee: **When it escalates, also open a ServiceNow incident**.
- Plugins section: run *ServiceNow (read)* with `{"action": "open_tickets", "server": "web-01"}` to see a server's open incidents.
Every incident is written to History with who opened it.

**Benefit:** failed checks and escalations become tickets in the right queue, with the evidence of the run in the description.

### 8.4.1 The AI Incident Manager
**What:** works the ServiceNow side of an incident by itself: opens the incident when a case is not fixed in time, adds new alerts as work notes, links children to their root, and in a major outage opens a problem ticket and calls the MIM bridge.

**Set up (admins), page AI Incident Manager (group Watch)**
1. Connect ServiceNow on **Providers**, and allow records under **ServiceNow → Fields and settings** (*OpsBot may make records in ServiceNow*).
2. Switch the AI Employee on.
3. Tick **Switch the AI Incident Manager on**, set **Open the incident after** (minutes, 15 at first) and the **assignment group**.
4. Choose what it does by itself: open incidents, no duplicates, parent and child, problem tickets, MIM bridge.
5. **Major outage when:** devices behind one root (10 at first) or users affected (500 at first).
6. MIM bridge, the simple way: paste your **standing Teams meeting link**; in a major outage OpsBot posts a card with **Join the MIM bridge** to the chosen channel and mails the MIM list with a calendar invite. Or paste the address of a flow (it becomes the Teams entry *MIM bridge*); the help shows its four steps with ready expressions, no Entra app needed. **Test the bridge** sends a test the chosen way.

**Before a ticket:** with *Before a ticket: ask the AI agents (A2A) and MCP tools of the other tools again* (on at first), the allowed A2A agents and read-only MCP tools are asked about the device just before the incident or problem is opened, and every answer goes into the ticket.
**Use:** the page lists *Incidents it manages* and *What it did*. Ask the assistant *"What did the AI Incident Manager do?"*.
**Benefit:** tickets that are right, linked and without duplicates, and a bridge called in minutes, while engineers work the fault.

### 8.4.2 The Incident Gateway
**What:** one door for the tickets OpsBot opens from alerts: one ticket per group of alerts, notes instead of duplicates, nothing while flapping or in maintenance; resolved when clear, reopened when the alerts come back.

**Set up (admins), page Incident Gateway (group Watch)**
1. Tick **Watch the alerts**. In **shadow** mode it only shows what it would do: watch *What it would have done* for a few days.
2. Write **rules** (tool, device, alert, severity, time window) with the action *ticket* and a mode; check each with **Try an alert**. Without a rule an alert stays in shadow.
3. Set the **mode**: *propose* (a person clicks each ticket) or *auto* (rules in auto mode send by themselves). Set the limits per hour and open at once, the storm brake and the assignment group.
4. Allow records under **ServiceNow → Fields and settings**.
5. Optional: **Resolve the ticket when its group is clear** (with your resolution code), **Read the tickets' state back from ServiceNow**, and **Also send the tickets of the AI Incident Manager, escalation and runbooks through this outbox**.

**Use:** the **Outbox** shows each ticket, note, resolve and reopen with its state; *Open the ticket*, *Resolve the ticket* or *Drop* with one click. **Make the noise report** shows the noisiest alert groups of the last 7 days with a hint for a rule.
**Benefit:** one ticket per problem, never twice, and a ticket queue that cleans up after itself.

### 8.4.3 The AI Platform Admin
**What:** looks after the tools themselves: their health, the CMDB against the monitoring tools, and monitoring changes asked in words or in ServiceNow tickets.

**Set up and use, page AI Platform Admin**
1. **Check now** reads the health of every connected tool (read only, cached); an admin sets a schedule and who hears of a problem. Download the report.
2. **The CMDB against the tools:** an admin chooses the CMDB classes and a quiet time; the copy is read in small pages. The page lists devices missing from monitoring (**Add N addresses to SolarWinds**) and monitored devices gone from the CMDB (**Remove N nodes**, with a preview).
3. **Ask for a change in monitoring:** type *"stop monitoring web-01 for 3 hours"* and click the card's button; removing and adding open their page with a preview.
4. **ServiceNow tickets for monitoring:** an admin names the assignment group and the tables; each ticket that asks for a monitoring change becomes a card: **Check and note the ticket** after the change, or **Not for OpsBot**.
5. **Manage tools:** every connected tool with its health, its calls of the last hour and how many tools it gives to the assistant, MCP and A2A. **Disconnect** asks in the page: *keep the saved details* (it connects again at the next start or with **Reconnect**) or *forget them*. OpsBot stops reading the tool at once, and every page follows. Admins only; each step is in History. The tools not connected are one click from their card.

**Benefit:** healthy tools, a CMDB that matches what is monitored, and monitoring requests done in a click with the ticket noted.

### 8.5 Plugins
**What:** a team adds a runbook step or an assistant tool **without a new OpsBot**. A plugin is a WebAssembly program plus a JSON file. It runs in a sandbox: no files, no other programs, at most 64 MB, a fixed amount of work, the network only to the hosts in its JSON (https), and methods that change something only if it says `"changes": true`.

**Set up (admins), page MCP and A2A → Plugins**
1. Put `<name>.wasm` and `<name>.json` into the plugins folder shown on the page.
2. Read what it may reach and whether it may change something; enter its settings (secrets are encrypted).
3. Press **I checked this plugin: approve it**. The approval is for this exact file (its fingerprint); a changed file is shown as *changed* and does not run until approved again.

**Use:** a **Plugin** step in a runbook (input as JSON, `{device}` filled in); approved plugins that only read are tools of the assistant; the **Run** box on the page. A plugin that changes something runs only where a person clicks or where an admin allowed changes in that runbook.

**Write a plugin:** press **Download plugin template** in the Plugins section. The zip has a README with the whole contract and the sandbox limits, a table of languages (Rust, C, Zig, AssemblyScript and TinyGo tested; Python, standard Go and others not supported because they need WASI), a hello-world starter with a filled-in JSON file and a build script for each tested language, and a sample that reads one value from a REST API. In short:
- Export `memory`, `opsbot_alloc(len) -> ptr` and `opsbot_run(ptr, len) -> i64`.
- OpsBot writes `{"input": {...}, "settings": {...}}` as JSON and reads back `(ptr << 32) | len` of `{"ok": true, "text": "...", "data": {...}}`.
- Import from module `opsbot`: `log(ptr, len)` and `http(ptr, len) -> i64` (request `{"method", "url", "headers", "body"}`, answer `{"status", "body"}` the same way).
- The JSON file: `{"name", "description", "inputs": {"field": "what it is"}, "settings": [{"name", "secret": true}], "hosts": ["host.example.com"], "changes": false}`.

**Benefit:** custom checks and in-house systems inside OpsBot, safely, without waiting for a release.

---

## 9. Security posture and post-quantum readiness

### Crypto Posture
**What:** which TLS and SSH endpoints are quantum-safe: key exchange (X25519MLKEM768, mlkem768x25519-sha256), certificate and host keys, old TLS and weak ciphers, judged by NIST IR 8547 (RSA, ECDSA and EdDSA deprecated after 2030, disallowed after 2035). It only reads the first answer of each server; it never signs in.

**Set up (admins), page Crypto Posture → Scan**
1. Choose what to scan: OpsBot's own links, known devices (SSH 22 and/or HTTPS 443), typed hosts (`host`, `host:8443`, `ssh://host`), and/or **SolarWinds devices by site (location), vendor, custom property or group** (only the properties and groups your SolarWinds really has are offered; part of a name is enough).
2. **Pace** (defaults are gentle): at most 500 endpoints (up to 5,000), 4 at a time (1 to 16), a pause of 250 ms, a wait of 4 s for an answer.
3. **Start the scan**, or set **Repeat every N days** and press **Repeat with these choices**.
Tell your security team before scanning many hosts; some security systems notice scans.

**Use:** the table shows the worst first; export Excel or **CycloneDX 1.6 CBOM**; ask the assistant "which servers are not quantum-safe?".
**Benefit:** a crypto inventory for your post-quantum migration plan, per site, kept current by itself.

### SSH key exchange and keys
OpsBot's own SSH connections offer ML-KEM key exchange first and can sign in with post-quantum hybrid keys that fall back to ed25519 by themselves (section 7).

---

## 10. AI you can check: trust, evaluations, Mission Control

- **Confidence and evidence:** every answer has a score with reasons and an evidence receipt counted by OpsBot, not written by the AI. Below the floor an answer is held back.
- **Evaluations:** a golden set of questions with what a right answer must hold; scored for grounded, recall and relevance, with an optional AI judge and a **release gate** (do not switch models until it passes). *Not right? Make it a test case* under any answer adds one.
- **Mission Control:** every agent live (Safety check, Commander, Orchestrator, Knowledge, AI Employee, specialists), a swimlane of each question, where the time went, groundedness over time with drift after a model or prompt change.
- **Glass box** (Knowledge → How it works): why each passage was chosen.

**Benefit:** you can show auditors and colleagues why OpsBot said what it said.

---

## 11. Mail, Teams and sending events out

**Mail (SMTP):** page **Workflows** → panel **Mail server**: server, port, protection (TLS), sender, user and password; save, then send a test. Used by reports, cases, escalations, page monitor and one-time decision buttons.

**Microsoft Teams:** page **Teams**: add a channel by its address and press **Save and send a test**; **Used by** shows what posts to each channel. Beside every channel list in OpsBot are **Test** and **New channel**. Every card with a ServiceNow ticket gets a button such as **Open INC0010001 in ServiceNow**. Cards show cases, reports and decisions with one-time buttons that open OpsBot and act in the signed-in person's name. Microsoft Entra is optional, not needed.

**Event forwarding:** every event (alerts, cases, changes, audits, path checks) to **syslog** (UDP, TCP, TLS), an **HTTP webhook** or **Splunk HEC**, with a bounded queue and retries.

**History database:** optional copy of History in SQL Server or PostgreSQL (tables made by OpsBot).

**Benefit:** OpsBot fits into the channels and SIEM your team already watches.

---

## 12. One OpsBot for the team (IIS, accounts, passkeys)

**Set up (admins), page Web Server**
1. One click sets up IIS on this server: one https address for everybody. (The IIS forwarder also passes the A2A key header, so agents can reach OpsBot through it.)
2. Sign-in: **Windows** (through IIS) or **OpsBot accounts** (Argon2id passwords, lockout after 5 wrong tries) with optional **passkeys** (Windows Hello, phone, security key) as a second step.
3. Give each person a role: viewer, operator or admin (table at the top of this runbook).

**Use:** everyone opens the address; every action carries the person's name in History. Admins remove lost passkeys.
**Benefit:** one shared, audited view for the whole team instead of one OpsBot per laptop.

---

## 12.1 REST API for scripts
**Set up (admins), page API for scripts:** name the script, choose **Viewer: reads** or **Operator: reads and asks for changes**, press **Make a key**. The key is shown once; copy it into the script.
**Use:** send it as the header `X-OpsBot-Key`. **Open the API reference** shows every call with an example; **Download the OpenAPI file** gives the OpenAPI 3.1 description for your tools. Change requests appear under *Change requests from scripts*; **Approve** or **Decline**. **Take back** ends a key.
**Benefit:** reports, chat bots and pipelines read OpsBot's view of the estate, and their changes still go through a person.

## 13. Safety, data and what leaves your network

| Where | What happens |
|---|---|
| This PC | All settings, cases, History and the knowledge index in OpsBot's data folder; logins and keys encrypted by Windows for your user. |
| Online AI (if chosen) | The question, findings and alert texts; names can leave as stand-ins. Nothing with a local AI or no AI. |
| Your tools | Read with the account you gave; writes only after a click or a prior admin approval. |
| MCP servers, A2A agents, plugins | Only those an admin added and allowed; questions marked as reading only; answers treated as data, never as orders. |
| The developer | Nothing, unless you press *Help → Send a problem report* (a small zip of the log with secrets, addresses and names masked). |

No telemetry, no update calls.

---

## 14. When something goes wrong

| You see | Do this |
|---|---|
| A tool shows *could not check* | Page **Health**: the error, the breaker, the last success. Fix the login or the address on **Providers**. |
| "The certificate of … changed" | If the server's certificate was renewed, connect the tool again on **Providers**; otherwise ask the tool team. |
| "THE KEY OF … HAS CHANGED" (SSH) | A device was replaced or someone is in between. An admin removes the known key under **Runbooks → Logins** only if the change is right. |
| An A2A agent is red | Read the error on its card: wrong card address, wrong scope (`a2aauthscope` for ServiceNow), expired secret, firewall. |
| An MCP server is red | Wrong address or token; for stdio, the program path. |
| A plugin is *changed* | Its file changed; read it and approve again. *broken*: the JSON or the program is wrong. |
| ServiceNow Test fails | HTTP 401: sign-in; 403: the account lacks a role on the incident table; "OAuth sign-in failed": client id, secret, or client credentials not allowed for that app. |
| The assistant says it has no AI | Set one up (section 3), or use the findings without AI. |
| You want to remove OpsBot | *Help → Remove OpsBot or its logs*: **Delete the logs**, **Remove OpsBot completely**, or **Remove, but keep my settings**. |
| A shared setup no longer works | OpsBot finds it at start and offers to stop it with one click. |
| Anything else | *Help → Send a problem report*, or mail ittoolslab1@gmail.com. |

---

## 15. Benefits by role

| You are | What you get |
|---|---|
| **NOC operator** | One wall and one alert list for every tool; one root alert instead of forty; cases already worked when you look; decisions from Teams or mail. |
| **Network engineer** | Path Checker with internet hops, topology and neighbours, the twin's A-to-B path with no packet sent, NCM compare, IP sweep, runbooks over SSH with post-quantum keys. |
| **Server and application engineer** | Root cause across SCOM, AppDynamics, Dynatrace, Datadog, Splunk and ServiceNow; past cases and what helped; Page Test for web apps. |
| **Incident and problem manager** | The AI Incident Manager opens, links and notes incidents, opens the problem ticket and calls the MIM bridge in a major outage. |
| **Team lead / manager** | Daily reports and shift handovers, escalations into ServiceNow, an audited history of who did what, dashboards to share. |
| **Security team** | Crypto posture by site with a CBOM, certificate and header checks, every action sealed in History, no write without a person. |
| **Platform / automation team** | REST API with OpenAPI 3.1, MCP server and client, A2A agents in both directions, sandboxed plugins, event forwarding to the SIEM, SQL history. |

---

Made by **Raj**. Questions: **ittoolslab1@gmail.com**. Free to use; see [TERMS.md](../TERMS.md).
