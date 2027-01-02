# OpsBot features

Everything OpsBot 1.1.68 can do, grouped by what you want to get done. Version by version: [CHANGELOG.md](CHANGELOG.md).

**Principles that hold everywhere**
- One EXE, nothing to install. Every integration is optional; only the tools you connect show, in the pages, the menu, the assistant, MCP and A2A.
- The AI and all MCP tools only **read**. Changes in a tool need a person, a preview and a click, and are verified afterwards.
- What could not be read is reported as **unknown**, never as "everything is fine".
- Logins are encrypted by Windows. Every action is in the log and in History.

---

## 1. Watch

| Feature | What it does |
|---|---|
| **Overview** | One sentence for the state, key numbers (nodes up, incidents, interfaces down, events), open incidents, node health, full volumes, busiest nodes. Refreshes every minute. |
| **Alerts** | Open alerts of every connected tool grouped into incidents with the reason; one root alert instead of forty (a down device and what is behind it or needs it in one incident, a quiet device in front named as the likely root); acknowledge or add notes (with preview); "Find root cause" and "Draft a mail" on every incident; alerts on a line of time; "In short" summary. |
| **Dashboards** | Nine ready-made (operations wall, device health, one device ...); **Pick from your tools**: tick ready tiles of one connected tool or several and see the dashboard at once with your data; your own by hand, drafted by AI, or from a chat sentence; full screen with refresh; save as one web page. |
| **AI Employee** | See section 3. |
| **Mission Control** | Every agent live: Safety check, Commander, Orchestrator, Knowledge, Planner, AI Employee and 18 specialists; a swimlane of each question; what the team knew; where the time went; groundedness of answers over time with drift after a model or prompt change. |
| **Evaluations** | Golden set of questions with what a right answer holds; scored for grounded, recall and relevance; optional AI judge; release gate; "Not right? Make it a test case" under every answer. |
| **Wall display** | For the NOC screen: one word for the state, clock, six big tiles, incidents, the live map and the AI team in turn, a ticker of today's events; *CANNOT CHECK* in red; glass or terminal look; open with `#wall`. |
| **Timeline** | Alerts, events, changes, tickets and log errors of all tools in one picture, with what happened shortly before an alert on the same device. |
| **Monitoring hygiene** | A weekly report on the monitoring itself: AppDynamics agents down or old, health rules off or with no policy, hosts with no Splunk events for 24 hours, alerts that never fired, the ten noisiest alert rules, ThousandEyes tests without an alert rule. Each part says checked, checked in part, could not check or not connected, so an empty list never hides a part that was not read. Viewers read and run it; admins set the schedule and optional mail; Excel. |
| **History** | Everything that happened, searchable, curves, Excel and CSV; optional SQL Server or PostgreSQL; every line sealed with the one before, so tampering shows. |

## 2. Investigate

