<div align="center">

<img src="docs/screenshots/story/07-wall-terminal.png" alt="OpsBot wall display in the terminal look during an incident" width="100%">

# OpsBot

**An AI operations engineer in one Windows program.**
It reads your monitoring, ITSM, log, network and cloud tools, finds the cause of an incident, checks the network path, and works on alerts by itself as an AI Employee, with a human in the loop for every change.

![version](https://img.shields.io/badge/version-0.47.0-22d3ee?style=flat-square)
![platform](https://img.shields.io/badge/Windows-10%20%7C%2011%20%7C%20Server%202016%2B-0b5cad?style=flat-square)
![install](https://img.shields.io/badge/install-none%20(one%20EXE)-2dd4a7?style=flat-square)
![mcp](https://img.shields.io/badge/MCP-38%20read--only%20tools-7c72ff?style=flat-square)
![ai](https://img.shields.io/badge/AI-Claude%20%7C%20OpenAI%20%7C%20Azure%20%7C%20Ollama%20%7C%20none-f5a623?style=flat-square)
![integrations](https://img.shields.io/badge/integrations-14-f0556b?style=flat-square)

[Download](#download) · [Guide](docs/GUIDE.md) · [All features](FEATURES.md) · [Changelog](CHANGELOG.md) · [Screenshots](#screenshots) · [Architecture](#architecture)

</div>

---

## Why OpsBot

Operations teams switch between a dozen consoles to answer one question: *what is broken, why, and what do I do now?* OpsBot puts one brain in front of all of them.

| | |
|---|---|
| **One question, every tool** | "Why is the web shop down?" Eighteen specialist agents read SolarWinds, ServiceNow, Splunk, SCOM, AppDynamics, ThousandEyes and more **at the same time**, and the AI writes the answer from their findings. |
| **Evidence, not vibes** | Every answer carries a receipt counted by the program (not written by the AI): what was read, what could not be read, how old the data was, and which names in the answer stand in no reading. A confidence score with the reason for every point lost. |
| **An AI Employee with a job** | Name, working hours, team rules. It watches alerts, opens one case per incident, investigates, runs your runbooks, reports by mail and Microsoft Teams. In **Troubleshoot mode** it goes acknowledge → root cause → check → test → fix → verify → tell, fixing by itself only where an admin approved it in advance; everything else waits for a click, also from a button in Teams or the mail. |
| **Works without AI** | Root cause ranking, path analysis and the specialists' findings work with no AI at all. Add Claude, OpenAI, Azure OpenAI or a local model (Ollama, llama.cpp) when you want prose. |
| **Read by default** | The AI and all 38 MCP tools only read. Every change in a tool needs a person, a preview and a click, and is verified afterwards. |
| **Zero install** | One 19 MB EXE. No runtime, no database server, no agent. Optional IIS mode turns it into one shared, role-based web console for the whole team. |

## Download

Get **`opsbot.exe`** from the [latest release](../../releases/latest) (also in [`download/`](download/)) and start it. Nothing to install.

```powershell
# Verify the download (the value must match opsbot.exe.sha256)
Get-FileHash .\opsbot.exe -Algorithm SHA256
```

- Windows 10, 11 or Server 2016 and later, 64-bit, with Microsoft Edge WebView2 (part of Windows 11 and current Windows 10).
- The EXE is not code-signed yet: Windows SmartScreen may warn. Choose **More info → Run anyway**.
- **Try it safely first:** `opsbot.exe --demo` opens an invented company with 39 devices in three cities and a fault you start yourself. Nothing real is touched.

## Architecture

```mermaid
flowchart LR
    subgraph Sources["Your tools (each optional, read by default)"]
        SW[SolarWinds<br/>NPM · NCM · SWQL]
        SN[ServiceNow<br/>ITSM · CMDB · Events]
        SP[Splunk]
        SC[Microsoft SCOM]
        AP[AppDynamics · Dynatrace · Datadog]
        TE[ThousandEyes]
        CL[Azure · CloudWatch]
        NB[NetBox · DNA Center · Infoblox]
        CS[CrowdStrike]
    end

    subgraph Core["OpsBot (one EXE)"]
        direction TB
        SAFE[Safety check<br/>guards every question, datum and answer]
        CMD[Commander<br/>who works on it]
        ORC[Orchestrator<br/>runs specialists in parallel]
        SPEC[18 specialists<br/>alerts · cause · change · network · logs · cloud · security ...]
        RAG[Knowledge RAG<br/>BM25 + embeddings · RRF · local rerank]
        RCA[Root cause engine<br/>10 causes ranked, no AI needed]
        EMP[AI Employee<br/>cases · runbooks · reports]
        TWIN[Network twin<br/>L2/L3 model · snapshots · path model]
        DB[(Local database<br/>SQLite + vectors)]
        LOG[[Audit log · History<br/>tamper-evident seal]]
    end

    subgraph AI["AI (optional, your choice)"]
        LLM[Claude · OpenAI · Azure OpenAI<br/>Ollama · llama.cpp]
        BK[Backup AI]
    end

    subgraph Out["Out"]
        UI[Web console<br/>desktop or IIS for the team]
        MCP[MCP server<br/>38 read-only tools]
        MAIL[Mail · Teams · SIEM]
    end

    Sources --> SPEC
    SAFE --> CMD --> ORC --> SPEC
    SPEC --> RCA
    SPEC --> LLM
    RAG --> LLM
    LLM -. fails .-> BK
    EMP --> ORC
    TWIN --> DB
    SPEC --> LOG
    Core --> UI
    Core --> MCP
    EMP --> MAIL
```

### How one question is answered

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
    O->>K: articles and your runbooks (words + meaning, reranked)
    K-->>O: passages with scores
    O->>A: briefing (names can be replaced by stand-ins)
    A-->>O: answer (may call read-only tools natively)
    O-->>U: answer + evidence receipt + confidence score
```

## See it working

All pictures are from the built-in demo (invented company, invented data). More below and in [`docs/screenshots`](docs/screenshots).

### Mission Control: every agent, live

| | |
|---|---|
| ![Mission Control live](docs/screenshots/key/07-mission-control-live.png) **Live map**: what OpsBot reads right now, tool by tool, with timings | ![The team at work](docs/screenshots/key/08-mission-control-team-at-work.png) **The team at work**: Safety check → Commander → Orchestrator → 18 specialists, and the swimlane of one question |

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

### Watch

| | |
|---|---|
| ![Dashboard](docs/screenshots/key/09-dashboard.png) **Operations wall** dashboard | ![Wall display](docs/screenshots/story/06-wall-glass.png) **Wall display** for the NOC screen |

## What is inside

| Area | Highlights |
|---|---|
| **Find and explain** | Unified alerts grouped into incidents · root cause with 10 ranked hypotheses (no AI needed) · timeline of alerts, changes, tickets and logs · post-mortems |
| **AI Employee** | Job description, working hours, team rules · one case per incident · runbooks · path check · daily report, shift handover · learns from what helped · Teams and mail |
| **Network** | Path Checker (where a fault starts, TCP ports, who runs each internet hop) · topology by CDP/LLDP neighbours · **network twin** (L2/L3 model from saved data, snapshots and diff, A-to-B path model with no packet sent) · world map · relations and impact |
| **SolarWinds** | Inventory, performance and anomalies, NCM configurations and safe read-only commands, maintenance (mute, unmanage) with preview, time zones and repeating windows |
| **ServiceNow** | Incidents, change calendar and conflicts, CMDB, events and alerts, problems, knowledge, flows, custom fields, OAuth and identity servers |
| **Query Studio** | SQL, SWQL, SPL, ServiceNow run read-only; KQL, Logs Insights, DQL, Datadog built for copying · build from lists or ask in words |
| **Automation** | Runbooks with rules, SSH and approved scripts (PowerShell, Bash, Python) · plans · alert workflows · scheduled tasks · events to a SIEM (syslog, HTTP, Splunk HEC) |
| **AI you can check** | Glass box of the knowledge search · confidence per answer with a floor that holds weak answers back · backup AI · golden-set **evaluations** with an optional AI judge and a release gate · groundedness drift over time |
| **For the team** | Shared web console behind IIS · Windows or OpsBot accounts · roles viewer, operator, admin · audit log of every action · problem report to the developer |
| **On the wall** | Wall display for the NOC with glass or terminal look · dashboards · live Mission Control of every agent |

Everything, version by version: **[FEATURES.md](FEATURES.md)** and **[CHANGELOG.md](CHANGELOG.md)**.

## Integrations

| Monitoring and APM | ITSM and logs | Network and IPAM | Cloud and security | AI |
|---|---|---|---|---|
| SolarWinds (NPM, NCM, SWQL) | ServiceNow | NetBox | Microsoft Azure (Monitor, Resource Health, Sentinel) | Anthropic Claude |
| Microsoft SCOM | Splunk | Cisco DNA Center | Amazon CloudWatch | OpenAI and compatible |
| AppDynamics | | Infoblox | CrowdStrike | Azure OpenAI |
| Dynatrace | | | | Ollama, llama.cpp (local) |
| Datadog · ThousandEyes | | | | MCP clients: Claude Desktop, Claude Code, Cursor, VS Code, Codex |

## Safety model

```mermaid
flowchart LR
    Q[Question / alert] --> G{Safety check}
    G -->|credentials masked,<br/>injection refused| R[Read tools]
    R --> A[AI writes]
    A --> E[Evidence + confidence<br/>counted by OpsBot]
    A -. proposes .-> P[Change proposal]
    P --> H{Person: preview + click}
    H -->|yes| W[Write to the tool]
    W --> V[Verify it really happened]
    H -->|no| X[Nothing happens]
```

- **The AI only reads.** 38 MCP tools, all read-only; dangerous queries are refused before they are sent.
- **"Could not check" is never "OK".** A tool that did not answer is named in red; the wall display says *CANNOT CHECK*.
- **Your data stays yours.** Logins are encrypted by Windows (DPAPI). Device names and addresses can be replaced by stand-ins before anything reaches an online AI. Local models keep everything in your network.
- **Every action is logged** with who, what and how it ended; History is sealed line by line so tampering shows.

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

- **[Guide](docs/GUIDE.md)**: first start, connecting tools, where to look for what, the incident flow end to end, the AI Employee, MCP, the shared server.
- **[Features](FEATURES.md)**: the complete list.
- **[Changelog](CHANGELOG.md)**: every version.
- **[Third-party notices](THIRD-PARTY-NOTICES.md)**.

## Status

OpsBot is a personal project under active development. SolarWinds was tested on an evaluation installation; the other tools mostly against simulated servers. **Try it on a test system first.** It is not a product of SolarWinds, Microsoft, ServiceNow, Cisco or any other company named here.

## Contact

Questions, faults or ideas: **ittoolslab1@gmail.com**, or in OpsBot: *Help → Send a problem report*.

Made by **Raj**. Free to use; see [TERMS.md](TERMS.md).
