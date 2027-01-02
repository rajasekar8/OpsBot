<div align="center">

<img src="docs/screenshots/story/07-wall-terminal.png" alt="OpsBot wall display in the terminal look during an incident" width="100%">

# OpsBot

**An AI operations engineer in one Windows program.**
It reads your monitoring, ITSM, log, network and cloud tools, finds the cause of an incident, checks the network path, works on alerts by itself as an **AI Employee**, runs the ServiceNow side of an outage as an **AI Incident Manager**, keeps every tool healthy and the CMDB in step as an **AI Platform Admin**, sends one ticket per group of alerts through its **Incident Gateway**, and does what you ask in plain words, step by step, with a human in the loop for every change. It checks whether a node-down alert is real (ping, trace route, uptime), documents the ticket, tells the CI owner and acts on their answer. It shows only the tools you connect, asks each of them as little as possible, talks to the AI agents of other tools (A2A), uses their MCP servers, and grows with sandboxed plugins.

![version](https://img.shields.io/badge/version-1.1.68-22d3ee?style=flat-square)
![platform](https://img.shields.io/badge/Windows-10%20%7C%2011%20%7C%20Server%202016%2B-0b5cad?style=flat-square)
![install](https://img.shields.io/badge/install-none%20(one%20EXE)-2dd4a7?style=flat-square)
![mcp](https://img.shields.io/badge/MCP-2026--07--28%20%7C%202025--06--18%20%C2%B7%20server%20%2B%20client-7c72ff?style=flat-square)
![a2a](https://img.shields.io/badge/A2A-1.0%20%7C%200.3-e879f9?style=flat-square)
![plugins](https://img.shields.io/badge/plugins-WebAssembly%20sandbox-38bdf8?style=flat-square)
![ai](https://img.shields.io/badge/AI-cloud%20%7C%20local%20%7C%20air--gapped%20%7C%20none-f5a623?style=flat-square)
![pq](https://img.shields.io/badge/post--quantum-ML--KEM%20%7C%20ML--DSA%20%7C%20CBOM-a3e635?style=flat-square)
![integrations](https://img.shields.io/badge/integrations-22-f0556b?style=flat-square)
![incident](https://img.shields.io/badge/AI%20Incident%20Manager-agentic-ff7a59?style=flat-square)
![gateway](https://img.shields.io/badge/Incident%20Gateway-one%20ticket%20per%20group-fb923c?style=flat-square)
![platform admin](https://img.shields.io/badge/AI%20Platform%20Admin-every%20tool-60a5fa?style=flat-square)
![api](https://img.shields.io/badge/REST%20API-OpenAPI%203.1-6ee7b7?style=flat-square)
![skills](https://img.shields.io/badge/skills%20check-123%2F123-34d399?style=flat-square)

[Download](#download) · [New in 1.1](#new-in-11-an-ai-that-runs-the-incident-for-you) · [MCP and A2A](#mcp-and-a2a-in-one-minute) · [At a glance](#at-a-glance) · [Architecture](#architecture) · [Security](#security) · [Runbook](docs/RUNBOOK.md) · [Guide](docs/GUIDE.md) · [All features](FEATURES.md) · [Changelog](CHANGELOG.md)

</div>

---

## New in 1.1: an AI that runs the incident for you

| | |
|---|---|
| **Is it really down?** *(1.1.60, 1.1.64, 1.1.65)* | For a node-down alert OpsBot does what an engineer does: **ping**, ports, **trace route**, the **uptime** over SSH or SNMP, and the monitoring tools. *False alert* (up since before the alert: the tool's path or the tool is at fault), *restarted*, *slow*, *really down* or *unsure*, in one line. The note for the ServiceNow ticket is written for you, with every hop of the trace route; **Write the note** and **Resolve as false alert** are one click each. |
| **The AI Employee owns node-down alerts** *(1.1.62, 1.1.64, 1.1.66, 1.1.67)* | Each case starts with its **plan**. The check is its first finding; the CI's key details and its **owner** come from the CMDB (managed by, owned by, support group). It **tells the CI owner** by Teams chat and/or mail (*Off*, *Ask me first* or *Agentic*), and the owner **answers through a reply link**: a work note for the ticket, people to tell, a runbook to run. Each step is a decision, or happens by itself where an admin allows it. |
| **The best way for each step** *(1.1.68)* | OpsBot thinks before it reads: the CI comes from the **ServiceNow AI agent (A2A)** when one is connected, else from a ServiceNow **MCP** tool, else from the **API**, and it says which. Fixes are always runbooks an admin wrote. |
| **A smart IP monitor** *(1.1.58, 1.1.59, 1.1.61)* | Ping, then ports, then the **monitoring tools and the age of their status**: a tool that stopped polling no longer hides a dead device, a tool's broken path no longer makes a live one look down, and a firewall that lets only the tool ping is learned. How often and how hard is yours to set; changes go to **Teams, mail, History and the Alerts list**. |
| **Only your tools, everywhere** *(1.1.54)* | The Providers page puts **your connected tools first** and the others under **Add a tool** with a search box. The Overview, the menu, alert rules, the assistant, AI apps over **MCP**, the REST API and other agents over **A2A** see exactly the tools you connected: a shorter, sharper list for the AI, and an agent card that names each connected tool as a skill. |
| **Dashboards in a few clicks** *(1.1.56)* | **Pick from your tools**: tick the ready tiles of one tool or several, press **Make my dashboard**, and see it at once with your data; change it and save it. Every tool comes with ready tiles. |
| **Manage your tools** *(1.1.57)* | The **AI Platform Admin** lists every connected tool with its health, how often OpsBot asked it in the last hour, and how many tools it gives to the assistant, MCP and A2A. **Disconnect** (keeping or forgetting the saved details) and **Reconnect** with one admin click, each in History. |
| **Light on every tool** *(1.1.55)* | The same question within seconds reaches a tool **once**, whether it is asked by the Alerts page, a dashboard, the AI Employee or a person; every page asks each tool the same way, so one answer serves them all. Each tool's card shows its calls of the last hour and **how much was saved**. |
| **Eight more tools** *(1.1.52, 1.1.53)* | **PagerDuty, Zabbix (5.0 to 7.x), Prometheus and Alertmanager, Grafana, New Relic, Nagios (Core and XI), PRTG and Jira Service Management** connect with the sign-in their vendors document, and their open alerts join the Alerts page: grouping, root cause, AI Employee, rules and Teams cards. Read only. **22 tools** in all. |
| **Teams and ServiceNow, less manual work** *(1.1.48 to 1.1.51)* | A **Teams** page: every channel in one place, **save and test in one click**, and where each one is used. **Check ServiceNow** shows what the account may read, what works in OpsBot, and a ready message for your ServiceNow admin. Every Teams card gets **Open INC... in ServiceNow** buttons. The **MIM bridge** can simply be your standing Teams meeting link, sent as a card and a calendar invite, with a **Test the bridge** button. |
| **Your own look** *(1.1.47)* | **Dark or light** with one button in the top bar, or as Windows. Admins add the **company's emblem and colours** to every page and the sign-in page; colours are fitted so text stays readable in both looks. |
| **Incident Gateway** *(1.1.15)* | One door for the tickets OpsBot opens from alerts: **one ticket per group**, notes instead of duplicates, nothing while flapping or in maintenance. *Shadow* shows what it would do, *propose* leaves each ticket to a person, *auto* sends what an admin's rule says. Every ticket carries its own **correlation id**, so it is never opened twice; hourly and open limits, a **storm brake** and retries. It **resolves** the ticket when the alerts are clear, **reopens** it when they come back, reads its state back from ServiceNow and respects what a person did there. A **noise report** shows the noisiest alert groups with a hint for a rule. |
| **AI Platform Admin** *(1.1.12)* | The **health of every connected tool**, read only, cached and spread out so the tools are not burdened. Compares the **CMDB with the monitoring tools**: devices missing from monitoring and monitored devices gone from the CMDB, with the CMDB read in small pages at a quiet time. Ask in plain words to mute, unmanage or remove monitoring and get a **one-click card with a preview**; ServiceNow tickets asking for monitoring changes become cards too: done, checked in SolarWinds and noted on the ticket. |
| **AI Employee hands over** *(1.1.6)* | What the AI employee cannot fix goes to the AI Incident Manager with all its findings, which opens the incident at once. |
| **AI Incident Manager** | Opens the ServiceNow incident when an alert is not fixed in time, writes new alerts as work notes instead of duplicates, links children to their root, and in a major outage opens the problem ticket and calls the **MIM bridge** in Teams. Before each ticket it asks the other tools' **AI agents (A2A)** and **MCP tools** again and puts every answer in it. Fully agentic, every step with its own switch. |
| **Ask once, it does the steps** | *"Which nodes are down, then acknowledge them"* becomes a plan: step 1 reads, step 2 gets an **action card** with exactly what would happen, one click and it is done. |
| **Every page from the chat** | *"Open the twin"*, *"where do I mute nodes?"*, *"I want to share OpsBot"*: the right page of 48, with an Open button. |
| **Understands follow-ups** | *"And web-02?"*, *"what about yesterday?"*, *"is it healthy?"*: read from the question before, with an *Understood as* line so you see how. |
| **Skills check** | 119 everyday requests in 20 skills, each with the outcome it must have, run in a second on the Evaluations page. **100 % handled right.** |
| **Network twin, hop by hop** | Click a connection to light only its way; double-click for every hop, both ends with live ports, and whether it is a **single point of failure**. |
| **REST API for scripts** | `/api/v1` with an **OpenAPI 3.1** file and a reference page; API keys read or ask, and a change a script asks for waits for a person. |
| **Device logins** | SSH and SNMP logins saved once in **Settings** (SNMP v2c, or v3 with SHA / SHA-256 and AES-128), used by runbooks, neighbour discovery and **Test SNMP from this PC** when adding nodes. Encrypted by Windows, never shown again. |
| **One click to remove** | Help removes the logs, OpsBot completely, or OpsBot but not its settings. |

<table>
<tr>
<td width="50%"><img src="docs/screenshots/new/24-is-it-really-down.png" alt="Is it really down?"><br><b>Is it really down?</b>: ping, ports, the tools, the CI and its owner; the note for the ticket</td>
<td width="50%"><img src="docs/screenshots/new/26-tell-the-ci-owner.png" alt="The AI Employee asks to tell the CI owner"><br><b>Tell the CI owner</b>: the AI Employee found it really down and asks before it tells the owner</td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/new/18-pick-from-your-tools.png" alt="Dashboard made from ticked tiles"><br><b>Pick from your tools</b>: ticked tiles of Zabbix and PRTG, shown at once with their data</td>
<td width="50%"><img src="docs/screenshots/new/19-manage-tools.png" alt="Manage tools in AI Platform Admin"><br><b>Manage tools</b>: health, calls of the last hour and what each tool gives; Disconnect or Reconnect</td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/new/10-incident-gateway.png" alt="Incident Gateway"><br><b>Incident Gateway</b>: one ticket per group, opened and resolved by a person's click, every step in the outbox</td>
<td width="50%"><img src="docs/screenshots/new/12-platform-admin-health.png" alt="AI Platform Admin"><br><b>AI Platform Admin</b>: the health of every connected tool at a glance</td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/new/01-ai-incident-manager.png" alt="AI Incident Manager"><br><b>AI Incident Manager</b>: what it does by itself, the incident it opened, and every step it took</td>
<td width="50%"><img src="docs/screenshots/new/02-assistant-action-card.png" alt="Action card in the assistant"><br><b>Action card</b>: the assistant prepares the change, you click</td>
</tr>
<tr>
<td><img src="docs/screenshots/new/04-twin-connection-analysis.png" alt="Network twin connection analysis"><br><b>One connection, analysed</b>: both ends, live ports, what fails with it</td>
<td><img src="docs/screenshots/new/05-twin-way-hop-by-hop.png" alt="Network twin way hop by hop"><br><b>The way between two devices</b>, every hop and what happens there</td>
</tr>
</table>

More pictures of 1.1 in [See it working](#new-in-11-in-pictures).

## At a glance

| Capability | What it means |
|---|---|
| **Multi-agent AI** | A Commander routes each question to 19 specialist agents that read 22 tools **in parallel**; an Orchestrator puts their findings on one board; the AI writes the answer with native, read-only tool calls. |
| **Hybrid RAG, no vector server** | Keyword search (BM25) and meaning search (embeddings, cosine) fused by Reciprocal Rank Fusion, then reranked by a local model. Vectors live **inside** OpsBot's own database: nothing to install or run. A glass box shows why each passage was chosen. |
| **Embeddings your way** | From the same AI service that answers, or from a **separate embedding service and model** (Ollama, llama.cpp, any OpenAI-compatible server, Azure OpenAI). Unchanged passages are never embedded twice. |
| **Any AI, or none** | Anthropic Claude, OpenAI, Azure OpenAI, or local models: Ollama, llama.cpp (OpsBot can start it), LM Studio, vLLM, Jan and **Microsoft Foundry Local** (GPU or NPU of the PC). Root cause, path analysis and the agents' findings also work **with no AI at all**. |
| **Air-gapped** | With a local model nothing leaves your network: no cloud AI, no telemetry, no update calls. |
| **Trustworthy answers** | Every answer has an evidence receipt counted by the program (what was read, what could not be read, how old it was), a confidence score with a floor that holds weak answers back, a backup AI, golden-set **evaluations** with an optional AI judge and a release gate. |
| **Is it really down?** | Ping, ports, trace route, the uptime over SSH or SNMP, the monitoring tools and the ticket's age give one verdict: false alert, restarted, slow, really down or unsure. The CI and its owner from the CMDB, read through the ServiceNow AI agent (A2A), a ServiceNow MCP tool or the API. The note for the ticket, with *Write the note* and *Resolve as false alert*. |
| **Smart IP monitor** | Up to 50,000 addresses checked by ping, by ports, by the monitoring tools (with the age of their status) or by all three, each with a *Why*; learns devices a firewall hides from OpsBot; tells Teams, mail, History and the Alerts list. |
| **AI Employee** | Watches alerts, opens one case per incident and works it: **node-down alerts** start with *Is it really down?*, the note for the ticket and telling the CI owner (who can answer through a reply link); acknowledge → root cause → sign in and check → test → fix → verify → tell → close. It fixes by itself only where an admin approved that fix in advance, at most 3 times a day per device, with a check and a rollback. **Past-incident memory**: a new case starts with up to 2 similar cases of the last 10 days (both a setting) and what helped then. It asks the A2A agents of the tools behind a case. |
| **AI Incident Manager** | **Agentic ITSM.** When an alert is not fixed in the minutes you set, OpsBot opens the ServiceNow incident with its findings; new alerts of the same problem become **work notes, never duplicates**; incidents behind a failed root are linked as **children**; a **major outage** (many devices or many users) gets a **problem ticket** and a **MIM bridge**: a Teams meeting through a flow, the MIM list invited. Before each ticket it asks the other tools' **AI agents (A2A)** and **MCP tools** again, and every answer goes into the ticket in its own part. Off until an admin switches it on; each step has its own switch; every ticket says "OpsBot AI". |
| **An assistant that gets things done** | One sentence, many steps: requests are split, what step 1 finds feeds step 2, and each step is answered. Changes come as **action cards** (acknowledge, mute, add nodes, mail, ticket, runbook) that show exactly what would happen. **Every one of 52 pages** is one sentence away. **Follow-ups** are understood from the question before. When it cannot answer, it says so and opens the page that can. |
| **Deep investigation** | The AI Employee tests its likely causes in rounds: it picks the read-only check that best separates them **from a fixed, numbered menu** (the AI never writes a command), stops when sure enough, splits two problems in one incident, learns only from outcomes a person confirmed, and proposes **safe fixes** with pre-flight, dry run, a check after 10 minutes and rollback. |
| **Charts everywhere** | Metric and anomaly answers come with a chart to keep as PNG, SVG or CSV; post-mortems, daily reports and handovers have time charts and pies, also in the mail. |
| **MCP server** | Up to 44 read-only tools, those of the tools you connected, over **stdio** or **streamable HTTP** (local, own key) for Claude Desktop, Claude Code, Cursor, VS Code and Codex. One click adds OpsBot to their settings. Speaks **MCP 2026-07-28** (server/discover, no handshake or session, version in each request) and **2025-06-18** for older apps. |
| **MCP client** | OpsBot also **uses the MCP servers of other tools** (any MCP server, over HTTP or stdio): it lists their tools, an admin allows the read-only ones, and the assistant calls them; new vendor tools appear without new connector code. Each server has a status icon and the MCP version agreed with it (2026-07-28, or 2025-06-18 for older servers). |
| **A2A, agent to agent** | OpsBot asks the **AI agents of other tools** (ServiceNow AI Agents and any other A2A agent) in plain language and puts their answers into its own story; it reads each agent card and speaks **A2A 1.0 or 0.3**, whichever both know, with a token or **OAuth client credentials**; an agent shared only by its address and version works too. Other agents can ask OpsBot too, with OpsBot's own A2A key; its agent card names each connected tool as a skill. Questions only read and are written to History. |
| **Plugins** | A team adds a runbook step or a tool **without a new OpsBot**: a **WebAssembly** program and its JSON in the plugins folder, run in a **sandbox** (no files, 64 MB, a fixed amount of work, the network only to its listed hosts). An admin approves each plugin by its **fingerprint**; a changed file needs the approval again. **Download plugin template** gives a team the contract, the limits and tested starters in Rust, C, Zig, AssemblyScript and TinyGo. |
| **ServiceNow tickets (option)** | Off by default. Switched on, OpsBot opens an incident when a runbook fails or a case is escalated (a click, or approved in advance), in the agreed assignment group and category, adds work notes, and shows the open tickets of a server. The page says exactly what to ask your ServiceNow team for. |
| **Decisions from Teams and mail** | Cards and mails with one-time buttons (expire, single use, signed-in person acts); Microsoft Entra is optional, not needed. |
| **Push to other systems** | Every event (alerts, cases, changes, audits, path checks) to **syslog** (UDP, TCP, TLS), an **HTTP webhook** or **Splunk HEC**, with a bounded queue and retries. Mail by SMTP, Teams by channel. |
| **External databases** | History optionally kept in **SQL Server or PostgreSQL** (tables made by OpsBot). **SQL Studio** reads SQL Server and PostgreSQL databases with one checked SELECT at a time, inside a transaction that is always undone. |
| **Network intelligence** | Path Checker hop by hop with TCP ports and who runs each internet hop · topology by CDP/LLDP · **network twin** (L2/L3 model from saved configs and tables, snapshots, diff, A-to-B path with no packet sent) · relations graph and impact · **one connection hop by hop**: click to light its way, double-click for every hop, live ports and single point of failure. |
| **Web pages** | Page Test opens a page like a visitor (headless Edge): every request with DNS, connect, TLS, server and download time, **how the page is built** (own APIs, CDN, sign-in, payment, analytics, third parties), certificate and security headers; Page Monitor repeats it on a schedule. |
| **Post-quantum readiness** | **Crypto posture** scan of TLS and SSH endpoints: key exchange (X25519MLKEM768, mlkem768x25519-sha256), certificate and host keys, old TLS and weak ciphers, exported as a **CycloneDX 1.6 CBOM**; by **site, vendor, custom property or group**, with a pace you choose and a scan that **repeats** every few days. SSH logins offer ML-KEM key exchange first and use **ssh-mldsa44-ed25519** hybrid keys with an **automatic ed25519 fallback** for devices older than OpenSSH 10.6. |
| **Team console** | Optional IIS mode: one https address for everybody, Windows sign-in or OpsBot accounts with **passkeys**, roles viewer / operator / admin checked on every action. |
| **Built for large estates** | Root alerts in linear time (articulation points, Tarjan) for 20,000 devices; SolarWinds read in **keyset pages** up to 500,000 nodes and shared by every page; alerts, nodes and SCOM health read once and shared; **the same question to any tool within seconds is asked once**, with the calls of each tool counted; **async I/O** for scans and sweeps (hundreds of connections on one thread); a **local store** inside OpsBot with **full-text trigram search** for devices and events; compressed twin snapshots; the page cached by ETag and compressed. |
| **REST API for scripts** | `/api/v1` with an **OpenAPI 3.1** description and a reference page at `/api/docs`. Viewer keys read, operator keys may ask for a change, which waits on the page *API for scripts* until a person approves it. |
| **One file, one click** | One EXE. No runtime, no database server, no agent on the devices. Keeps working with the window closed and can start with Windows. **Help removes it in one click**: the logs, everything, or everything but the settings. |

## Why OpsBot

Operations teams switch between a dozen consoles to answer one question: *what is broken, why, and what do I do now?* OpsBot puts one brain in front of all of them, and shows its work.

**One EXE · 22 integrations · 19 specialist agents · 44 MCP tools · A2A in both directions · 52 pages one sentence away · an AI Employee and an AI Incident Manager that work while you sleep, and never change a system without a person.**

## Download

Get **`opsbot.exe`** from the [latest release](../../releases/latest) (also in [`download/`](download/)) and start it. Nothing to install.

```powershell
# Verify the download (the value must match opsbot.exe.sha256)
Get-FileHash .\opsbot.exe -Algorithm SHA256
```

- Windows 10, 11 or Server 2016 and later, 64-bit, with Microsoft Edge WebView2 (part of Windows 11 and current Windows 10).
- Windows SmartScreen may ask on the first start: choose **More info → Run anyway**, after checking the hash.
- **Try it safely first:** `opsbot.exe --demo` opens an invented company with 41 devices in three cities and a fault you start yourself. Nothing real is touched.

## MCP and A2A in one minute

**Use OpsBot from Claude Desktop, Cursor and other MCP apps (stdio).** Add this to the app's MCP settings (Claude Desktop: `claude_desktop_config.json`; Cursor: `~/.cursor/mcp.json`), or press the app's button on OpsBot's *Connect AI* page:

```json
{ "mcpServers": { "opsbot": { "command": "C:\\Tools\\opsbot.exe", "args": ["--mcp-stdio"] } } }
```

Claude Code: `claude mcp add opsbot -- "C:\Tools\opsbot.exe" --mcp-stdio` · VS Code (`.vscode/mcp.json`): `{ "servers": { "opsbot": { "type": "stdio", "command": "C:\\Tools\\opsbot.exe", "args": ["--mcp-stdio"] } } }`

**MCP 2026-07-28 over streamable HTTP: no handshake, no session.** Port and key are on the *Connect AI* page:

```bash
curl -s http://127.0.0.1:PORT/mcp -H "Authorization: Bearer KEY" \
  -H "MCP-Protocol-Version: 2026-07-28" -H "Mcp-Method: tools/list" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{"_meta":{
        "io.modelcontextprotocol/protocolVersion":"2026-07-28",
        "io.modelcontextprotocol/clientCapabilities":{}}}}'
```

Clients on 2025-06-18 get the usual `initialize` handshake and session. Every tool comes with a title, an input schema with every field described, and `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: true`.

**Ask OpsBot from another AI agent (A2A 1.0 or 0.3).** An admin makes OpsBot's A2A key on the page *MCP and A2A*:

```bash
curl -s https://opsbot.example.com/.well-known/agent-card.json      # skills, security, interfaces 1.0 and 0.3
curl -s https://opsbot.example.com/a2a -H "X-OpsBot-A2A-Key: KEY" -H "A2A-Version: 1.0" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"SendMessage","params":{"message":{"messageId":"m1","role":"ROLE_USER","parts":[{"text":"Which alerts are open on the core switches?"}]}}}'
```

**Let OpsBot use other tools.** On the page *MCP and A2A*: add any MCP server (HTTP or stdio; OpsBot asks `server/discover` first and speaks 2026-07-28 where it can), add A2A agents by their card (or address and version), and drop sandboxed WebAssembly plugins into the plugins folder. Hosted MCP servers that want OAuth work too: OpsBot finds the vendor's authorization server from the MCP server itself (MCP authorization spec), with **client credentials** or a **one-time sign-in by a person** (PKCE S256, the token kept for that server only and renewed by itself).

**Use OpsBot from your own scripts (REST API).** An admin makes a key on the page *API for scripts*; the reference is at `/api/docs`, the OpenAPI 3.1 file at `/api/v1/openapi.json`:

```bash
curl -s https://opsbot.example.com/api/v1/alerts?minutes=60 -H "X-OpsBot-Key: obk_..."        # open alerts
curl -s https://opsbot.example.com/api/v1/nodes?by=vendor  -H "X-OpsBot-Key: obk_..."        # devices per vendor
curl -s https://opsbot.example.com/api/v1/requests -H "X-OpsBot-Key: obk_..." -H "Content-Type: application/json" \
  -d '{"action":"acknowledge","alerts":[2],"note":"planned work","reason":"change window"}'   # waits for a person
```

**See it working.** The MCP server and A2A agent in these pictures are built with the official MCP and A2A SDKs; the 2026-07-28 server is a second OpsBot. OAuth sign-in was also tested for real against Cloudflare's hosted MCP server:

| | |
|---|---|
| ![MCP server and A2A agent connected](docs/screenshots/key/16-mcp-a2a-connected.png) **MCP, newest and older side by side**: one server on MCP 2026-07-28 (no handshake, no session) and one on 2025-06-18, each with the version agreed; only read-only tools can be ticked | ![An A2A agent answers](docs/screenshots/key/17-a2a-agent-answers.png) **A2A 1.0 and 0.3**: one agent found by its card (1.0), one given only by address and version (0.3); both answer a read-only question |
| ![OAuth sign-in for an MCP server](docs/screenshots/key/18-mcp-oauth-sign-in.png) **Sign-in per server**: none, a token, OAuth client credentials, or OAuth with a person's one-time sign-in; secrets kept encrypted, never shown again | ![Connect AI apps](docs/screenshots/key/19-connect-ai-apps.png) **OpsBot as an MCP server**: one click for Claude Desktop, Cursor and VS Code; the command for Claude Code and Codex; every tool read-only |

**Checked against the official SDKs**, in both directions:

| | OpsBot as client | OpsBot as server |
|---|---|---|
| MCP: TypeScript SDK 1.32.3 | uses an SDK server's tools (version agreed: 2025-06-18, which that SDK speaks) | the SDK client lists every tool and calls them |
| A2A: JavaScript SDK 1.3.0 | asks an SDK agent in A2A 1.0 and 0.3 | the SDK client reads OpsBot's card and sends it a message |

## Architecture

Views of one program: the overview, what goes in and out, the guardrails, the AI and knowledge, security with post-quantum cryptography, then how a question, retrieval and the AI Employee work, and the 1.1 flows: the assistant that acts, the AI Incident Manager, deep investigation, the twin hop by hop, the REST API, the life of the EXE, the device logins, the Incident Gateway and the AI Platform Admin; then what is new since 1.1.48: only your tools everywhere, light on every tool, dashboards from ticked tiles, Teams with ServiceNow; and since 1.1.58: is it really down, the AI Employee with the CI owner, the smart IP monitor, and the best way for each step.

### 1. Overview

```mermaid
flowchart LR
    IN["Interfaces<br/>desktop window · team console (IIS)<br/>MCP server · A2A server · REST API<br/>Teams and mail buttons"]
    G["Guardrails<br/>sign-in and roles · prompt-injection checks<br/>read-only validators · secret masking<br/>name stand-ins · change control"]
    B["Brain<br/>Commander · Orchestrator · 19 specialists<br/>root cause · deep investigation<br/>AI Employee · AI Incident Manager<br/>is it really down · smart IP monitor<br/>steps · action cards · runbooks<br/>network twin · page test · crypto posture"]
    X["Reach<br/>MCP client · A2A client<br/>WebAssembly plugins (sandbox)"]
    K["Knowledge and AI<br/>BM25 + vectors · RRF · rerank<br/>cloud, local or no AI"]
    T["Your tools<br/>22 integrations, only those you connect<br/>devices over SSH · SQL Server · PostgreSQL"]
    O["Out<br/>SMTP mail · Microsoft Teams with ticket buttons<br/>MIM bridge · syslog · HTTP · Splunk HEC<br/>CBOM · Excel · PDF"]
    D[("Data on the PC<br/>database + vectors + full-text<br/>sealed history · secrets encrypted by Windows")]
    A2[["Other tools' AI agents<br/>and MCP servers"]]
    IN --> G --> B
    B <--> K
    B <--> X
    X -->|read, checked| A2
    B -->|read, checked| T
    B --> O
    B --> D
```

### 2. Integrations: what goes in and what goes out

```mermaid
flowchart LR
    subgraph READ["Read from (each optional)"]
        direction TB
        M["Monitoring and APM<br/>SolarWinds NPM · NCM · SWQL<br/>Microsoft SCOM · AppDynamics<br/>Dynatrace · Datadog · ThousandEyes"]
        I["ITSM and logs<br/>ServiceNow ITSM · CMDB · events<br/>Jira Service Management<br/>Splunk search"]
        AL["Alerts and on-call<br/>PagerDuty · Zabbix · Nagios · PRTG<br/>Prometheus · Alertmanager · Grafana<br/>New Relic"]
        N["Network and IPAM<br/>NetBox · Cisco DNA Center · Infoblox"]
        C["Cloud and security<br/>Azure Monitor · Resource Health · Sentinel<br/>Amazon CloudWatch · CrowdStrike"]
        S["Devices over SSH<br/>runbooks · CDP/LLDP discovery<br/>deep poll for the twin"]
        Q["Databases<br/>SQL Server · PostgreSQL<br/>read-only SQL Studio"]
        W["Web pages<br/>headless Edge page test<br/>page monitor"]
        AG["AI agents (A2A 1.0 / 0.3)<br/>ServiceNow AI Agents<br/>any A2A agent"]
        MS["MCP servers of other tools<br/>over HTTP or stdio"]
        PL["Plugins<br/>WebAssembly · own hosts only"]
    end

    OB(("OpsBot"))

    subgraph SEND["Send to"]
        direction TB
        MAIL["SMTP mail<br/>reports · alerts · one-time action buttons"]
        TEAMS["Microsoft Teams<br/>channel cards · decision buttons<br/>Open in ServiceNow · MIM bridge<br/>Entra optional"]
        PUSH["Event push<br/>syslog UDP · TCP · TLS<br/>HTTP webhook · Splunk HEC"]
        HDB["History database<br/>SQL Server · PostgreSQL"]
        MCPC["MCP clients<br/>Claude Desktop · Claude Code<br/>Cursor · VS Code · Codex"]
        A2S["Other AI agents<br/>ask OpsBot over A2A<br/>with OpsBot's key"]
        SNT["ServiceNow incidents (option)<br/>runbook failed · case escalated<br/>work notes"]
        EXP["Files<br/>Excel · CSV · PDF · PNG<br/>CycloneDX 1.6 CBOM"]
        WR["Changes, only after a click<br/>or an admin's approval in advance<br/>mute · unmanage · acknowledge · runbook fixes"]
    end

    READ --> OB --> SEND
```

### 3. Guardrails: every step is checked

```mermaid
flowchart TB
    U["Person, alert or AI app"] --> A["Sign-in and role<br/>Windows or account + passkey<br/>viewer · operator · admin per action"]
    A --> IG["Question guard<br/>prompt injection refused<br/>passwords and keys masked"]
    IG --> CMD["Commander picks specialists"]
    CMD --> R["Resilience<br/>5 calls per tool · one answer shared<br/>circuit breaker · call budget"]
    R --> V["Read-only validators<br/>SWQL · SQL · SPL · ServiceNow<br/>write verbs refused before sending"]
    V --> TLS["Connection checks<br/>certificate remembered and compared<br/>SSH host keys pinned"]
    CMD --> EXT["Outside helpers<br/>MCP tools an admin allowed (read-only)<br/>A2A agents an admin allowed<br/>plugins approved by fingerprint, sandboxed"]
    EXT --> TLS
    TLS --> TOOLS[("Your tools")]
    TOOLS --> DG["Data guard<br/>orders hidden in tool data removed"]
    DG --> AL["Name stand-ins<br/>device-0001, ip-0002 for online AI"]
    AL --> AI["AI model"]
    AI --> OG["Answer guard<br/>names and numbers not in the data flagged<br/>secrets masked again"]
    OG --> EV["Evidence receipt and confidence<br/>counted by OpsBot, not by the AI"]
    EV -->|above the floor| ANS["Answer"]
    EV -->|too weak| HOLD["Held back, says what is missing"]
    AI -. proposes a change .-> CH["Change control<br/>preview · click or pre-approved<br/>max 3 a day per device · verify · roll back"]
    A & IG & V & OG & CH --> LOG[["Audit log and sealed history<br/>every action with who and how it ended"]]
```

### 4. AI and knowledge

```mermaid
flowchart LR
    subgraph MODELS["Models (your choice)"]
        direction TB
        CL["Cloud<br/>Anthropic Claude · OpenAI<br/>Azure OpenAI"]
        LO["Local / air-gapped<br/>Ollama · llama.cpp · LM Studio<br/>vLLM · Jan · Foundry Local"]
        NO["No AI<br/>rules and findings only"]
    end
    subgraph RAG["Knowledge"]
        direction TB
        BM["BM25 words"]
        EM["Embeddings<br/>same AI or a separate model"]
        VS[("Vector index<br/>inside opsbot.db")]
        F["RRF fusion · local rerank<br/>glass box"]
        RG["Relations graph"]
    end
    subgraph TRUST["Trust"]
        direction TB
        BK["Backup AI"]
        J["AI judge · golden-set evaluations<br/>release gate · drift"]
        CF["Confidence floor"]
    end
    EM --> VS
    BM --> F
    VS --> F
    F --> MODELS
    RG --> MODELS
    MODELS --> TRUST
```

### 5. Security and post-quantum cryptography

```mermaid
flowchart LR
    subgraph ID["Identity"]
        direction TB
        WIN["Windows sign-in through IIS"]
        ACC["OpsBot accounts<br/>Argon2id · lockout"]
        PK["Passkeys<br/>Windows Hello · phone · security key<br/>ES256 · EdDSA · RS256"]
        SES["Sessions<br/>https-only cookie · time-outs"]
    end
    subgraph TR["Connections"]
        direction TB
        PIN["TLS certificate pinning<br/>before any password"]
        KEX["SSH key exchange<br/>mlkem768x25519-sha256 first"]
        MLDSA["SSH hybrid login keys<br/>ssh-mldsa44-ed25519 (opt-in)<br/>ed25519 fallback by itself"]
        HK["SSH host keys remembered"]
    end
    subgraph PQ["Post-quantum readiness"]
        direction TB
        SCAN["Crypto posture scan<br/>TLS: X25519MLKEM768 offered<br/>SSH: method lists<br/>by site or group · repeats"]
        VER["Verdict per endpoint<br/>quantum-safe · key exchange safe<br/>not quantum-safe · could not check"]
        CBOM["CycloneDX 1.6 CBOM<br/>Excel · assistant · MCP"]
    end
    subgraph DATA["Data protection"]
        direction TB
        DP["Secrets encrypted by Windows (DPAPI)"]
        MASK["Masking in logs, AI data, reports"]
        SEAL["History sealed line by line"]
        LOC["Local server on 127.0.0.1<br/>key never in the page"]
        SBX["Plugin sandbox<br/>no files · 64 MB · fixed work<br/>listed hosts only"]
        A2K["A2A key for other agents<br/>made by an admin, shown once"]
    end
    SCAN --> VER --> CBOM
```

### 6. How one question is answered

```mermaid
sequenceDiagram
    autonumber
    actor U as Engineer
    participant S as Safety check
    participant C as Commander
    participant O as Orchestrator
    participant X as Specialists (parallel)
    participant K as Knowledge (RAG)
    participant A as AI model
    U->>S: Why is the web shop down?
    S->>C: question is safe (credentials masked)
    C->>O: alerts, change, network, web specialists
    O->>X: read SolarWinds, ServiceNow, Splunk ... at once
    X-->>O: findings + what could NOT be read
    O->>K: articles and your runbooks
    K-->>O: BM25 + vectors → RRF → local rerank
    O->>A: briefing (names can be replaced by stand-ins)
    A-->>O: answer (may call read-only tools natively)
    O-->>U: answer + evidence receipt + confidence score
```

### 7. Retrieval in detail

```mermaid
flowchart LR
    Q[Question] --> B[BM25 over passages]
    Q --> E[Embedding<br/>same AI or own model]
    E --> V[Nearest vectors<br/>cosine]
    B --> F["Reciprocal Rank Fusion<br/>score = sum of 1 / (60 + rank)"]
    V --> F
    F --> R["Rerank by a local model<br/>(optional)"]
    R --> G{Confidence floor}
    G -->|enough| L[AI answer with sources]
    G -->|too weak| H[Held back: says what is missing]
```

### 8. The AI Employee in Troubleshoot mode

```mermaid
stateDiagram-v2
    [*] --> Acknowledge: alert opens a case
    Acknowledge --> Memory: similar cases of the last days
    Memory --> RootCause: what helped then, A2A agents asked
    RootCause --> Check: sign in, read-only commands
    Check --> Test
    Test --> Fix: proposal with runbook
    Fix --> WaitForPerson: not approved in advance
    WaitForPerson --> Fix: button in Teams, mail or OpsBot
    Fix --> Verify: fix ran
    Fix --> Tell: could not run, a new proposal
    Verify --> Rollback: check says problem
    Verify --> Tell: fine
    Verify --> Tell: could not check, never shown as fine
    Rollback --> Tell
    Tell --> Close
    Close --> [*]
```

### 9. Ways to run it

```mermaid
flowchart LR
    A[Desktop<br/>one person, one window] --- B[Team console<br/>IIS · roles · passkeys]
    B --- C[MCP<br/>for AI apps and IDEs]
    C --- D[Air-gapped<br/>local model, no internet]
```

### 10. OpsBot in the middle: MCP, A2A and plugins

```mermaid
flowchart LR
    subgraph ASK["Ask OpsBot"]
        direction TB
        AIA["AI apps and IDEs<br/>over MCP (stdio, HTTP)"]
        AGO["Other AI agents<br/>over A2A, with OpsBot's key"]
        PPL["People<br/>window · console · Teams · mail"]
    end
    OB(("OpsBot<br/>read-only assistant<br/>AI Employee"))
    subgraph USE["OpsBot asks"]
        direction TB
        AGT["A2A agents<br/>card read · version 1.0 or 0.3 chosen<br/>token or OAuth client credentials"]
        MCS["MCP servers<br/>tools listed · read-only ones allowed<br/>results clipped and masked"]
        PLG["Plugins<br/>WebAssembly sandbox<br/>approved by fingerprint"]
        RST["Built-in connectors<br/>REST, SWQL, SPL, SQL"]
    end
    ASK --> OB --> USE
```

The assistant, AI apps over MCP and the REST API are offered the tools of the products you connected, together with OpsBot's own; OpsBot's agent card names each connected tool as a skill for other agents. The assistant chooses among those connectors, the MCP tools and A2A agents an admin allowed, and the approved plugins that only read. A plugin that changes something runs only where a person clicks or an admin allowed it in the runbook.

### 11. Built for scale: techniques inside

```mermaid
flowchart TB
    subgraph READ["Reading large tools"]
        direction TB
        KP["Keyset paging<br/>WHERE key > last · 5,000 a page<br/>up to 500,000 nodes"]
        SH["Shared readings<br/>alerts 45 s · nodes 5 min · SCOM 2 min<br/>Refresh reads again"]
        ONE["One answer per question<br/>same question within seconds asked once<br/>also questions that go as POST<br/>calls of each tool counted"]
        LIM["Row limits added to queries<br/>SWQL TOP · SPL head · time window"]
    end
    subgraph THINK["Working it out"]
        direction TB
        TJ["Root alerts by articulation points<br/>Tarjan, linear time"]
        IDX["Device index<br/>names and addresses, few lookups"]
        MEM["Past-incident memory<br/>similarity + same device, last N days"]
    end
    subgraph NET["Network work"]
        direction TB
        AIO["Async I/O<br/>scans and sweeps: hundreds of<br/>connections on one thread"]
        PNG["Ping rounds<br/>128 at once, retry only the silent"]
    end
    subgraph STORE["Keeping it"]
        direction TB
        SQ[("Database on the PC<br/>devices + events with full-text<br/>search · facts · vectors")]
        ZS["Twin snapshots compressed<br/>shared in memory, not copied"]
        WEB["Page files with ETag<br/>304 when unchanged · compressed"]
    end
    READ --> THINK --> STORE
    NET --> STORE
```

### 12. The assistant: from one sentence to done

```mermaid
flowchart TB
    Q["You ask in your own words<br/>'which nodes are down, then acknowledge them'"] --> F{"A follow-up?<br/>'and web-02?' · 'what about yesterday?'"}
    F -->|yes| U["Understood as: the whole question<br/>shown above the answer"] --> K
    F -->|no| K{"What is asked?"}
    K -->|a page| PG["Page card<br/>48 pages · Open button"]
    K -->|several parts| ST["Steps<br/>devices found in step 1 go into step 2"]
    K -->|a question| RD["Specialists read in parallel<br/>evidence · confidence · chart"]
    K -->|a change| AC["Action card<br/>exactly what would happen"]
    ST --> RD
    ST --> AC
    AC --> H{"A person clicks"}
    H -->|yes| DO["Done in the tool<br/>change log · checked afterwards"]
    H -->|no| NO["Nothing changes"]
    RD -.->|no answer possible| HON["Says so plainly<br/>and offers the page that can"]
```

### 13. The AI Incident Manager

```mermaid
flowchart TB
    A["Alerts and<br/>AI Employee cases"] --> T{"Fixed within<br/>X minutes?"}
    T -->|yes| OK["Closed by the AI Employee<br/>no ticket noise"]
    T -->|no| D{"Its OpsBot AI<br/>incident open?"}
    D -->|yes| WN["New alerts become<br/>work notes · no duplicates"]
    D -->|no| INC["Opens the ServiceNow incident<br/>findings · likely cause · devices"]
    INC --> PC{"Behind a<br/>failed root?"}
    PC -->|yes| CH["Linked as a child<br/>of the root's incident"]
    PC -->|no| M{"Major outage?<br/>many devices · many users"}
    CH --> M
    M -->|yes| PRB["Problem ticket<br/>incidents linked to it"] --> BR["MIM bridge<br/>Teams meeting through a flow<br/>MIM list invited"]
    M -->|no| WN
```

### 14. Deep investigation: test, do not guess

```mermaid
flowchart TB
    H["Likely causes<br/>ranked from evidence"] --> PICK["AI picks the check that best<br/>separates them · a menu number,<br/>never a command"]
    PICK --> RUN["Read-only check runs"]
    RUN --> UPD["Causes weighed again<br/>upstream only · time order · self-checks"]
    UPD --> S{"Sure enough?"}
    S -->|not yet, budget left| PICK
    S -->|yes| FIX["Safe-fix plan<br/>pre-flight · dry run · check after 10 min · rollback"]
    FIX --> P{"A person clicks"}
    P --> L["Outcome confirmed<br/>learned for next time"]
```

### 15. Network twin: one connection, hop by hop

```mermaid
flowchart LR
    C["Click a connection"] --> L["Only its way is lit<br/>both devices · zoom to fit"]
    L --> DC["Double-click<br/>or Enter"] --> AN{"Analysis"}
    AN --> E["Both ends<br/>ports · live use, speed and errors"]
    AN --> HP["Every hop<br/>device · VRF · route · protocol · next hop · way out"]
    AN --> SP["Single point of failure?<br/>what would be cut off, or the other way"]
    AN --> ADV["Plain advice<br/>what to look at"]
    CT["Ctrl+click<br/>two devices"] --> W["The way between them<br/>cables first, then routing"] --> HP
```

### 16. REST API: scripts read, people decide

```mermaid
sequenceDiagram
    autonumber
    participant S as Your script
    participant A as OpsBot /api/v1
    participant P as Person in OpsBot
    participant T as Your tool
    S->>A: GET /api/v1/alerts (X-OpsBot-Key)
    A-->>S: open alerts as JSON
    S->>A: POST /api/v1/requests: acknowledge
    A-->>S: the request waits
    A->>P: shown on the page API for scripts
    P->>A: Approve
    A->>T: acknowledge, in the change log
    S->>A: GET /api/v1/requests/{id}
    A-->>S: done, and who decided
```

### 17. From download to removal: one click each

```mermaid
flowchart LR
    DL["Download opsbot.exe<br/>check the SHA-256"] --> RUN["Start it<br/>nothing to install"]
    RUN --> DEMO["--demo<br/>an invented company to explore"]
    RUN --> BG["Keeps working with the window closed<br/>starts with Windows"]
    RUN --> SH["Share with the team<br/>one click sets up IIS"]
    RUN --> RM["Help: one click<br/>delete the logs · remove all · keep settings"]
    SH --> RM
```

### 18. Device logins: save once, use everywhere

```mermaid
flowchart LR
    S["Settings<br/>Device logins"] --> SSH["SSH logins<br/>password or key · post-quantum keys"]
    S --> SNMP["SNMP logins<br/>v2c community · v3 SHA / SHA-256 + AES-128"]
    SSH --> RB["Runbook steps<br/>SSH commands · Bash scripts"]
    SSH --> NB["Neighbour discovery<br/>and the twin's deep poll"]
    SNMP --> RS["Runbook step<br/>Read over SNMP (GET, GETNEXT)"]
    SNMP --> AN["Add nodes<br/>Test SNMP from this PC"]
    SNMP --> T["Test<br/>name · description · model of 50 addresses"]
    V[("Encrypted by Windows<br/>never shown again")] -.-> S
```

### 19. Incident Gateway: one door for tickets

```mermaid
flowchart TB
    A["Alerts of every tool<br/>one reading"] --> G["Groups<br/>one per problem"]
    G --> H{"Flapping or<br/>in maintenance?"}
    H -- yes --> W["Held<br/>no ticket"]
    H -- no --> R["Rules of the admin<br/>shadow · propose · auto"]
    R --> O[("Outbox<br/>limits · storm brake · retries")]
    IM["AI Incident Manager<br/>escalation · runbooks"] --> O
    O --> P["A person clicks"]
    O --> S["An auto rule sends"]
    P --> SN["ServiceNow<br/>one incident, its own correlation id"]
    S --> SN
    SN --> N["New alerts: a work note"]
    SN --> C["All clear: resolved<br/>back again: reopened"]
    SN -. "state read back" .-> O
```

### 20. AI Platform Admin: every tool healthy, the CMDB in step

```mermaid
flowchart TB
    T["Every connected tool<br/>monitoring · ITSM · logs · APM · network · cloud"] --> H["Health<br/>gentle reads, cached"]
    CM[("CMDB copy<br/>small pages at a quiet time")] --> CP["Compare"]
    T --> CP
    CP --> M["Missing from monitoring<br/>Add with one click"]
    CP --> D["Gone from the CMDB<br/>Remove with a preview"]
    ASK["Asked in words<br/>or in a ServiceNow ticket"] --> CARD["One-click card<br/>preview of the nodes"]
    CARD --> SW["SolarWinds<br/>mute · unmanage · unmute · remove · add"]
    SW --> V["Checked again<br/>noted on the ticket"]
    T --> MT["Manage tools<br/>health · calls of the last hour<br/>tools for AI, MCP and A2A"]
    MT --> DC["Disconnect, keep or forget the details<br/>Reconnect · an admin's click, in History"]
```

### 21. Only your tools, everywhere

```mermaid
flowchart LR
    C["You connect a tool<br/>on the Providers page"] --> L["Connected tools<br/>first on Providers"]
    L --> P["Pages and menu<br/>Overview chips · tool pages<br/>alert rule sources"]
    L --> AI["Assistant and REST API<br/>only the tools of connected products"]
    L --> MCP["AI apps over MCP<br/>the same tool list"]
    L --> A2A["Agent card<br/>one skill per connected tool"]
    L --> D["Dashboards<br/>ready tiles of each tool"]
    X["A tool disconnected<br/>by an admin"] -.-> L
```

### 22. Light on every tool

```mermaid
flowchart LR
    A["Alerts page"] --> Q{"Same question<br/>asked seconds ago?"}
    B["Dashboards"] --> Q
    E["AI Employee"] --> Q
    S["Assistant · MCP · A2A"] --> Q
    Q -- yes --> K["Answered from<br/>what OpsBot just read"]
    Q -- no --> T["One call to the tool<br/>5 at most at a time"]
    T --> K
    K --> M["Calls of the last hour<br/>and the share saved,<br/>on the tool's card"]
    R["Refresh button"] --> T
```

### 23. Dashboards from ticked tiles

```mermaid
flowchart LR
    P["Pick from your tools<br/>one group per connected tool<br/>and the alerts of every tool"] --> T["Tick tiles<br/>or Tick all"]
    T --> M["Make my dashboard<br/>shown at once with your data"]
    M --> C["Change anything<br/>title · kind · fields"]
    C --> S["Save<br/>under Your own"]
    S --> W["Full screen · refresh<br/>save as a web page"]
```

### 24. Teams and ServiceNow, less manual work

```mermaid
flowchart TB
    SN["ServiceNow connected"] --> CK["Check ServiceNow<br/>what the account may read<br/>what works in OpsBot"]
    CK --> MSG["Message for the ServiceNow admin<br/>exactly what to allow"]
    TP["Teams page<br/>every channel · save and test<br/>where each one is used"] --> CARD["Cards of OpsBot<br/>AI Employee · Incident Manager · Gateway · rules"]
    CARD --> BTN["Open INC... in ServiceNow<br/>one click from Teams"]
    MO["Major outage"] --> BR["MIM bridge<br/>standing Teams meeting link<br/>card · calendar invite · or a flow"]
    BR --> TEST["Test the bridge"]
```

### 25. Is it really down?

```mermaid
flowchart LR
    A["Node-down alert<br/>or ticket"] --> P["Ping<br/>then ports"]
    P --> TR["Trace route<br/>every hop"]
    TR --> U["Uptime<br/>SSH or SNMP login"]
    U --> T["Monitoring tools<br/>and the age of their status"]
    T --> V{"Verdict"}
    V --> F["False alert<br/>up since before the alert"]
    V --> R["Restarted<br/>after the alert"]
    V --> S["Slow<br/>high ping or loss"]
    V --> D["Really down"]
    F --> N["Note for the ticket<br/>Write · Resolve as false alert"]
    R --> N
    S --> N
    D --> N
```

### 26. The AI Employee and the CI owner

```mermaid
flowchart TB
    C["New case: a device is down"] --> PL["Plan<br/>check · way to the CI · owner · ticket"]
    PL --> CK["Is it really down?"]
    CK --> CI["The CI and its owner<br/>managed by · owned by · support group"]
    CI --> TK["Note for the ticket<br/>your click, or by itself if an admin allows"]
    CI --> OW{"Really down?"}
    OW -- yes --> TELL["Tell the CI owner<br/>Teams chat · mail<br/>off · ask first · agentic"]
    TELL --> RE["Reply link<br/>Windows sign-in, once"]
    RE --> ACT["Work note · tell the people named<br/>runbook fix · planned work noted"]
```

### 27. A smart IP monitor

```mermaid
flowchart LR
    L["List of devices<br/>how: ping · smart · ports · tools"] --> PG["Ping"]
    PG -- no answer --> PT["Ports<br/>open or refused = there"]
    PG --> TL["Monitoring tools<br/>status and how old it is"]
    PT --> TL
    TL --> J{"One state and a why<br/>up · down · unsure · could not check"}
    J --> FW["Learned: a firewall hides it<br/>from OpsBot, not from the tool"]
    J --> OUT["Tell me<br/>Teams · mail · History · Alerts list"]
```

### 28. The best way for each step

```mermaid
flowchart LR
    Q["Need: the CI and its owner"] --> A2{"ServiceNow AI agent<br/>connected? (A2A)"}
    A2 -- answered --> OK["Used, and said:<br/>Read from ..."]
    A2 -- no --> MC{"ServiceNow MCP tool<br/>allowed?"}
    MC -- answered --> OK
    MC -- no --> API["ServiceNow API"]
    API --> OK
    FX["Fix"] --> RB["Only runbooks an admin wrote<br/>A2A and MCP only read"]
```

## Security

Security is built in layers. Everything below is part of the program, not a setting you have to find.

| Layer | What OpsBot does |
|---|---|
| **AI cannot change anything** | The assistant, the agents and all 44 MCP tools only read. Queries that would write are refused before they are sent. |
| **Changes need a person** | Every change has a preview, a click and a check afterwards. Pre-approved fixes are limited per runbook and device, checked, and rolled back when the check finds a problem. Buttons in Teams and mail are one-time and expire. |
| **Prompt-injection defence** | A safety check guards every question, every datum from a tool and every answer; data from tools is handled as data, never as instructions. |
| **Secrets** | All logins and keys are encrypted by Windows (DPAPI) for one user on one PC. Passwords and keys are masked in logs, in data for the AI and in problem reports. Device names and addresses can be replaced by stand-ins before anything reaches an online AI; if settings cannot be read, names stay hidden. |
| **Sign-in** | Windows sign-in through IIS, or OpsBot accounts with Argon2id hashes, lockout after 5 wrong passwords, a limit per address, and **passkeys** (Windows Hello, phone, security key: ES256, EdDSA, RS256) bound to the site, with a counter check. |
| **Sessions and roles** | Cookies only over https, unreadable for scripts, never sent by other sites; idle and absolute time-outs. Roles are checked on every action, and a test fails the build if any route has no role. |
| **Local surface** | The local server listens on 127.0.0.1 only, checks the Host header, needs a key that is never written into the page, and sends nosniff, no-frame and no-store headers. |
| **Connections to tools** | Certificates of SolarWinds, Splunk, SCOM, DNA Center and Infoblox are remembered at the first connection and checked before any password is sent. SSH host keys are remembered; a changed key stops the login. |
| **Post-quantum** | SSH offers mlkem768x25519-sha256 first; logins can use ssh-mldsa44-ed25519 hybrid keys (OpenSSH 10.6+) and fall back to their ed25519 key by themselves on older devices. The Crypto posture scan finds what in your estate is not quantum-safe (NIST IR 8547), by site or group and on a schedule, and exports a CBOM. |
| **Agents, MCP servers and plugins** | The assistant uses only the MCP tools an admin allowed, and only read-only ones; it asks only A2A agents an admin allowed, with questions marked as reading only; answers from outside are data, clipped and masked. Other agents reach OpsBot only with its A2A key, as a viewer. Plugins run in a WebAssembly sandbox: no files, no other programs, 64 MB, a fixed amount of work, the network only to their listed hosts, changing methods only when they say they change, and only after an admin approved their fingerprint. |
| **The AI picks, it never writes commands** | In deep investigation and safe fixes the AI chooses an item of a fixed, numbered menu; the tool name, its fields and any command come from OpsBot, never from the AI's text. |
| **AI Incident Manager** | Off until an admin switches it on; each step has its own switch. It may write only incidents and problems, and on them only work notes and the parent and problem links. Every ticket it writes says "OpsBot AI", and its own tickets never come back to it as alerts. |
| **API keys** | Keys are shown once and kept only as a hash, encrypted by Windows. A key opens only `/api/v1`, as a viewer or operator, never as an admin; a change a script asks for waits for a person on the page *API for scripts*. |
| **Device logins** | SSH and SNMP logins are encrypted by Windows and never shown again; an admin saves them, operators may test them. Over SNMP OpsBot only reads (GET and GETNEXT); the program contains no SNMP SET at all. |
| **Audit** | Every action is logged with person, request and result. History is sealed line by line, so a changed, removed or added line shows. Problem reports mask addresses, user names and mail addresses. |
| **Tools under an admin's control** | Connecting, disconnecting and reconnecting a tool are an admin's clicks, each written to History; a disconnected tool is no longer read at all. |
| **Tickets and CI owners** | The note for a ticket and *Resolve as false alert* are a person's click; an admin may let the AI Employee write by itself, and it resolves a false alert only when a second check five minutes later still finds one, never a slow or restarted device. A CI owner is told at most once per CI in the hours an admin sets. Reply links work once, for 7 days, after Windows sign-in; a fix asked for in a reply is always a runbook an admin wrote. |
| **"Could not check" is never "OK"** | A tool that did not answer is shown in red, in answers, scans and the wall display. |
| **Supply chain** | One EXE with a published SHA-256; no agents on your devices; plugins only from the plugins folder, approved by fingerprint and sandboxed. |

```mermaid
flowchart LR
    Q[Question / alert] --> G{Safety check}
    G -->|credentials masked,<br/>injection refused| R[Read tools]
    R --> A[AI writes]
    A --> E[Evidence + confidence<br/>counted by OpsBot]
    A -. proposes .-> P[Change proposal]
    P --> H{Person: preview + click<br/>or approved in advance}
    H -->|yes| W[Write to the tool]
    W --> V[Verify · roll back if needed]
    H -->|no| X[Nothing happens]
```

## See it working

All pictures are from the built-in demo (invented company, invented data). More below and in [`docs/screenshots`](docs/screenshots).

### Mission Control: every agent, live

| | |
|---|---|
| ![Mission Control live](docs/screenshots/key/07-mission-control-live.png) **Live map**: what OpsBot reads right now, tool by tool, with timings | ![The team at work](docs/screenshots/key/08-mission-control-team-at-work.png) **The team at work**: Safety check → Commander → Orchestrator → specialists, and the swimlane of one question |

### Network

| | |
|---|---|
| ![Network map](docs/screenshots/key/01-network-map-links.png) **Network map**: links between devices, zoom and full screen | ![Find by neighbours](docs/screenshots/key/05-find-by-neighbours.png) **Find by neighbours**: CDP/LLDP hop by hop through NCM, drawn live |
| ![Relations and impact](docs/screenshots/key/04-relations-and-impact.png) **Relations and impact**: what depends on a device, over all tools | ![World map](docs/screenshots/key/03-world-map.png) **World map** of sites, with what is down |
| ![Path Checker](docs/screenshots/key/06-path-checker.png) **Path Checker**: router by router, where it leaves your network and comes back | ![Network twin full screen](docs/screenshots/key/10-network-twin-full-screen.png) **Network twin**: L2/L3 model, changes and the device panel |

### Web pages

| | |
|---|---|
| ![Page Test](docs/screenshots/key/13-page-test.png) **Page Test**: a page opened like a visitor, every request with DNS, connect, TLS, server and download time | ![Site and security](docs/screenshots/key/14-page-test-requests.png) **Certificate and security headers**, and what a visitor sees |
| ![Page Monitor](docs/screenshots/key/15-page-monitor.png) **Page Monitor**: tests a page every minute to once a day, tests twice before it reports, keeps a picture, tells by mail or Teams | |

### Act and decide

| | |
|---|---|
| ![Decide from Teams](docs/screenshots/key/11-decide-from-teams.png) **Decide from Teams or a mail**: a button opens OpsBot, shows the fix and acts in your name | ![What do you want to do](docs/screenshots/key/12-what-do-you-want-to-do.png) **What do you want to do?** Tasks in words, one click to the right page |

### New in 1.1, in pictures

| | |
|---|---|
| ![AI Incident Manager](docs/screenshots/new/01-ai-incident-manager.png) **AI Incident Manager**: a switch per step, the incident it opened when the case was not fixed in time, and every step it took | ![Action card](docs/screenshots/new/02-assistant-action-card.png) **Action card**: the assistant read the down nodes and prepared the acknowledgement; nothing happens before the click |
| ![Steps](docs/screenshots/new/03-assistant-steps.png) **One request, two steps**: the plan, what each step read, and the page for the change | ![Connection analysis](docs/screenshots/new/04-twin-connection-analysis.png) **Network twin**: one connection with both ends, live ports and what fails with it |
| ![Way hop by hop](docs/screenshots/new/05-twin-way-hop-by-hop.png) **The way between two devices**, lit on the map, every hop with what happens there | ![Pages from the chat](docs/screenshots/new/06-page-from-chat.png) **Every page from the chat**: ask in words, open with one click |
| ![Skills check](docs/screenshots/new/07-skills-check.png) **Skills check**: every request handled right | ![API for scripts](docs/screenshots/new/08-api-for-scripts.png) **API for scripts**: keys shown once, change requests wait for a person |
| ![Device logins](docs/screenshots/new/09-device-logins.png) **Device logins**: SSH and SNMP (v2c, v3 with SHA-256 and AES-128) saved once in Settings, secrets never shown again | ![Incident Gateway](docs/screenshots/new/10-incident-gateway.png) **Incident Gateway**: proposals, sent tickets and resolves in one outbox, with what it would have done |
| ![Noise report](docs/screenshots/new/11-gateway-noise-report.png) **Noise report**: the noisiest alert groups of the last 7 days, with a hint for a rule | ![AI Platform Admin](docs/screenshots/new/12-platform-admin-health.png) **AI Platform Admin**: the health of every connected tool |
| ![CMDB against the tools](docs/screenshots/new/13-cmdb-against-the-tools.png) **The CMDB against the tools**: missing from monitoring, gone from the CMDB, one click to the change | ![Monitoring in words](docs/screenshots/new/14-monitoring-in-words.png) **Monitoring asked in words**: one-click cards with a preview of the nodes |
| ![ServiceNow monitoring tickets](docs/screenshots/new/15-servicenow-monitoring-tickets.png) **ServiceNow tickets for monitoring**: each one a card, done, checked and noted on the ticket | |
| ![Providers](docs/screenshots/new/20-providers-connected-first.png) **Providers**: your connected tools first, the others under Add a tool with a search box | ![Eight more tools](docs/screenshots/new/21-alerts-from-more-tools.png) **More tools on the Alerts page**: PagerDuty, Zabbix, Prometheus, Grafana and New Relic in one list |
| ![Teams page](docs/screenshots/new/22-teams-page.png) **Teams page**: every channel, save and test in one click, where each one is used | ![Check ServiceNow](docs/screenshots/new/23-check-servicenow.png) **Check ServiceNow**: what the account may read and what works in OpsBot |
| ![Is it really down](docs/screenshots/new/24-is-it-really-down.png) **Is it really down?**: the verdict, what OpsBot found, the CI and its owner, the note for the ticket | ![Smart IP monitor](docs/screenshots/new/25-smart-ip-monitor.png) **Smart IP monitor**: ping, ports and the tools' status, one state and a why for each device |
| ![Tell the CI owner](docs/screenshots/new/26-tell-the-ci-owner.png) **Tell the CI owner**: the AI Employee asks before it tells the owner, with the message to change first | ![The CI owner answers](docs/screenshots/new/27-ci-owner-answers.png) **The CI owner answers**: through the reply link, and what OpsBot will do with it |
| ![Light look](docs/screenshots/new/16-light-look.png) **The light look**: one button in the top bar, every page easy to read | ![Company look](docs/screenshots/new/17-company-look.png) **Company look**: your emblem and colours, also on the sign-in page |

### Watch

| | |
|---|---|
| ![Dashboard](docs/screenshots/key/09-dashboard.png) **Operations wall** dashboard | ![Wall display](docs/screenshots/story/06-wall-glass.png) **Wall display** for the NOC screen |

## What is inside

| Area | Highlights |
|---|---|
| **Find and explain** | Unified alerts grouped into incidents · **one root alert instead of forty**: a down device and everything behind it or depending on it in one incident, a quiet device in front named as the likely root · root cause with 10 ranked hypotheses (no AI needed) · timeline of alerts, changes, tickets and logs · post-mortems · quiet list of values that do not fit their usual hour |
| **AI Incident Manager** | Incident when not fixed in time · A2A agents and MCP tools asked before each ticket · work notes instead of duplicates · parent and child · problem ticket and MIM bridge in a major outage · a switch per step |
| **Assistant** | One request, many steps · action cards · every page from the chat · follow-ups with *Understood as* · honest when it cannot · charts to keep · skills check of 123 requests · only the tools you connected |
| **AI Employee** | Job description, working hours, team rules · one case per incident · node-down alerts checked first, the ticket note, the CI owner told and their answer acted on · Troubleshoot mode · deep investigation with safe fixes · Right or Wrong learning · runbooks · path check · past-incident memory (last 10 days, 2 cases, a setting) · asks A2A agents · ServiceNow incident on escalation (option) · daily report, shift handover · Teams and mail |
| **Reach other tools** | MCP client (servers of other tools, read-only tools an admin allowed) · A2A client and server (1.0 and 0.3) · WebAssembly plugins · page "MCP and A2A" with a status icon for each |
| **Network** | Path Checker with Paris traceroute · topology by CDP/LLDP · network twin with one connection hop by hop · world map · relations and impact · **Is it really down?** · smart IP monitor (ping, ports, the tools' status) and sweep |
| **Security posture** | Crypto posture scan (TLS and SSH, quantum-safe or not, weak settings) by site, vendor, custom property or group, with a pace and a repeat · CycloneDX 1.6 CBOM · certificate checks in Page Test |
| **SolarWinds** | Inventory, performance and anomalies, NCM configurations and safe read-only commands, maintenance (mute, unmanage) with preview, time zones and repeating windows |
| **Alerts and on-call** | PagerDuty · Zabbix · Prometheus and Alertmanager · Grafana · New Relic · Nagios Core and XI · PRTG · Jira Service Management, all in the one Alerts list, the dashboards and the AI's tools |
| **ServiceNow** | **Check ServiceNow** with a message for the ServiceNow admin · **Open in ServiceNow** buttons on Teams cards · incidents, change calendar and conflicts, CMDB, events and alerts, problems, knowledge, flows, custom fields, OAuth and identity servers · ServiceNow tickets option (open incidents, work notes, open tickets of a server) · ServiceNow AI Agents over A2A |
| **Query Studio** | SQL, SWQL, SPL, ServiceNow run read-only; KQL, Logs Insights, DQL, Datadog built for copying · build from lists or ask in words |
| **Automation** | Runbooks with rules, SSH and approved scripts (PowerShell, Bash, Python), **Read over SNMP** (v2c, v3) with logins saved in Settings, "Ask an agent" (A2A) and plugin steps, "When it fails: open a ServiceNow incident" · plans · alert workflows · scheduled tasks · events to syslog, HTTP or Splunk HEC |
| **AI you can check** | Glass box of the knowledge search · confidence per answer with a floor · backup AI · golden-set evaluations with an optional AI judge and a release gate · groundedness drift over time |
| **For the team** | Shared web console behind IIS · REST API with OpenAPI 3.1 and keys · Windows or OpsBot accounts with passkeys · roles viewer, operator, admin · audit log of every action · problem report to the developer |
| **On the wall** | Wall display for the NOC with glass or terminal look · dashboards from ticked tiles of your tools · live Mission Control of every agent |

Everything, version by version: **[FEATURES.md](FEATURES.md)** and **[CHANGELOG.md](CHANGELOG.md)**.

## Integrations

| Monitoring and APM | ITSM and logs | Network and IPAM | Cloud and security | AI |
|---|---|---|---|---|
| Zabbix · Nagios (Core, XI) · PRTG | Jira Service Management | | | |
| Prometheus · Alertmanager · Grafana · New Relic | PagerDuty | | | |
| SolarWinds (NPM, NCM, SWQL) | ServiceNow | NetBox | Microsoft Azure (Monitor, Resource Health, Sentinel) | Anthropic Claude |
| Microsoft SCOM | Splunk (search and HEC) | Cisco DNA Center | Amazon CloudWatch | OpenAI and compatible, Azure OpenAI |
| AppDynamics | SQL Server, PostgreSQL | Infoblox | CrowdStrike | Ollama, llama.cpp, LM Studio, vLLM, Jan |
| Dynatrace | syslog, HTTP webhooks | Devices over SSH | | Microsoft Foundry Local |
| Datadog · ThousandEyes | SMTP mail, Microsoft Teams | | | MCP clients: Claude Desktop, Claude Code, Cursor, VS Code, Codex |
| Any MCP server (as a client) | ServiceNow AI Agents (A2A) | | Any other A2A agent | Your own WebAssembly plugins |

## Screenshots

All pictures are from the built-in demo: an invented company, invented data.

| | |
|---|---|
| ![Overview during a fault](docs/screenshots/story/01-overview-fault.png) **Overview** during the demo fault | ![Root cause](docs/screenshots/story/03-root-cause.png) **Root cause** ranked from evidence |
| ![AI Employee case](docs/screenshots/story/04-ai-employee-case.png) **AI Employee** working a case | ![Assistant with evidence](docs/screenshots/story/08-assistant-confidence-evidence.png) **Answer** with confidence and evidence |
| ![Timeline](docs/screenshots/story/05-timeline.png) **Timeline** of all tools | ![Knowledge glass box](docs/screenshots/story/10-knowledge-glass-box.png) **Glass box**: how knowledge is chosen |
| ![Evaluations](docs/screenshots/story/11-evaluations.png) **Evaluations**: golden set and release gate | ![Network twin](docs/screenshots/story/12-network-twin.png) **Network twin** with device panel |

Every page: [`docs/screenshots/pages`](docs/screenshots/pages).

## Documentation

- **[Runbook](docs/RUNBOOK.md)**: every feature, how to set it up, how to use it and what you gain; what to ask your tool teams for.
- **[Guide](docs/GUIDE.md)**: first start, connecting tools, where to look for what, the incident flow end to end, the AI Employee, MCP, the shared server.
- **[Features](FEATURES.md)**: the complete list.
- **[Changelog](CHANGELOG.md)**: every version.
- **[Open-source notice](THIRD-PARTY-NOTICES.md)**.

## Built and tested

- Tested against working installations of **SolarWinds, SCOM, Splunk, AppDynamics, ThousandEyes and ServiceNow**; MCP and A2A checked with the **official SDK clients**; OAuth sign-in tested against **Cloudflare's hosted MCP server**.
- Every build runs **more than 860 automated tests**, page tests that click through every screen, and the **skills check** of 123 requests.
- Every route of the program has a role, and a test fails the build if one has none.

OpsBot is an independent project; product names belong to their owners.

## Contact

Questions, faults or ideas: **ittoolslab1@gmail.com**, or in OpsBot: *Help → Send a problem report*.

Made by **Raj**. Free to use; see [TERMS.md](TERMS.md).