| Feature | What it does |
|---|---|
| **Assistant** | Ask in your own words. The Commander picks specialists, the Orchestrator runs them in parallel, the AI writes the answer. Works without AI (you get the findings). Metric and anomaly answers come with a chart to keep as PNG, SVG or CSV; *Try asking* shows questions that work. Searches and counts SolarWinds nodes by any custom property ("How many nodes per Site?"), also without AI. Native tool calling for OpenAI, Azure OpenAI, Claude and Ollama. |
| **Steps** | One request, many steps: *"Which nodes are down, then check them in Splunk"* or a numbered list is split into steps; the devices one step finds go into the next (at most 3), each step gets its own answer, and a plan box shows them. |
| **Action cards** | Requests that change something (acknowledge, mute or unmanage, add nodes, mail, ServiceNow ticket, runbook) get a card that says exactly what would happen; its button opens the page's own confirmation, filled in. Nothing changes before the click. |
| **Every page from the chat** | *"Open the twin"*, *"where do I mute nodes?"*, *"I want to share OpsBot"*: the right page of 52 with an Open button. The assistant also reads what is in maintenance, the runbooks, the hygiene report and what the AI Incident Manager did. |
| **Follow-ups** | *"And web-02?"*, *"what about yesterday?"*, *"is it healthy?"* are read from the question before; the answer starts with *Understood as: ...*. |
| **Honest answers** | When the assistant cannot answer, it says so and offers the page that can. |
| **Evidence receipt** | Under every answer: what was read, by whom, how old; what could not be checked; where each name in the answer stands; likely cause from fixed rules. Counted by OpsBot, not written by the AI. |
| **Skills check** | Page Evaluations: 119 everyday requests in 20 skills, each with the outcome it must have (the tool, page, card, steps or follow-up); runs in a second without an AI, and in every build. |
| **Confidence and holding back** | A score per answer with the reason for every point lost; below a floor an admin chooses, the answer is held back and the draft stays one click away. |
| **Backup AI** | A second AI service answers when the main one fails, and it is said. |
| **Names hidden from online AI** | Device names, addresses, people and sites leave as stand-ins (device-0001, ip-0002) and come back real in the answer. |
| **Root Cause** | Ten hypotheses ranked by evidence (Bayesian, source-independent), five whys, no AI needed. The root cause entity of an open Dynatrace problem counts as evidence. |
| **Path Checker** | **Deep discover (Paris traceroute)**: every path through load-balancing routers, drawn with where it splits and joins and which flows took which branch; asks for administrator rights and says so when there are none; touches the firewall only if the routers' answers are blocked, and removes the rule afterwards. The normal check: the way to a host router by router with loss, delay and TCP ports; where a fault starts (own network, firewall, provider, application, target); compare with a baseline; watch every 5 minutes to daily; HTML/SVG for the ticket. |
| **Who runs each hop** | Provider, AS, prefix, country, registry record and contacts of internet hops (Team Cymru, RIPEstat, RDAP, PeeringDB); private addresses are never looked up outside. |
| **Network Map** | Links between devices with zoom and full screen; find by CDP/LLDP neighbours (live, hop by hop, through NCM or SSH); world map of sites; relations, impact and the way between two things; stored graph with new and gone links. |
| **Network Twin** | L2/L3 model from saved data only (NCM configurations, SolarWinds routing tables, NetBox, DNA Center); snapshots and diff; A-to-B path model with no packet sent; **one connection hop by hop**: a click lights only its way, a double-click (or Enter) gives both ends with their ports and live use, speed and errors, every hop with VRF, route, protocol, next hop and way out, whether the link is a single point of failure and what would be cut off, and plain advice; Ctrl+click two devices for the way between them; Esc or *Show all again* to go back; deep poll of one device through NCM, DNA Center Command Runner, a saved SSH login or a login typed for one poll. |
| **Performance** | Anomalies judged first by an allowed Dynatrace baseline tool, else against the same hour of the 14 days before, and each answer names its method; CPU and memory history; interface traffic from SolarWinds, DNA Center, Dynatrace or Datadog with a chart per interface. |
| **Is it really down?** | A device-down alert or ticket checked as an engineer does: ping (then ports), **trace route**, **uptime** by SSH (`uptime`, or `show version`) or SNMP (sysUpTime) with a saved login, the monitoring tools and the ticket's age. Verdict: false alert, restarted, slow (average over 300 ms, a setting, or a quarter lost), answers now, really down or unsure. The CI's key details and its owner from the CMDB (managed by, owned by, support group), read through the ServiceNow AI agent (A2A), a ServiceNow MCP tool or the API, whichever is there first. The note for the ticket (with every hop of the trace route) with *Write the note* and, for a false alert, *Resolve as false alert*. |
| **IP monitor** | Lists of up to 50,000 addresses (CSV with Method and Ports per device). How: ping only, smart (ping, then ports, then the monitoring tools and how old their status is), ports only, or the tools only. One state per device with a *Why*: up, down, unsure, could not check, no data; devices that a firewall hides from OpsBot but not from the tool are learned. Every 1 to 60 minutes, pings per check, wait, down after N rounds, a quick second look at down devices, the load of the last hour. *Tell me*: Teams, mail, History and the Alerts list, once or again while down. |
| **Network tools** | Ping, trace route, DNS, ports, certificates, IP sweep; "Where am I?" live map of the PC, gateway, DNS, the way out and your tools. |
| **Page Test and monitor** | A page opened like a visitor: every request with DNS, connect, TLS, server and download time; failures in clear words; certificate and five security headers; PDF, PNG, Excel; repeat every minute to daily with pictures and mail or Teams.; **how the page is built**: every server it talks to, grouped as own site, own APIs, CDN, sign-in, payment, live connections, other APIs, analytics and third parties, with requests, size, time and failures. |
| **Crypto posture** | TLS and SSH endpoints (OpsBot's own links, known devices, typed hosts, or SolarWinds devices by site, vendor, custom property or group) checked for quantum-safe key exchange (X25519MLKEM768, mlkem768x25519-sha256), certificate and host keys, old TLS and weak ciphers; Excel and CycloneDX 1.6 CBOM export; the assistant answers "which servers are not quantum-safe?". The pace is a choice (at most 5,000 endpoints, 1 to 16 at a time, pause, wait) and a scan can repeat every 1 to 30 days. Read-only, started by admins. |
| **Knowledge (RAG)** | OpsBot's articles and your documents (Word, PDF, text and Markdown files; PDFs read in the background and kept, so they are ready at once after a restart); words (BM25) and meaning (embeddings) fused by RRF; rerank by an AI in your own network; "How it works" shows every step. |

## 3. The AI Employee and the AI Incident Manager

**Node-down alerts, end to end** (AI Employee):
- Each case starts with its **plan**: the check, the way to the CI (A2A agent, MCP tool or API), how the owner is told, what happens to the ticket.
- **Initial check of every node-down alert**: *Is it really down?* is the case's first finding (on at first).
- The **note for the ServiceNow ticket** is a decision (page, Teams and mail buttons); approved by an admin, it is written by itself, and a false alert is resolved when a second check five minutes later says the same.
- **Tells the CI owner** when it is really down: the key details by a Teams flow to their chat and/or mail; *Off*, *Ask me first* or *Agentic*; once per CI in 1 to 24 hours.
- **Acts on the owner's answer** through a one-time reply link (Windows sign-in, 7 days): a work note, telling the people named, a runbook fix, planned work noted; decisions, or by itself where an admin ticks *Agentic*. Fixes are always runbooks an admin wrote.

**AI Incident Manager** (page *AI Incident Manager*, group Watch; off until an admin switches it on, every step with its own switch):
- **Opens the incident** in ServiceNow when a case of the AI Employee is not fixed in the minutes you set (0 to 1440, 15 at first), or its fix or check failed; with the findings, likely cause and devices, in the assignment group you choose.
- **No duplicates:** a new alert of the case becomes a work note on its incident.
- **Parent and child:** a case behind another case's root device is linked as its child.
- **Major outage** when at least N devices are behind one root or at least N users are affected: a **problem ticket** with its incidents linked, and the **MIM bridge**: your standing Teams meeting link, posted as a card with a *Join* button and mailed to the MIM list with a calendar invite, or a Teams meeting through a flow with the MIM list invited; *Test the bridge* shows it, also by mail.
- **Asks other tools first:** just before an incident (or a major outage's problem) it asks the allowed AI agents (A2A) and read-only MCP tools of the other tools about the device again; every answer, also one that could not be read, goes into the ticket in its own part. A switch, on at first.
- **What it did:** every incident it manages with its links, notes and the last step; the assistant can tell it too.
- Every ticket says "OpsBot AI"; it never takes its own tickets for new alerts.
- **Takes over from the AI Employee:** a case the AI Employee cannot fix is handed over with all its findings and gets its incident at once.

**Incident Gateway** (page *Incident Gateway*, group Watch; off until an admin switches it on):
- **One ticket per group** of alerts from every tool, after the wait you set; new alerts of the group become **one work note** at most every few minutes; nothing while an alert **flaps** or its device is **in maintenance** (SolarWinds muted or unmanaged, or a ServiceNow change on it).
- **Three modes:** *shadow* shows what it would do, *propose* leaves each ticket to a person's click, *auto* sends what an admin's rule in auto mode says. The mode in Settings is the most any rule may do.
- **Rules** in plain fields (tool, device, alert, severity, time window, regular expressions), with *Try an alert* before saving; priority from impact and urgency in a matrix you set.
- **Never twice:** every ticket carries its own **correlation id**; ServiceNow is asked for an open incident with it before a new one is made.
- **Limits:** tickets per hour and open at once; over a limit a ticket waits for a person, who may send it anyway. **Storm brake:** many new groups in one reading are all left for a person. Failed sends are tried again.
- **Resolve and reopen:** a ticket is resolved with your resolution code when its whole group is clear, and reopened when the alerts come back inside the reopen window.
- **Reads back from ServiceNow:** a ticket a person resolved or closed there gets nothing more from OpsBot.
- **Carries the other tickets** too, if you like: those of the AI Incident Manager, the escalation and runbooks, each with its own correlation id.
- **Noise report:** the noisiest alert groups of the last 7 days (tickets, reopens, flapping, cleared within 30 minutes, closed by a person) with a hint for a rule.
- **Compare with ServiceNow:** which of its tickets already had an open incident on the same device.

**AI Platform Admin** (page *AI Platform Admin*):
- **Health of every connected tool** (monitoring, ITSM, logs, APM, network and cloud): read only, cached and spread out; one that cannot be read says *could not check*. Check now, on a schedule, and a report to download.
- **The CMDB against the tools:** a copy of the CMDB read in small pages at a quiet time, then compared with the monitoring tools: devices **missing from monitoring** (add them with one click) and monitored devices **gone from the CMDB** (remove them with a preview).
- **Monitoring asked in words:** *"stop monitoring web-01 for 3 hours"*, *"add 10.20.9.50 to monitoring"* become a **one-click card** with a preview of the nodes; mute, unmanage, unmute and manage again in one click, removing and adding on the page with its own preview.
- **ServiceNow tickets for monitoring:** tickets of your group that ask for a monitoring change become cards; after the click it is checked again in SolarWinds and a work note goes on the ticket.
- **Manage tools:** every connected tool with its health, its calls of the last hour and the tools it gives to the assistant, MCP and A2A; *Disconnect* (keep or forget the saved details) and *Reconnect* with an admin's click, each in History; the tools not connected one click from their card.

**AI Employee**

- **Job description:** name, role, working hours, time zone, what it looks after, team rules, escalation contacts.
- **Cases:** one per incident; investigates with the specialists, runs "Can the device be reached?" and your runbooks, checks the path, writes the likely cause and next steps.
- **Follows up:** solved, back again, nobody took it, reminders and escalations.
- **Tasks:** in plain words ("Check all disks every Monday at 9 Berlin time and mail me") or from eleven ready ones.
- **Reports:** daily report, shift handover, post-mortem per case.
- **Learns:** what helped is used for similar cases. **Past-incident memory:** a new case starts with up to 2 similar cases (same device, alert or error) of the last 10 days, both a setting (0 to 90 days, 0 to 5 cases): what a person wrote helped first, OpsBot's own conclusion of a solved case marked as not confirmed.
- **Familiar or new:** each case says whether its alert is new, rare, occasional or frequent on that device (30 days) and names the alert that most often came in the 15 minutes before it.
- **Deeper detail:** cases with AppDynamics alerts get slow calls, errors by name, snapshots and violated health rules; cases with Dynatrace problems get the root cause entity, its evidence and about how many users are affected.
- **Business impact:** admins tag names as critical, high or normal; open cases are ordered by that tag, then by users affected (a place for SLO burn is reserved).
- **Evidence first:** the AI writer reads the likely cause, the Dynatrace root cause, the path check and past cases before the rest; "Root cause" is done only with a likely cause, else "No cause found". A case with a root is investigated on the root device with the checks that fit the alert.
- **Scores and honesty:** every conclusion gets a score (receipt, confidence, groundedness); one that names what no tool said becomes "AI draft, please check".
- **Looks again** when a case grows (severity rose, a device or alert joined); the slower sources are read side by side, with a time limit.
- **Right or Wrong** on solved cases: Right becomes a confirmed lesson, Wrong is never used again and offered to Evaluations; cases can be replayed in Evaluations.
- **Deep investigation** (one switch, off at first): tests its likely causes in rounds with read-only checks it picks from a fixed menu, stops when sure enough; can split two problems in one incident (a person decides); learns only from outcomes a person confirmed; safe fixes with a pre-flight check, dry run, check after 10 minutes and rollback, never without a click.
- **In pictures:** post-mortems, daily reports and handovers have time charts and pies, also in the mail.
- Every new behaviour has its own switch in the folded *Advanced* part of the job description.
- **Asks other agents:** the A2A agents of the tools behind a case (at most 3, only those an admin allowed) are asked about the device; each answer is one finding. Its page shows every agent and MCP server it can ask with a status icon.
- **ServiceNow incident on escalation** (option): when nobody takes a case in time, also an incident in ServiceNow.
- **Tells:** mail and Microsoft Teams channels, with "Open in OpsBot".
- **Troubleshoot mode:** every case from acknowledge to close in stages: root cause, checks, test, fix, verify, mail and Teams. A fix runbook runs by itself only where an admin approved it in advance (at most 3 times per case a day), with a check afterwards and a rollback.
- **Asks first:** everything else (acknowledging, notes, fixes not approved in advance) waits for a person's click: in OpsBot, or with one-time buttons in the Teams card and the mail that open OpsBot and act in that person's name.
- Works when the window is closed and can start with Windows: the box *On this PC* on the right of its page, above the live map.

## 4. Act

| Feature | What it does |
|---|---|
| **Drafts & Checks** | Change plan with impact, conflicts, risk and rollback; problem records from repeated alerts; knowledge articles from transcripts or solved tickets; mail drafts for managers or engineers; risky commands flagged. Drafts only. |
| **Runbooks** | Ping, trace, ports, DNS, certificate, SSH commands, **Read over SNMP** (system, interfaces, sysName, any OID, walk) with a saved SNMP login, approved scripts (PowerShell, Bash, Python), ask an A2A agent, a plugin, wait; rules after each step; by hand, as a task or for new alerts; "When it fails": nothing, offer a ServiceNow incident, or open one by itself. |
| **Plans** | Several checks in one click: morning check, device, site, security, before a change; your own or drafted by AI. |
| **Workflows** | Rules for alerts by similarity: mail, Teams, report or an approved script; events out by syslog (UDP/TCP/TLS), HTTP POST or Splunk HEC. |
| **Maintenance** | Mute or unmanage SolarWinds nodes now, later or repeating, in any time zone, with what you will not see; add and remove nodes (Excel/CSV lists), with **Test SNMP first** (SolarWinds tries the credentials and adds nothing) and custom properties set on each new node and read back; change log. |
| **NCM configurations** | Changes, configurations with secrets hidden, line-by-line compare, read-only commands on up to 10 devices. |
| **Compare inventories** | SolarWinds, NetBox, DNA Center and ServiceNow side by side: missing, retired but live, written differently. |

## 5. Tools

**Alert and on-call tools** (PagerDuty, Zabbix 5.0 to 7.x, Prometheus and Alertmanager, Grafana, New Relic, Nagios Core and XI, PRTG, Jira Service Management: open alerts in the one Alerts list, ready dashboard tiles, read by the AI) · **SolarWinds** (inventory, health, SWQL) · **ServiceNow** (**Check ServiceNow** with what the account may read, what works and a message for the ServiceNow admin; summary, incidents, changes, CMDB, events and alerts, problems, knowledge, flows, custom fields, records from drafts after a typed confirmation) · **Splunk** (search, saved searches, data health) · **SCOM** (summary, alerts, health) · **AppDynamics** (business transactions with slow, very slow and stalled calls and the 95th percentile, errors by name, masked snapshots, health rules and policies, nodes per tier with JVM/CLR, databases) · **ThousandEyes** · **Dynatrace** · **Datadog** · **Azure** (Monitor, Resource Health, Sentinel) · **CloudWatch** · **NetBox** · **DNA Center** · **Infoblox** · **CrowdStrike** · **Inventory** search across every tool · **Query Studio** (SQL, SWQL, SPL, ServiceNow read-only; KQL, Logs Insights, DQL, Datadog built for copying; from lists or in words).

## 6. Connect AI (MCP), other agents (A2A) and plugins

- **MCP server:** every tool has a title, the full annotation set (read-only, not destructive, idempotent, open world) and a description of every field; checked with the official MCP TypeScript SDK client. One MCP connection gives Claude Desktop, Claude Code, Cursor, VS Code, Codex and other MCP apps all **43 read-only tools** over every connected product, over stdio or HTTP with a key. Every call is visible live. MCP 2026-07-28 (server/discover; no initialize or session; version and client in each request) and 2025-06-18 with its handshake for older apps.
- **MCP client:** OpsBot uses the MCP servers of other tools (HTTP or stdio; no sign-in, a token, OAuth client credentials, or OAuth with a person's one-time sign-in, PKCE S256, the authorization server found from the MCP server itself as the MCP authorization spec says; tested with Cloudflare's hosted MCP server); it asks server/discover first and speaks 2026-07-28 where the server can, else 2025-06-18 with its session; the page shows the version per server; it lists their tools, an admin allows those marked read-only, and the assistant calls them; results are clipped, masked and written to History. **Vendor AI as specialists:** known read-only tools of the Dynatrace, Datadog, Splunk and ThousandEyes MCP servers join the Log, Application, Cause and Path specialists once allowed; the page shows which specialist uses each tool, and a server out of reach is "could not check".
- **A2A client:** OpsBot asks the AI agents of other tools (ServiceNow AI Agents and any A2A agent) by their agent card, in A2A 1.0 or 0.3 (whichever both know), or by an address and version when a team gives no card, with no sign-in, a token or OAuth client credentials; tasks that still work are followed for up to a minute. The assistant asks only agents an admin allowed; questions are marked as reading only. The page says what to ask the other team for.
- **Only your tools:** AI apps over MCP, the assistant and the REST API are offered the tools of the products you connected, with OpsBot's own.
- **A2A server:** checked with the official A2A JavaScript SDK client; the card has four skills with examples and one skill for each connected tool, security for 1.0 and 0.3, provider and documentation. Other agents read OpsBot's agent card and ask it questions with OpsBot's A2A key (made by an admin, shown once); OpsBot answers in their version through its read-only assistant.
- **Plugins:** a WebAssembly program and its JSON in the plugins folder; a runbook step, or a tool of the assistant when it only reads. Sandbox: no files, 64 MB, a fixed amount of work, the network only to its listed hosts (https), changing methods only when it says it changes. An admin approves each plugin by fingerprint; settings with secrets encrypted by Windows. "How to write a plugin" on the page, and **Download plugin template**: a README with the contract and limits, a languages table (Rust, C, Zig, AssemblyScript and TinyGo tested), starters with a commented JSON file and a build script, and a sample that reads a REST API.
- **ServiceNow tickets (option, the first plugin):** off until an admin switches it on; then OpsBot opens incidents (assignment group and category agreed with your ServiceNow team), adds work notes and lists the open tickets of a server; OAuth (Application Registry) or user and password; a Test that writes nothing; a list of what to ask the ServiceNow team for, with the reason for each.
- **Page "MCP and A2A":** an icon at the top; every MCP server, A2A agent and plugin with its status icon.

## 7. Settings, team and safety

- **Providers:** your connected tools first, the others under *Add a tool* with a search box; logins encrypted by Windows; connection health and circuit breakers; each connected tool shows its calls of the last hour and the share answered from what OpsBot had just read.
- **Manage tools** (AI Platform Admin): each connected tool with its health, calls of the last hour and the tools it gives to the assistant, MCP and A2A; *Disconnect* (keep or forget the saved details) and *Reconnect*, admins only, each in History.
- **Teams page:** every Teams channel in one place, save and test in one click, where each one is used; *Test* and *New channel* beside every channel list; ServiceNow ticket buttons on every card; the MIM bridge as a standing meeting link with a card and calendar invite, or a flow.
- **AI:** Claude, OpenAI, Azure OpenAI, compatible servers, Ollama, llama.cpp (built-in launcher), LM Studio, vLLM, Jan, Microsoft Foundry Local, or the shared Riyaan service; embeddings from a service of their own; backup AI.
- **Web server for everyone:** one click sets up IIS; Windows or OpsBot accounts (Argon2id) with optional passkeys (Windows Hello, phone, security key) as a second step; roles viewer, operator, admin; every change with the person's name.
- **Live reachability checks** (page Settings, operators and admins): off, OpsBot sends no ping, TCP or SSH check of its own anywhere; device status comes from the monitoring tools, and a device no tool knows is "No data from monitoring tools", never "down". A chip beside LIVE shows the mode; every change is in History with who and when.
- **Local database:** inside the EXE: meaning vectors, the graph of relations, devices of all tools and events with full-text search, small facts; it answers when a tool is slow or away.
- **Large estates:** SolarWinds read in pages up to 500,000 nodes and shared by every page; one reading of alerts, nodes and SCOM health shared; the same question to any tool within seconds asked once; root alerts in linear time; scans and sweeps with async network work (all ports of a host at once); the page sent with ETag and compression; at most 64 calls at once with a clear "busy".
- **REST API for scripts** (page *API for scripts*): `/api/v1` with an OpenAPI 3.1 file and a reference page at `/api/docs`; keys named per script, viewer (reads) or operator (also asks for changes), shown once and kept as a hash encrypted by Windows; change requests wait on the page until a person approves or declines them; every request in History.
- **Easy to remove:** Help → *Remove OpsBot or its logs*: delete the logs, remove OpsBot completely, or remove it but keep the settings; one click each. A sharing setup that no longer works is found at start and can be stopped with one click.
- **Easy to use:** "What do you want to do?" (tasks in words, one click to the page), grouped menu, Simple view, find a page, an Explain button on every page, live numbers.
- **Dark and light look:** a button in the top bar switches between dark, light and the Windows setting; each person keeps their own choice, and all text stays easy to read in both looks ([picture](docs/screenshots/new/16-light-look.png)).
- **Company look** (Settings, admins): the company's emblem in the top bar and on the sign-in page, and its own main and top bar colours; colours are fitted so text stays readable in the dark and the light look, and the look everyone starts with can be chosen ([picture](docs/screenshots/new/17-company-look.png)).
- **Log and problem report:** every action, error, refusal, event and tool call in the log with secrets masked; Help sends the log as a small zip to the developer.
- **Device logins** (Settings): SSH logins (the same list runbooks use) and SNMP logins, v2c with a community or v3 with SHA / SHA-256 and AES-128; encrypted by Windows, never shown again; **Test** reads the name, description and model of up to 50 addresses; **Test SNMP from this PC** when adding nodes. OpsBot only reads over SNMP.
- **SSH logins:** ML-KEM key exchange offered first; optional ssh-mldsa44-ed25519 hybrid keys (OpenSSH 10.6+) with an ed25519 key that older devices take by themselves; "Make a new key pair" makes both; device keys remembered.
- **Unusual values:** History quietly lists values of the last day that do not fit their usual hour, each with the method that judged it.
- **Demo:** an invented company with a fault you start; nothing real is touched.

