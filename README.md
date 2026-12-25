<div align="center">

<img src="docs/screenshots/story/07-wall-terminal.png" alt="OpsBot wall display in the terminal look during an incident" width="100%">

# OpsBot

**An AI operations engineer in one Windows program.**
It reads your monitoring, ITSM, log, network and cloud tools, finds the cause of an incident, checks the network path, and works on alerts by itself as an AI Employee, with a human in the loop for every change.

![version](https://img.shields.io/badge/version-0.53.0-22d3ee?style=flat-square)
![platform](https://img.shields.io/badge/Windows-10%20%7C%2011%20%7C%20Server%202016%2B-0b5cad?style=flat-square)
![install](https://img.shields.io/badge/install-none%20(one%20EXE)-2dd4a7?style=flat-square)
![mcp](https://img.shields.io/badge/MCP-39%20read--only%20tools-7c72ff?style=flat-square)
![ai](https://img.shields.io/badge/AI-cloud%20%7C%20local%20%7C%20air--gapped%20%7C%20none-f5a623?style=flat-square)
![pq](https://img.shields.io/badge/post--quantum-ML--KEM%20%7C%20ML--DSA%20%7C%20CBOM-a3e635?style=flat-square)
![integrations](https://img.shields.io/badge/integrations-14-f0556b?style=flat-square)

[Download](#download) · [At a glance](#at-a-glance) · [Architecture](#architecture) · [Security](#security) · [Guide](docs/GUIDE.md) · [All features](FEATURES.md) · [Changelog](CHANGELOG.md)

</div>

---

## At a glance

| Capability | What it means |
|---|---|
| **Multi-agent AI** | A Commander routes each question to 19 specialist agents that read 14 tools **in parallel**; an Orchestrator puts their findings on one board; the AI writes the answer with native, read-only tool calls. |
| **Hybrid RAG, no vector server** | Keyword search (BM25) and meaning search (embeddings, cosine) fused by Reciprocal Rank Fusion, then reranked by a local model. Vectors live **inside** OpsBot's own SQLite database (sqlite-vec): nothing to install or run. A glass box shows why each passage was chosen. |
| **Embeddings your way** | From the same AI service that answers, or from a **separate embedding service and model** (Ollama, llama.cpp, any OpenAI-compatible server, Azure OpenAI). Unchanged passages are never embedded twice. |
| **Any AI, or none** | Anthropic Claude, OpenAI, Azure OpenAI, or local models: Ollama, llama.cpp (OpsBot can start it), LM Studio, vLLM, Jan and **Microsoft Foundry Local** (GPU or NPU of the PC). Root cause, path analysis and the agents' findings also work **with no AI at all**. |
| **Air-gapped** | With a local model nothing leaves your network: no cloud AI, no telemetry, no update calls. |
| **Trustworthy answers** | Every answer has an evidence receipt counted by the program (what was read, what could not be read, how old it was), a confidence score with a floor that holds weak answers back, a backup AI, golden-set **evaluations** with an optional AI judge and a release gate. |
| **AI Employee** | Watches alerts, opens one case per incident and works it: acknowledge → root cause → sign in and check → test → fix → verify → tell → close. It fixes by itself only where an admin approved that fix in advance, at most 3 times a day per device, with a check and a rollback. |
| **MCP server** | 39 read-only tools over **stdio** or **streamable HTTP** (local, own key) for Claude Desktop, Claude Code, Cursor, VS Code and Codex. One click adds OpsBot to their settings. |
| **Decisions from Teams and mail** | Cards and mails with one-time buttons (expire, single use, signed-in person acts); Microsoft Entra is optional, not needed. |
| **Push to other systems** | Every event (alerts, cases, changes, audits, path checks) to **syslog** (UDP, TCP, TLS), an **HTTP webhook** or **Splunk HEC**, with a bounded queue and retries. Mail by SMTP, Teams by channel. |
| **External databases** | History optionally kept in **SQL Server or PostgreSQL** (tables made by OpsBot). **SQL Studio** reads SQL Server and PostgreSQL databases with one checked SELECT at a time, inside a transaction that is always undone. |
| **Network intelligence** | Path Checker hop by hop with TCP ports and who runs each internet hop · topology by CDP/LLDP · **network twin** (L2/L3 model from saved configs and tables, snapshots, diff, A-to-B path with no packet sent) · relations graph and impact. |
| **Web pages** | Page Test opens a page like a visitor (headless Edge): every request with DNS, connect, TLS, server and download time, **how the page is built** (own APIs, CDN, sign-in, payment, analytics, third parties), certificate and security headers; Page Monitor repeats it on a schedule. |
| **Post-quantum readiness** | **Crypto posture** scan of TLS and SSH endpoints: key exchange (X25519MLKEM768, mlkem768x25519-sha256), certificate and host keys, old TLS and weak ciphers, exported as a **CycloneDX 1.6 CBOM**. SSH logins offer ML-KEM key exchange first and can use **ssh-mldsa44-ed25519** hybrid keys. |
| **Team console** | Optional IIS mode: one https address for everybody, Windows sign-in or OpsBot accounts with **passkeys**, roles viewer / operator / admin checked on every action. |
| **One file** | One EXE of about 20 MB. No runtime, no database server, no agent on the devices. |

## Why OpsBot

Operations teams switch between a dozen consoles to answer one question: *what is broken, why, and what do I do now?* OpsBot puts one brain in front of all of them, and shows its work.

## Download

Get **`opsbot.exe`** from the [latest release](../../releases/latest) (also in [`download/`](download/)) and start it. Nothing to install.

```powershell
# Verify the download (the value must match opsbot.exe.sha256)
Get-FileHash .\opsbot.exe -Algorithm SHA256
```

- Windows 10, 11 or Server 2016 and later, 64-bit, with Microsoft Edge WebView2 (part of Windows 11 and current Windows 10).
- The EXE is not code-signed yet: Windows SmartScreen may warn. Choose **More info → Run anyway**, after checking the hash.
- **Try it safely first:** `opsbot.exe --demo` opens an invented company with 41 devices in three cities and a fault you start yourself. Nothing real is touched.

## Architecture

Views of one program: the overview, what goes in and out, the guardrails, the AI and knowledge, security with post-quantum cryptography, then how a question, retrieval and the AI Employee work.

### 1. Overview

```mermaid
flowchart LR
    IN["Interfaces<br/>desktop window · team console (IIS)<br/>MCP server · Teams and mail buttons"]
    G["Guardrails<br/>sign-in and roles · prompt-injection checks<br/>read-only validators · secret masking<br/>name stand-ins · change control"]
    B["Brain<br/>Commander · Orchestrator · 19 specialists<br/>root cause · AI Employee · runbooks<br/>network twin · page test · crypto posture"]
    K["Knowledge and AI<br/>BM25 + vectors · RRF · rerank<br/>cloud, local or no AI"]
    T["Your tools<br/>14 integrations · devices over SSH<br/>SQL Server · PostgreSQL"]
    O["Out<br/>SMTP mail · Microsoft Teams<br/>syslog · HTTP · Splunk HEC<br/>CBOM · Excel · PDF"]
    D[("Data on the PC<br/>SQLite + vectors · sealed history<br/>secrets encrypted by Windows")]
    IN --> G --> B
    B <--> K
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
        I["ITSM and logs<br/>ServiceNow ITSM · CMDB · events<br/>Splunk search"]
        N["Network and IPAM<br/>NetBox · Cisco DNA Center · Infoblox"]
        C["Cloud and security<br/>Azure Monitor · Resource Health · Sentinel<br/>Amazon CloudWatch · CrowdStrike"]
        S["Devices over SSH<br/>runbooks · CDP/LLDP discovery<br/>deep poll for the twin"]
        Q["Databases<br/>SQL Server · PostgreSQL<br/>read-only SQL Studio"]
        W["Web pages<br/>headless Edge page test<br/>page monitor"]
    end

    OB(("OpsBot"))

    subgraph SEND["Send to"]
        direction TB
        MAIL["SMTP mail<br/>reports · alerts · one-time action buttons"]
        TEAMS["Microsoft Teams<br/>channel cards · decision buttons<br/>Entra optional"]
        PUSH["Event push<br/>syslog UDP · TCP · TLS<br/>HTTP webhook · Splunk HEC"]
        HDB["History database<br/>SQL Server · PostgreSQL"]
        MCPC["MCP clients<br/>Claude Desktop · Claude Code<br/>Cursor · VS Code · Codex"]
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
    CMD --> R["Resilience<br/>5 calls per tool · cache<br/>circuit breaker · call budget"]
    R --> V["Read-only validators<br/>SWQL · SQL · SPL · ServiceNow<br/>write verbs refused before sending"]
    V --> TLS["Connection checks<br/>certificate remembered and compared<br/>SSH host keys pinned"]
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
        VS[("sqlite-vec<br/>inside opsbot.db")]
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
        MLDSA["SSH hybrid login keys<br/>ssh-mldsa44-ed25519 (opt-in)"]
        HK["SSH host keys remembered"]
    end
    subgraph PQ["Post-quantum readiness"]
        direction TB
        SCAN["Crypto posture scan<br/>TLS: X25519MLKEM768 offered<br/>SSH: method lists"]
        VER["Verdict per endpoint<br/>quantum-safe · key exchange safe<br/>not quantum-safe · could not check"]
        CBOM["CycloneDX 1.6 CBOM<br/>Excel · assistant · MCP"]
    end
    subgraph DATA["Data protection"]
        direction TB
        DP["Secrets encrypted by Windows (DPAPI)"]
        MASK["Masking in logs, AI data, reports"]
        SEAL["History sealed line by line"]
        LOC["Local server on 127.0.0.1<br/>key never in the page"]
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
    E --> V[Nearest vectors<br/>sqlite-vec, cosine]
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
    Acknowledge --> RootCause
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

## Security

Security is built in layers. Everything below is part of the program, not a setting you have to find.

| Layer | What OpsBot does |
|---|---|
| **AI cannot change anything** | The assistant, the agents and all 39 MCP tools only read. Queries that would write are refused before they are sent. |
| **Changes need a person** | Every change has a preview, a click and a check afterwards. Pre-approved fixes are limited per runbook and device, checked, and rolled back when the check finds a problem. Buttons in Teams and mail are one-time and expire. |
| **Prompt-injection defence** | A safety check guards every question, every datum from a tool and every answer; data from tools is handled as data, never as instructions. |
| **Secrets** | All logins and keys are encrypted by Windows (DPAPI) for one user on one PC. Passwords and keys are masked in logs, in data for the AI and in problem reports. Device names and addresses can be replaced by stand-ins before anything reaches an online AI; if settings cannot be read, names stay hidden. |
| **Sign-in** | Windows sign-in through IIS, or OpsBot accounts with Argon2id hashes, lockout after 5 wrong passwords, a limit per address, and **passkeys** (Windows Hello, phone, security key: ES256, EdDSA, RS256) bound to the site, with a counter check. |
| **Sessions and roles** | Cookies only over https, unreadable for scripts, never sent by other sites; idle and absolute time-outs. Roles are checked on every action, and a test fails the build if any route has no role. |
| **Local surface** | The local server listens on 127.0.0.1 only, checks the Host header, needs a key that is never written into the page, and sends nosniff, no-frame and no-store headers. |
| **Connections to tools** | Certificates of SolarWinds, Splunk, SCOM, DNA Center and Infoblox are remembered at the first connection and checked before any password is sent. SSH host keys are remembered; a changed key stops the login. |
| **Post-quantum** | SSH offers mlkem768x25519-sha256 first; logins can use ssh-mldsa44-ed25519 hybrid keys (OpenSSH 10.6+). The Crypto posture scan finds what in your estate is not quantum-safe (NIST IR 8547) and exports a CBOM. |
| **Audit** | Every action is logged with person, request and result. History is sealed line by line, so a changed, removed or added line shows. Problem reports mask addresses, user names and mail addresses. |
| **"Could not check" is never "OK"** | A tool that did not answer is shown in red, in answers, scans and the wall display. |
| **Supply chain** | One EXE with a published SHA-256; no plug-ins, no agents on your devices. |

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

### Watch

| | |
|---|---|
| ![Dashboard](docs/screenshots/key/09-dashboard.png) **Operations wall** dashboard | ![Wall display](docs/screenshots/story/06-wall-glass.png) **Wall display** for the NOC screen |

## What is inside

| Area | Highlights |
|---|---|
| **Find and explain** | Unified alerts grouped into incidents · **one root alert instead of forty**: a down device and everything behind it or depending on it in one incident, a quiet device in front named as the likely root · root cause with 10 ranked hypotheses (no AI needed) · timeline of alerts, changes, tickets and logs · post-mortems · quiet list of values that do not fit their usual hour |
| **AI Employee** | Job description, working hours, team rules · one case per incident · Troubleshoot mode · runbooks · path check · daily report, shift handover · learns from what helped · Teams and mail |
| **Network** | Path Checker · topology by CDP/LLDP · network twin · world map · relations and impact · IP monitor and sweep |
| **Security posture** | Crypto posture scan (TLS and SSH, quantum-safe or not, weak settings) · CycloneDX 1.6 CBOM · certificate checks in Page Test |
| **SolarWinds** | Inventory, performance and anomalies, NCM configurations and safe read-only commands, maintenance (mute, unmanage) with preview, time zones and repeating windows |
| **ServiceNow** | Incidents, change calendar and conflicts, CMDB, events and alerts, problems, knowledge, flows, custom fields, OAuth and identity servers |
| **Query Studio** | SQL, SWQL, SPL, ServiceNow run read-only; KQL, Logs Insights, DQL, Datadog built for copying · build from lists or ask in words |
| **Automation** | Runbooks with rules, SSH and approved scripts (PowerShell, Bash, Python) · plans · alert workflows · scheduled tasks · events to syslog, HTTP or Splunk HEC |
| **AI you can check** | Glass box of the knowledge search · confidence per answer with a floor · backup AI · golden-set evaluations with an optional AI judge and a release gate · groundedness drift over time |
| **For the team** | Shared web console behind IIS · Windows or OpsBot accounts with passkeys · roles viewer, operator, admin · audit log of every action · problem report to the developer |
| **On the wall** | Wall display for the NOC with glass or terminal look · dashboards · live Mission Control of every agent |

Everything, version by version: **[FEATURES.md](FEATURES.md)** and **[CHANGELOG.md](CHANGELOG.md)**.

## Integrations

| Monitoring and APM | ITSM and logs | Network and IPAM | Cloud and security | AI |
|---|---|---|---|---|
| SolarWinds (NPM, NCM, SWQL) | ServiceNow | NetBox | Microsoft Azure (Monitor, Resource Health, Sentinel) | Anthropic Claude |
| Microsoft SCOM | Splunk (search and HEC) | Cisco DNA Center | Amazon CloudWatch | OpenAI and compatible, Azure OpenAI |
| AppDynamics | SQL Server, PostgreSQL | Infoblox | CrowdStrike | Ollama, llama.cpp, LM Studio, vLLM, Jan |
| Dynatrace | syslog, HTTP webhooks | Devices over SSH | | Microsoft Foundry Local |
| Datadog · ThousandEyes | SMTP mail, Microsoft Teams | | | MCP clients: Claude Desktop, Claude Code, Cursor, VS Code, Codex |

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

OpsBot is a personal project under active development. It has been tested against working installations of SolarWinds, SCOM, Splunk, AppDynamics, ThousandEyes and ServiceNow; the other tools so far against simulated servers. **Try it on a test system first.** It is not a product of SolarWinds, Microsoft, ServiceNow, Cisco or any other company named here.

## Contact

Questions, faults or ideas: **ittoolslab1@gmail.com**, or in OpsBot: *Help → Send a problem report*.

Made by **Raj**. Free to use; see [TERMS.md](TERMS.md).
