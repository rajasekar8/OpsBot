# OpsBot guide

A runbook for using OpsBot day to day: first start, connecting tools, where to look for what, the incident flow from start to finish, the AI Employee, AI and MCP, and running OpsBot for a whole team.

Every feature step by step, with what to ask your tool teams for: **[RUNBOOK.md](RUNBOOK.md)**.

Contents
1. [First start in 5 minutes](#1-first-start-in-5-minutes)
2. [Where do I look for ...?](#2-where-do-i-look-for-)
3. [The incident flow, end to end](#3-the-incident-flow-end-to-end)
4. [The AI Employee](#4-the-ai-employee)
5. [Asking the assistant](#5-asking-the-assistant)
6. [Network: path, map, twin](#6-network-path-map-twin)
7. [Automation: runbooks, plans, workflows](#7-automation-runbooks-plans-workflows)
8. [AI: providers, knowledge, trust](#8-ai-providers-knowledge-trust)
9. [Connect your AI app (MCP), other agents (A2A) and plugins](#9-connect-your-ai-app-mcp-other-agents-a2a-and-plugins)
10. [One OpsBot for the team (IIS)](#10-one-opsbot-for-the-team-iis)
11. [Safety and data](#11-safety-and-data)
12. [When something goes wrong](#12-when-something-goes-wrong)

---

## 1. First start in 5 minutes

1. **Download** `opsbot.exe` and `opsbot.exe.sha256` from the latest release. Check: `Get-FileHash .\opsbot.exe -Algorithm SHA256`.
2. **Start** `opsbot.exe`. Windows SmartScreen may ask on the first start: *More info → Run anyway*. A window opens; nothing is installed.
3. **Try the demo first** (optional): *Help → Open the demo*, or `opsbot.exe --demo`. Press **Start the fault** in the yellow bar and follow the story: a firewall change blocks the web shop, the AI Employee opens a case and finds the cause.
4. **Connect your first tool:** *Settings → Providers*. Type its name into **Find a tool** under *Add a tool* (SolarWinds, ServiceNow, Splunk, Zabbix, PRTG, Jira ... 22 in all), enter the address and an account that may **read**. It moves up under *Connected*, and from then on its pages, alerts, dashboard tiles and tools for the AI appear everywhere; tools you do not connect stay out of the way.
5. **Connect an AI** (optional): *Investigate → Assistant → AI service*. Claude, OpenAI, Azure OpenAI, a compatible server, Ollama on your network, or the built-in local model launcher. Without AI, OpsBot still finds causes and shows the specialists' findings.
6. **Start the AI Employee** (optional): *Watch → AI Employee → Job description*, then **Start work**.

> New installations show a **Simple view** with the 14 most used pages. *Show all pages* at the end of the menu shows everything. Type into **Find a page** what you want to do ("configuration", "map", "logs").

## 2. Where do I look for ...?

| I want to ... | Go to | What you get |
|---|---|---|
| know if anything is wrong right now | **Overview** | One sentence, key numbers, open incidents, node health |
| see every open alert of every tool | **Alerts** | Alerts grouped into incidents, with the reason and actions |
| make a dashboard of one tool or several | **Dashboards → Pick from your tools** | Tick ready tiles, see it at once with your data, save it |
| set up Teams channels | **Teams** | Every channel in one place, save and test in one click, where each one is used |
| see what the ServiceNow account may read | **ServiceNow → Check the connection** | What works in OpsBot, what to ask the ServiceNow admin for |
| manage the connected tools | **AI Platform Admin → Manage tools** | Health, calls of the last hour, Disconnect and Reconnect (admins) |
| know whether a device is **really down** | **Is it really down?** (or the button on a down alert) | Ping, ports, trace route, uptime, the tools, the CI and its owner; the note for the ticket |
| watch addresses and be told | **IP Monitor** | Ping, ports and the tools' status with a *Why*; Teams, mail, History, Alerts |
| know **why** something is broken | **Root Cause** (or *Find root cause* on an incident) | Ten causes ranked by evidence, five whys, the change shortly before |
| see what happened before an alert | **Timeline** | Alerts, changes, tickets and log errors of all tools on one time line |
| ask in my own words | **Assistant** | An answer from the specialists' findings, with evidence and confidence |
| follow what the AI is doing right now | **Mission Control** | Every agent live, each question as a swimlane, what the team knew |
| see the cases the AI Employee is working | **AI Employee → Cases** | Case, findings, checks, path, proposals waiting for me |
| approve or refuse what the AI proposes | **AI Employee → Decisions** (top of the page) | Proposals with a preview; nothing happens without your click |
| check where a connection breaks | **Path Checker** | Router by router, TCP ports, where the fault starts, who runs each internet hop |
| see how devices are connected | **Network Map** (links, neighbours, world map, relations) | Topology, what depends on a device, the way between two things |
| model routing without touching devices | **Network Twin** | L2/L3 model, changes since yesterday, path A to B with no packet sent |
| know what changed on a device | **NCM Configs** | Configuration changes and a line-by-line compare |
| mute or unmanage nodes for maintenance | **Maintenance** | Preview, time zones, repeating windows, what you will not see |
| check a slow web page | **Page Test** | Every request with its times, certificate, headers |
| run my troubleshooting steps automatically | **Runbooks** | Ping, ports, SSH commands, approved scripts, rules |
| query a tool in its own language | **Query Studio** | SQL, SWQL, SPL, ServiceNow (read-only), KQL and more for copying |
| write a change plan, problem record or mail | **Drafts & Checks** | Drafts with impact and rollback, never sent by themselves |
| put OpsBot on the NOC screen | **Wall Display** | Full screen, state word, tiles, incidents, map, terminal look |
| know if the AI's answers are still good | **Evaluations** | Golden set, scores, release gate |
| see who did what | **History** | Every event and action, searchable, sealed against tampering |
| connect Claude Desktop, Cursor ... | **Connect AI** | One MCP connection, the read-only tools of the tools you connected |
| report a problem with OpsBot | **Help → Send a problem report** | The log as a small zip to the developer |

Every page has an **Explain** button beside its title: it says what the page is for and what stands out right now. In OpsBot itself, **What do you want to do?** (under *Find a page*, and in *Help*) holds this table: type a few words and click the row.

## 3. The incident flow, end to end

What happens from the first alert to the closed case, and who does what.

```mermaid
flowchart TD
    A[Alert in SolarWinds, SCOM, Splunk, ServiceNow ...] --> B[OpsBot groups alerts into one incident]
    B --> C[AI Employee opens a case]
    C --> D[Specialists collect evidence in parallel<br/>alerts · changes · logs · network · history]
    D --> E[Runbook: Can the device be reached?<br/>and your own runbooks]
    E --> F[Path check for connection faults]
    F --> G[Root cause ranked + likely fix<br/>similar solved cases and knowledge]
    G --> H[Mail and Teams: cause, evidence, next steps]
    G --> I{Proposal needs a change?<br/>acknowledge, note, mute ...}
    I -->|Approved in advance, or a person clicks yes<br/>in OpsBot, Teams or the mail| J[OpsBot makes the change and verifies it<br/>rollback if the check fails]
    I -->|No| K[Nothing happens]
    J --> L[Follow-up: solved? back again? nobody took it?]
    H --> L
    L --> M[Case closed · what helped is learned · post-mortem]
```

**Step by step, by hand or by the AI Employee**

| Step | Where | Notes |
|---|---|---|
| 1. See it | Overview, Alerts, Wall Display | One incident per fault, not one line per alert |
| 2. Acknowledge | Alerts → incident → Acknowledge | Preview first; written to History with your name |
| 3. Find the cause | Find root cause | Works without AI; the evidence is listed |
| 4. Check the device | Runbooks, Network tools, Path Checker | SSH commands with logins encrypted by Windows; a changed device key stops the login |
| 5. Look deeper | Assistant, Timeline, Query Studio | Ask "what changed on fw-fra-01 in the last hour?" |
| 6. Fix | Troubleshoot mode with fix runbooks, Maintenance, or your own tools | A fix runs by itself only where an admin approved the runbook in advance; otherwise a person decides in OpsBot, Teams or the mail |
| 7. Verify | Run the check again (runbook, path, page test) | The AI Employee notices when the alert clears |
| 8. Tell | Mail and Teams from the case, Drafts & Checks → Mail | Daily report and shift handover too |
| 9. Learn | Case → What helped; Drafts → Knowledge from past tickets | Used for the next similar case |

## 4. The AI Employee

**AI Incident Manager** (page *AI Incident Manager*): when a case is not fixed in time it opens the ServiceNow incident, adds new alerts as work notes, links children to their root, and in a major outage opens a problem ticket and calls the MIM bridge in Teams. An admin switches it on; every step has its own switch.

**Incident Gateway** (page *Incident Gateway*): one ticket per group of alerts, notes instead of duplicates, nothing while flapping or in maintenance. Shadow shows what it would do, propose leaves each ticket to a person, auto follows an admin's rule. It resolves a ticket when the alerts are clear, reopens it when they come back, and its noise report shows the noisiest alert groups.

**AI Platform Admin** (page *AI Platform Admin*): the health of every connected tool, the CMDB against the monitoring tools, and monitoring changes asked in words or in ServiceNow tickets, each a one-click card with a preview.

### Node-down alerts: is it really down, and who owns it?

For an alert that says a device is down, the AI Employee first writes its plan, then checks it as an engineer would: ping, ports, trace route, the uptime (choose an SSH or SNMP login on the page *Is it really down?*), and the monitoring tools. A device that answers and has been up since before the alert is a **false alert**: the tool's path to it or the tool itself is at fault.

- The CI and its owner come from the ServiceNow AI agent (A2A), a ServiceNow MCP tool or the ServiceNow API, whichever is connected first.
- The note for the ticket waits for your click on the AI Employee page, in Teams or in the mail. An admin can let it write the note by itself, and resolve a false alert after a second check five minutes later.
- In the job description, **Tell the CI owner**: *Off*, *Ask me first* or *Agentic*; a Teams flow that writes to one person (Power Automate: *When an HTTP request is received*, then *Post message in a chat* as Flow bot to the address in `to`) and/or mail.
- The owner's message has a reply link: they sign in and write what to put in the ticket, what to do, or whom to tell. OpsBot turns it into decisions, or acts where an admin ticked *Agentic*.

### Troubleshoot mode

Switch it on under *AI Employee → Job description → Troubleshoot mode* (admins). Every case then goes through these stages, shown on the case, in its Teams card and in its mail:

| Stage | What happens | Needs a person? |
|---|---|---|
| Acknowledge | Acknowledges the alerts in SolarWinds with the case note | Yes, unless an admin ticked *Acknowledge alerts without asking* |
| Root cause | Ranked causes and the likely fix | No |
| Sign in and check | Runs the runbooks for this alert (SSH commands with saved logins) | No |
| Test | Path check or the first runbook | No |
| Fix | Runs the runbook that *fixes these alerts* | Only if the runbook is not *approved in advance* |
| Verify | Checks the device again; a failed check runs the *rollback* runbook | No |
| Tell | Mail and Teams with the stages and buttons | No |
| Close | When the alerts are gone | No |

**Make a fix runbook:** *Runbooks → New runbook*, write the steps, then under *Troubleshoot mode*: the alert words it fixes, *Approved in advance* (it then fixes by itself, at most 3 times per case in 24 hours), and a rollback runbook.

**Decide from Teams or a mail:** the case card in Teams and the mail carry buttons such as *Acknowledge*, *Run the fix* and *Decline*. A button opens OpsBot's team page (sign in with Windows), shows what it will do, and after *Confirm* acts in your name. Each button works once, for 24 hours; the result is posted back to the Teams channel. This needs OpsBot running as the team web server, and no Entra app.

![Decide from Teams](screenshots/key/11-decide-from-teams.png)

### The job description

- **Job description:** name, role, working hours and time zone, what to look after (areas, words), what to ignore, team rules ("never suggest a restart of a production server during office hours"), mail and Teams, reminder and escalation times.
- **Outside working hours:** take only critical alerts, rest, or work as usual.
- **Tasks:** write them in words ("Check all disks every Monday at 9 Berlin time and mail me") or pick a ready one; the result can be mailed every time or only when it changed.
- **Decisions:** what it wants to change waits at the top of the page with a preview. Yes, No, or change it first.
- **Conclusions** are written by fixed rules unless you let an AI write them. With an online AI, alert texts and device names go to that service; with a local AI nothing leaves your network.
- **Past cases:** a new case starts with similar cases of the last days (default 10 days, 2 cases; 0 days switches it off).
- **ServiceNow on escalation:** tick *When it escalates, also open a ServiceNow incident* (needs ServiceNow tickets switched on, see section 9).
- **Keeps working** when the window is closed (job description: *Work when OpsBot is closed*), and can start with Windows.

## 5. Asking the assistant

Good questions name a device, a time or a symptom: *"Why is erp-db-01 slow?"*, *"What changed before the shop went down?"*, *"Morning check please"*, *"Create a dashboard with SolarWinds and ServiceNow data"*.

Ask for more than an answer:
- **Several steps:** *"Which nodes are down, then acknowledge them"*: a plan, one answer per step.
- **Changes:** an **action card** shows what would happen; nothing happens before your click.
- **Pages:** *"Open the twin"*, *"where do I mute nodes?"*: the page with an Open button.
- **Follow-ups:** *"and web-02?"*, *"what about yesterday?"*; the answer says how it understood you.

Under every answer:
- **Confidence** (0 to 100) with the reason for every point lost.
- **Evidence:** what was read, by whom and how old; what could not be checked; where each name in the answer stands.
- **Not right? Make it a test case:** turns the question into an evaluation case.
- **See how this was made:** opens Mission Control at this question.

## 6. Network: path, map, twin

- **One connection in the twin:** click a line to light only its way, double-click for both ends, every hop and whether it is a single point of failure; Ctrl+click two devices for the way between them.

- **Path Checker:** enter a host and ports. Each hop shows delay and loss; internet hops show their provider. The verdict names the place: own network, firewall, provider, application or target. *Watch* repeats it on a schedule.
- **Network Map:** links between devices (zoom, drag, full screen), *Find by neighbours* (CDP/LLDP hop by hop through NCM or SSH), world map, relations with *what needs this* and *what loses its way if this fails*, and changes of the links over time.
- **Network Twin:** built from saved data only, no device is asked by the timer. Each refresh is a snapshot compared with the one before. *Path model A to B* walks the routing tables. **Deep poll** asks one device with read-only commands; sign in through NCM or DNA Center (their own credentials), a saved SSH login, or a user and password typed for that one poll.

## 7. Automation: runbooks, plans, workflows

- **Device logins:** save SSH and SNMP logins once in **Settings → Device logins**; runbook steps (SSH commands, Read over SNMP) and Test SNMP from this PC use them.

- **Runbooks:** steps (ping, trace, ports, DNS, certificate, SSH command, script, ask an A2A agent, plugin, wait) with rules after each step: *if the result contains X go to step N, else end*. Run by hand, as a task, for new alerts, or by the AI Employee. Admins write them, operators run them; the AI model can do neither.
- **Scripts:** PowerShell, Bash or Python; an admin approves a script once, then it runs until its text changes.
- **When it fails:** each runbook can offer a ServiceNow incident (a button on the run) or open one by itself, when ServiceNow tickets are switched on.
- **Plans:** several checks with one result (morning check, before a change); your own or drafted by AI.
- **Workflows:** rules for alerts by similarity: mail, Teams, report or an approved script; send events to a SIEM.

## 8. AI: providers, knowledge, trust

- **Providers:** Claude, OpenAI, Azure OpenAI, compatible servers, Ollama, llama.cpp (built-in launcher), or the shared Riyaan service with daily limits. A **backup AI** answers when the main one fails.
- **Hide names from online AI:** device names, addresses, people and sites leave as stand-ins.
- **Knowledge:** OpsBot's articles plus your folder (Word, PDF, text, Markdown, CSV, JSON, logs). *Knowledge → How it works* shows how a question is matched step by step. **Search by meaning** (embeddings) and **rerank by a local AI** are off until an admin switches them on.
- **Trust:** a confidence on every answer, a floor that holds weak answers back, **Evaluations** with a golden set, an optional AI judge and a release gate, and groundedness over time in Mission Control.

## 9. Connect your AI app (MCP), other agents (A2A) and plugins

*Connect AI* shows the configuration for Claude Desktop, Claude Code, Cursor, VS Code, Codex and other MCP apps, over stdio or HTTP with a key. The app is offered the tools of the products you connected (and OpsBot's own), so it never sees a tool it cannot use. The app then reads every connected tool through OpsBot with **43 read-only tools**. Every call appears live with the app, time and result.

The **MCP and A2A** page (the hub icon at the top) is where OpsBot reaches other tools:
- **MCP servers:** add the server of a tool (an https address or a program on this PC), press *Discover*, and allow the tools marked read-only. The assistant then uses them.
- **A2A agents:** add an agent by its card address or domain, with its sign-in (none, a token, or OAuth client credentials) and the tool it belongs to; tick whether the assistant and the AI Employee may ask it. *What to ask the team of the other tool for* lists what you need. To let other agents ask OpsBot, press *Make OpsBot's A2A key* and give them the key and OpsBot's card address.
- **ServiceNow tickets:** switch on *Let OpsBot open and update incidents in ServiceNow*, fill in the instance, sign-in, assignment group and category, and press *Test* (it writes nothing). *What to ask your ServiceNow team for* lists every item with the reason.
- **Plugins:** put a plugin's `.wasm` and `.json` into the plugins folder shown on the page, read what it may reach, and approve it. *How to write a plugin* gives the contract.

## 10. One OpsBot for the team (IIS)

1. On a Windows server: *Settings → Web Server → Set up*. Windows asks once for administrator rights; OpsBot turns on IIS, makes or uses a certificate, sets up Windows sign-in, the firewall rule and a task that keeps OpsBot running.
2. Everyone opens the https address and signs in **with Windows** or with an **OpsBot account** (made by an admin; the person chooses a password at first sign-in).
3. **Roles:** *Viewer* sees and asks; *Operator* also acknowledges, mutes, runs runbooks and plans; *Admin* also connects tools and the AI and changes settings. Every action is written with the person's name.
4. To update the server, start the new `opsbot.exe` on it and answer *Yes*. After an update, open *Settings → Web Server* and press *Save* once, so the server's setup is current.
5. **Your company's look:** *Settings → Company look* (admins) adds your emblem and colours to every page and the sign-in page; each person still chooses dark or light with the button in the top bar.

## 11. Safety and data

- The AI and MCP only read. Changes need a person, a preview and a click, and are verified.
- Logins are encrypted by Windows for one user on one PC; connect again on a new PC.
- Only the tools and the AI you choose are contacted. Private addresses are never looked up on the internet.
- Every action, error and tool call is in `Documents\Ops_Bot\Output\opsbot.log` with secrets masked; History is sealed against tampering.

## 12. When something goes wrong

| Symptom | Try |
|---|---|
| A page says "could not check" | *Settings → Health*: which tool fails and why (sign-in, timeout, circuit breaker) |
| The AI does not answer | Assistant → AI service → Test; set a backup AI; OpsBot still shows the findings |
| The window stays white | Install Microsoft Edge WebView2, or OpsBot opens in your browser |
| SmartScreen blocks the EXE | *More info → Run anyway*, after checking the hash |
| Anything else | **Help → Send a problem report**: the log as a small zip to the developer, passwords and keys masked |
