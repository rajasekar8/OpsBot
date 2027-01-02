# Changelog

All versions of OpsBot, newest first. Each version is one `opsbot.exe`; settings and logins carry over.

## 1.1.68 · 2027-01-02 · Is it really down? The AI Employee checks, tells the CI owner and acts on the answer
- **Is it really down?** A new page (and the AI Employee's first check of every node-down alert): OpsBot pings the device, tries a few ports when ping gets no answer, runs a **trace route**, reads the **uptime** with a saved SSH or SNMP login, and asks the monitoring tools. The verdict in one line: *false alert* (it answers and has been up since before the alert: the tool's path to it or the tool itself is at fault), *restarted* after the alert, *slow* (a high average ping or lost pings), *answers now*, *really down*, or *unsure*. The note for the ServiceNow ticket is written as an engineer would (ping, ports, trace route with every hop, uptime, the tool's word, the CI owner, the result); *Write the note* and *Resolve as false alert* (only for a false alert) are one click each. Reached from the Alerts page, the IP monitor and the menu.
- **The CI and its owner from the CMDB:** every check shows the CI's key details (environment, application, criticality, class, groups, location and fields of your own) and who to tell: managed by, then owned by, then the support group.
- **The best way for each step:** the CI and its owner come from the **ServiceNow AI agent (A2A)** when one is connected, else from a ServiceNow **MCP** tool an admin allowed, else from the ServiceNow API. The page and the note say where they came from.
- **The AI Employee works node-down alerts end to end:** each case starts with its plan; *Is it really down?* is its first finding; the note for the ticket waits for a click (or, approved by an admin, is written by itself, and a false alert is resolved after a second check five minutes later).
- **The CI owner hears it:** when a CI is really down, the AI Employee tells its owner the key details by **Teams** (a flow that writes to one person's chat) and/or **mail**: *Off*, *Ask me first* or *Agentic*, once per CI in the hours you choose.
- **The CI owner answers:** the message has a one-time **reply link** (Windows sign-in, 7 days). OpsBot reads the answer: what to write in the ticket becomes a work note, the people named are told, a runbook named becomes a fix proposal, planned work is noted. Each is a decision on the AI Employee page, or happens by itself where an admin ticks *Agentic*.
- **A smart IP monitor:** check by ping, by **ping then ports then the monitoring tools**, by ports only, or by the tools only, per list and per device. Each device has one state and a *Why*: a tool that stopped polling no longer hides a dead device, a tool's broken path no longer makes a live device look down, and a firewall that lets only the tool ping is learned. More intervals, pings per check, *down after N rounds*, a quick second look at down devices, and the load of the last hour in words.
- **The IP monitor tells people:** one message per round to a **Teams** channel and by **mail**, each change in **History** (and from there to syslog, Splunk or HTTP targets), and down devices in the **Alerts** list so the Incident Gateway, workflows and the AI Employee see them; *Send a test*.
- **For the AI, MCP, A2A and dashboards:** the assistant, AI apps and other agents ask the IP monitor and *Is it really down?* through the network check; dashboards get the IP monitor's tiles.

## 1.1.57 · 2027-01-01 · Only your tools, lighter on each, eight more tools
- **Only your tools, everywhere:** the Providers page puts your connected tools first, under *Connected*, and the others under *Add a tool* with a search box (a name like *Jira*, or what it is). The Overview shows a chip for each connected tool and one *Add a tool*. The menu shows the pages of connected tools, also in the Simple view; *More tools* shows the rest. Alert rules offer the alert sources of your connected tools.
- **A sharper assistant:** the assistant, AI apps over MCP and the REST API are offered the tools of the products you connected, together with OpsBot's own, so the AI chooses from a shorter list. OpsBot's A2A agent card says which tools are connected and offers one skill for each, so other agents know what they can ask.
- **Light on every tool:** the same question within seconds reaches a tool once, whichever page, person or agent asks it, also for tools that are asked by POST (Zabbix, New Relic, CrowdStrike, SCOM and the same Splunk search). Every page asks each tool the same way, so one answer serves them all. Each connected tool's card says how often OpsBot asked it in the last hour and how much was saved. *Refresh* always asks the tool itself.
- **Dashboards in a few clicks:** *Pick from your tools* on the Dashboards page offers the ready tiles of each connected tool and the alerts of every tool. Tick them (or *Tick all*), press *Make my dashboard*, see it at once with your data, change it and save it. Every tool comes with ready tiles; each alert tool gives its alerts by severity, how many are open, and the list.
- **Manage tools in the AI Platform Admin:** each connected tool with its health, its calls of the last hour and how many tools it gives to the assistant, MCP and A2A. *Disconnect* asks in the page whether to keep the saved details (it comes back at the next start or with *Reconnect*) or forget them; OpsBot stops reading the tool at once and every page follows. Admins only, each step in History. Tools that are not connected are one click from their card.
- **Eight more tools:** PagerDuty (US or EU), Zabbix 5.0 to 7.x (API token or user and password; OpsBot finds the right way for each version), Prometheus and Alertmanager (found by themselves at one address), Grafana (service account token), New Relic (user key and account, US or EU), Nagios Core and Nagios XI, PRTG (API key, or user name and passhash) and Jira Service Management (Cloud with e-mail and API token, or Data Center with a personal access token; the open requests of one project, optionally of some types). Their open alerts join the Alerts page with grouping, root cause, the AI Employee, rules and Teams cards, and the AI can read them. Read only.
- **Teams page:** every Teams channel in one place; *Save and send a test* in one click; *Used by* shows what posts to each channel; *Test* and *New channel* beside every channel list in OpsBot.
- **Check ServiceNow:** one button shows what the ServiceNow account may read, which OpsBot features work now, and a ready message for your ServiceNow admin with exactly what to allow. Right after *Connect*, the card says how many areas are readable. Sign-in and connection errors come with a plain fix.
- **Open in ServiceNow from Teams:** every Teams card OpsBot posts gets a button for each ServiceNow ticket it names, for example *Open INC0010001 in ServiceNow*.
- **The MIM bridge made simple:** paste your standing Teams meeting link, and in a major outage OpsBot posts a card with a *Join the MIM bridge* button and mails the MIM list with a calendar invite. A flow still works, now without extra steps in the flow; *Test the bridge* shows it in action.
- Keys of New Relic, Grafana and Dynatrace, and the PRTG and Nagios XI keys in addresses, are masked wherever text leaves OpsBot.

## 1.1.47 · 2026-12-31 · Your own look, and safer by default
- **Dark and light look:** one button in the top bar switches between dark, light and the Windows setting. Each person keeps their own choice, and all text stays easy to read in both looks; the sign-in page follows too.
- **Company look** (Settings, admins): add your company's emblem (PNG or JPEG) to the top bar and the sign-in page, and use your own main and top bar colours. Colours are fitted so text stays readable in the dark and the light look, and you choose the look everyone starts with.
- **ServiceNow queries are checked more strictly:** a condition OpsBot cannot read is refused, every ServiceNow operator is understood, and a comparison with another field is checked as well, so no query can reach a secret or a person's private details.
- **"Each person sees only their own records" is stricter:** a read that cannot be tied to a person is refused and written to the log; tables an admin adds are narrowed to the person's records too, or can be marked as holding no people's records. The Overview page works for everyone with this setting on.
- **Tools of other MCP servers are pinned:** when an admin allows a tool, OpsBot remembers exactly how it was described. If the server later describes it differently, the assistant stops using it, and the page *MCP and A2A* shows the old and new description side by side until an admin allows it again.
- A PDF that the reader cannot handle is named with a clear reason; the sign-in page no longer shows the server's name; the Knowledge page says who sees copied ServiceNow articles.
- Each release is checked for known security problems and for the licences of its open-source parts before it is published.
- New pictures in the guide, all from this version.

## 1.1.39 · 2026-12-31 · PDF files in Knowledge, smoother everyday use
- **PDF files in Knowledge:** drop PDFs into the Knowledge folder and search them like your other documents. Each PDF is read safely on its own, with a time and memory limit, so a damaged file never troubles OpsBot; the page says in plain words when a PDF cannot be read (damaged, password-protected, or scanned pictures without text).
- PDFs are read in the background: the page and searches answer at once, a new PDF shows *being read* for a moment, and after a restart everything is ready straight away. 200 PDFs of ten pages each are ready in about half a minute while OpsBot stays light.
- When a document is still being read, the answer says so, so a search never looks empty when it simply has not looked yet.
- **Maintenance windows across time zones:** every window gives the same times as before, and on the night the clocks jump forward a time that does not exist moves exactly to the moment of the change, also in places with a 30-minute change.
- The shared web page answers HEAD requests, so uptime monitors can check it.
- The sidebar button *What do you want to do?* shows its whole text.

## 1.1.34 · 2026-12-31 · Steadier under the hood
- Two OpsBots on one server never overwrite each other's settings or accounts.
- Programs that OpsBot starts get none of its open connections or files.
- Works with a proxy set in Windows for every connection.

## 1.1.28 · 2026-12-30 · Easier to make runbooks, workflows and plugins
- **Ten ready runbook examples** (network, Windows, Linux, network devices) and workflow examples to start from, each saying what it needs.
- **Sample plugins** to try at once and to copy: read a value from a REST API, check whether a service is healthy, hello.
- Friendlier first steps: the first page and an empty Alerts page offer the demo; clearer words on the main pages.
- A security review of everything new, with the person passed into every background run.

## 1.1.21 · 2026-12-30 · ServiceNow, deeper and safer
- **ServiceNow knowledge in the search by meaning** (admins switch it on): published articles copied once a day, answers name the article number.
- **Each person sees only their own records** on the shared web page (admins switch it on).
- **Work notes, field history and SLA time** of a ticket, with a warning when the SLA is near.
- **AI usage and cost log:** every AI call with feature, model and tokens, never the text.
- ServiceNow reads name their fields, and a guard keeps OpsBot away from sensitive tables.

## 1.1.15 · 2026-12-30 · Incident Gateway: resolve, read back, noise report
- The gateway resolves its ticket with your resolution code when the whole group is clear, and reopens it when the alerts come back inside the reopen window.
- It reads its tickets' state back from ServiceNow every 5 minutes: a ticket a person resolved or closed gets nothing more from OpsBot.
- **Noise report:** the noisiest alert groups of the last 7 days with a hint for a rule.

## 1.1.14 · 2026-12-30 · One outbox for every ticket
- The tickets of the AI Incident Manager, the escalation and runbooks can go through the gateway's outbox too, each with its own correlation id, the limits and retries.

## 1.1.13 · 2026-12-30 · Incident Gateway opens tickets
- *Propose* leaves each ticket to a person's click; *auto* sends what an admin's rule says. Every ticket has its own correlation id, so it is never opened twice; hourly and open limits, a storm brake, and retries.

## 1.1.12 · 2026-12-29 · ServiceNow tickets for monitoring
- Tickets of your group that ask to add or remove monitoring become one-click cards; done, checked again in SolarWinds, and noted on the ticket.

## 1.1.11 · 2026-12-29 · Monitoring asked in words
- *"Stop monitoring web-01 for 3 hours"* and *"add 10.20.9.50 to monitoring"* become one-click cards with a preview of the nodes, in the chat and on the AI Platform Admin page.

## 1.1.9 and 1.1.10 · 2026-12-29 · Every tool, and the CMDB against the tools
- The AI Platform Admin looks after every connected tool in depth.
- The CMDB is copied in small pages at a quiet time and compared with the monitoring tools: missing from monitoring, gone from the CMDB.

## 1.1.8 · 2026-12-29 · AI Platform Admin
- New page *AI Platform Admin*: the health of every connected tool, read only and cached, with a report to download.

## 1.1.7 · 2026-12-29 · Incident Gateway
- New page *Incident Gateway*: one ticket per group of alerts, notes instead of duplicates, held while flapping or in maintenance; first in shadow mode, showing what it would do.

## 1.1.6 · 2026-12-29 · Hand-over to the AI Incident Manager
- What the AI Employee cannot fix goes to the AI Incident Manager with all its findings, which opens the incident at once.
- Compact boxes on the AI Employee page; the SolarWinds platform health as a downloadable report.

## 1.1.5 · 2026-12-28 · Device logins
- Settings, *Device logins (SSH and SNMP)*: SSH logins and SNMP logins (v2c, or v3 with SHA / SHA-256 and AES-128) saved once, encrypted by Windows, with a Test that reads only.
- Runbooks: the step *Read over SNMP* (system, interfaces, a name such as sysName, any OID, walk).
- Adding nodes: *Test SNMP from this PC* with a saved SNMP login, beside SolarWinds' own test; nothing is added.
- The assistant opens Settings for SSH or SNMP credentials; the skills check has 119 requests.

## 1.1.4 · 2026-12-28 · AI Incident Manager with A2A and MCP
- Every answer of another tool's AI agent (A2A) or MCP tool goes into the ticket in its own part; before a ticket they are asked again (a switch, on at first).

## 1.1.3 · 2026-12-28 · Skills check
- Page Evaluations: **Run the skills check**: 117 everyday requests in 20 skills, each with the outcome it must have; all 117 handled right. Runs without an AI, in a second.
- Sharper understanding: "where", "how" and "can I" questions only read; adding an address counts as adding a node; a device with a metric shows its curve; "agents are silent" finds the hygiene report.

## 1.1.2 · 2026-12-28 · Follow-ups and honesty
- Follow-ups ("and web-02?", "what about yesterday?", "is it healthy?") are read from the question before; the answer starts with *Understood as: ...*.
- When the assistant cannot answer, it says so and offers the page that can.

## 1.1.1 · 2026-12-28 · Every page from the chat
- Ask for any of 48 pages in your own words and get it with an Open button.
- The assistant reads what is in maintenance now, the runbooks, the hygiene report and what the AI Incident Manager did.

## 1.1.0 · 2026-12-28 · AI Incident Manager
- New page *AI Incident Manager* (Watch): opens the ServiceNow incident when a case is not fixed in time, writes new alerts as work notes, links children to their root, and in a major outage (many devices or many users) opens a problem ticket and calls the MIM bridge in Teams through a flow. Off until an admin switches it on; every step has its own switch.

## 1.0.9 · 2026-12-28 · Network twin hop by hop
- A click on a connection lights only its way; a double-click shows both ends with live ports, every hop, whether it is a single point of failure, and advice. Ctrl+click two devices for the way between them.
- The AI Employee page shows *On this PC* (keep working with the window closed, start with Windows) on the right, above the live map.

## 1.0.8 · 2026-12-28 · Action cards and one-click removal
- Changes asked in the chat come as action cards: acknowledge, mute, add nodes, mail, ticket, runbook. Nothing happens before the click.
- Help → *Remove OpsBot or its logs*: delete the logs, remove everything, or remove but keep the settings. A sharing setup that no longer works is found at start and stopped with one click.
- Help shows all its buttons in a grid.

## 1.0.7 · 2026-12-28 · One request, many steps
- Requests with several parts are split into steps; the devices of one step go into the next; each step has its own answer, shown in a plan box.

## 1.0.6 · 2026-12-28 · REST API for scripts
- `/api/v1` with an OpenAPI 3.1 file and a reference page at `/api/docs`; API keys for viewers and operators on the page *API for scripts*; change requests from scripts wait for a person.

## 1.0.5 · 2026-12-27 · Custom properties on new nodes
- Adding nodes: one field per custom property of your SolarWinds; set on each new node once it is added and read back ("set" only when SolarWinds shows it, else "not set" with the reason).

## 1.0.4 · 2026-12-27 · Test SNMP first
- Adding nodes: SolarWinds tries the chosen SNMP credentials and adds nothing; you see which addresses answer, with name, vendor and model; the test is removed afterwards. In the change log as "test SNMP (nothing added)".

## 1.0.3 · 2026-12-27 · Custom properties for the assistant
- The assistant sees SolarWinds custom properties: it finds nodes by any value and counts nodes per vendor, type, status, version, location or custom property ("How many nodes per Site?"), also without an AI.

## 1.0.2 · 2026-12-27 · Full test pass
- Fixed: the network twin's deep poll, the root on the Overview right after start, causes in plain words, chart questions without an AI, maintenance with an end that had passed. Faster Overview and AI Employee page. Friendlier pages: not-connected pages say what the tool gives with a button to connect it; Performance and Root Cause offer devices worth a look; alert rings on the Overview; *Try asking* in the assistant; the hygiene page says what it can check.

## 1.0.1 · 2026-12-27 · Safe fixes
- With Deep investigation on, a fix is proposed only with a pre-flight check, a dry run where the tool has one, a check of the result after 10 minutes and a rollback; a fix that did not help is remembered. Nothing runs without a person's click.

## 1.0.0 · 2026-12-27 · Learning from confirmed outcomes
- Deep investigation orders its checks by what helped in cases a person confirmed (Right, or a written lesson); never from its own guesses.

## 0.99.0 · 2026-12-27 · Several causes and self-checks
- Two problems in one incident can be split (a person decides). A cause is called confirmed only when it is sure enough and passes its self-checks (time order, a check that could have proved it wrong).

## 0.98.0 · 2026-12-27 · Case graph
- Deep investigation knows what depends on what (devices, applications, back ends); a cause that is not upstream of the alerts is never "sure enough".

## 0.97.0 · 2026-12-27 · Deep investigation
- One switch in the job description, off at first: the AI Employee tests its likely causes in rounds, reading what best separates them from a fixed menu of read-only checks (the AI picks by number, never writes a command), and stops when sure enough or out of budget (4 rounds, 12 reads, 180 seconds).

## 0.96.0 · 2026-12-27 · Charts everywhere
- Metric and anomaly answers in the assistant come with a chart to keep as PNG, SVG or CSV; post-mortems, daily reports and handovers have time charts and pies, also in the mail; the hygiene report shows a ring and bars.

## 0.95.0 · 2026-12-27 · Chat follows the question
- The assistant reads the metric the question is about (memory, disk, interface); you choose which Splunk indexes are read; cases can be replayed in Evaluations.

## 0.94.0 · 2026-12-27 · Right or Wrong
- On solved cases, also as a one-time link in the mail: Right makes the conclusion a confirmed lesson; Wrong keeps it out of past cases and offers it to Evaluations.

## 0.93.0 · 2026-12-27 · Faster cases
- The slower sources (SCOM, ServiceNow history, A2A agents, AppDynamics, Dynatrace) are read side by side; after 120 seconds a part says "could not check in time".

## 0.92.0 · 2026-12-27 · A score for every conclusion
- Receipt, confidence and groundedness; a conclusion that names what no tool said becomes "AI draft, please check".

## 0.91.0 · 2026-12-27 · Look again when a case grows
- A case is looked at again when its severity rose or a device or alert joined; Teams and mail only when the severity rose.

## 0.90.0 · 2026-12-27 · The root device first
- A case with a root is investigated on the root device, with the checks that fit the alert (CPU, memory, disk, interface, path, relations).

## 0.89.0 · 2026-12-27 · Honest stages, work by impact
- "Root cause" is done only with a likely cause, else "No cause found"; new work is ordered by business impact, severity and users affected; daily reports and handovers have their own writer. Each newer behaviour has a switch in the folded Advanced part of the job description.

## 0.88.0 · 2026-12-27 · Evidence first
- The AI writer reads the strongest evidence first: likely cause, Dynatrace root cause, Path Checker, past cases, then alerts; "could not check" always last.

## 0.87.0 · 2026-12-27 · Area words, whole words only
- Area and ignore words match whole words in the incident's values, never in field names; after a change the page says which open incidents the new rule takes or leaves.

## 0.86.0 · 2026-12-26 · Business impact on cases
- Admins tag names (applications, services, devices) as critical, high or normal, one per line. Open cases are ordered by that tag first and then by users affected; each case shows its tag. A place for SLO burn is reserved.

## 0.85.0 · 2026-12-26 · Monitoring hygiene report
- A new page **Monitoring hygiene** lists AppDynamics agents down or old, health rules off or with no policy, hosts with no Splunk events for 24 hours, alerts that never fired (through Splunk's MCP server), the ten noisiest alert rules and ThousandEyes tests without an alert rule. Each part says whether it was checked, checked in part, could not be checked or is not connected. Viewers read and run it; admins set a weekly schedule with optional mail; Excel export.

## 0.84.0 · 2026-12-26 · Baselines from the tool first
- Whether a value is unusual is judged first by an allowed Dynatrace baseline tool, otherwise against the same hour of the 14 days before. Every answer names its method.

## 0.83.0 · 2026-12-26 · Dynatrace problem depth
- The detail of each open Dynatrace problem is read once and again only when the problem changes. The root cause entity Dynatrace names counts as evidence in Root Cause; cases show about how many users are affected.

## 0.82.0 · 2026-12-26 · Familiar or new
- Each case says whether its alert is new, rare, occasional or frequent on that device in the last 30 days, and names the alert that most often came in the 15 minutes before it. Limits are settings of the AI Employee.

## 0.81.0 · 2026-12-26 · Vendor AI as specialists
- Known read-only tools on the Dynatrace, Datadog, Splunk and ThousandEyes MCP servers join the Log, Application, Cause and Path specialists once an admin allows them. The page MCP and A2A shows which specialist uses each tool; a vendor server that cannot be reached is "could not check".

## 0.80.0 · 2026-12-26 · AppDynamics depth
- Business transactions with slow, very slow and stalled calls and the 95th percentile ("no data", never 0); errors by name; snapshots of failed and slow calls (masked, query parts hidden); health rules and the policies acting on them; nodes per tier with JVM/CLR numbers; database numbers. Cases with AppDynamics alerts get the same detail. Each part that cannot be read says "could not check".

## 0.79.0 · 2026-12-26 · OAuth sign-in for MCP servers
- Hosted MCP servers that want OAuth: OpsBot finds the vendor's authorization server from the MCP server, then uses client credentials or a person's one-time sign-in (PKCE S256, issuer checked, token only for that server, renewed by itself; secrets encrypted by Windows, never shown). Tested with Cloudflare's hosted MCP server.
- The answer of an A2A agent asked from the page stays on its card.

## 0.78.0 · 2026-12-26 · MCP and A2A, checked with the official SDKs
- Every MCP tool has a title, the full set of annotations and a description of every field; OpsBot's A2A card has skills with examples, security, provider and both versions. Checked in both directions against the official MCP TypeScript SDK and A2A JavaScript SDK.

## 0.77.0 · 2026-12-26 · Deep discover (Paris traceroute)
- Beside the normal path check: every path to a service through load-balancing routers, drawn with where it splits and joins. Asks for administrator rights; touches the firewall only when the routers' answers are blocked, and removes the rule afterwards.

## 0.76.0 · 2026-12-26 · Live reachability checks switch
- On the new Settings page: off, OpsBot sends no ping, TCP or SSH check of its own and device status comes from the monitoring tools ("No data from monitoring tools", never "down"). Every change in History with who and when.

## 0.75.0 · 2026-12-25 · Plugin template
- **Download plugin template** on the page MCP and A2A: a zip with a README (what a plugin is, the contract, the sandbox limits, how OpsBot picks it up), a table of languages, and a starter with a commented JSON file and a build script for Rust, C, Zig, AssemblyScript and TinyGo, plus a sample that reads one value from a REST API. Each starter was built and run in OpsBot before it was marked tested.
- Plugins that need their runtime set up first (TinyGo) now work.

## 0.74.0 · 2026-12-25 · MCP 2026-07-28
- OpsBot's MCP server and client speak MCP 2026-07-28 (server/discover, no handshake or session, version and client in each request, resultType on every result) and keep 2025-06-18 for older apps and servers. The page shows the version agreed with each server.

## 0.73.0 · 2026-12-25 · A2A agents without a card
- When a team gives only an agent's address and A2A version, OpsBot connects with them. The broken 0.51.0 download was removed.

## 0.72.1 · 2026-12-25 · Clearer texts
- The page MCP and A2A no longer names an order of use per tool, and asks for the PC's real address for the ServiceNow team.

## 0.72.0 · 2026-12-25 · Faster network scans
- The crypto posture scan and the IP sweep wait on the network with async work: many connections on one thread, all ports of a host at once (512 connections over a sweep, 64 hosts together).

## 0.71.0 · 2026-12-25 · ServiceNow tickets (option)
- Off until an admin switches on "Let OpsBot open and update incidents in ServiceNow". Then: an incident when a runbook fails (a click, or by itself where approved) or a case is escalated, work notes, the open tickets of a server. OAuth or user and password; a Test that writes nothing; what to ask the ServiceNow team for, with the reason for each.

## 0.70.0 · 2026-12-25 · Plugins
- WebAssembly plugins in a sandbox: no files, 64 MB, a fixed amount of work, the network only to listed hosts. An admin approves each one by fingerprint; a changed file needs the approval again. Plugins are runbook steps, and those that only read are tools of the assistant.

## 0.69.0 · 2026-12-25 · Crypto scan by site or group
- Choose SolarWinds devices by site, vendor, custom property or group; choose the pace (up to 5,000 endpoints, 1 to 16 at a time, pause, wait); let the scan repeat every 1 to 30 days.

## 0.68.0 · 2026-12-25 · Post-quantum SSH with fallback
- A login with an ssh-mldsa44-ed25519 key also holds an ed25519 key; a device older than OpenSSH 10.6 gets the ed25519 key in the same connection, by itself. A new post-quantum key pair comes with its ed25519 pair. The A2A form says what to ask the other team for.

## 0.67.0 · 2026-12-25 · Past-incident memory
- A new case of the AI Employee starts with up to 2 similar cases of the last 10 days (both a setting) and what helped then.

## 0.66.0 · 2026-12-25 · The AI Employee asks other agents
- A case asks the allowed A2A agents of the tools of its alerts about the device; runbooks get an "Ask an agent" step; the AI Employee page shows the agents and MCP servers it can ask, each with a status icon.

## 0.65.0 · 2026-12-25 · A2A, agent to agent
- OpsBot asks the AI agents of other tools by their agent card, in A2A 1.0 or 0.3, with a token or OAuth client credentials; other agents ask OpsBot with its A2A key. Page "MCP and A2A" with a status icon per agent.

## 0.64.0 · 2026-12-25 · MCP client
- OpsBot uses the MCP servers of other tools: lists their tools, an admin allows the read-only ones, the assistant calls them. Top icon "MCP and A2A".

## 0.54.0 to 0.63.0 · 2026-12-25 · Built for large estates
- SolarWinds nodes read in pages (up to 500,000) and shared; a device index for questions; bulk SolarWinds reads with a longer wait; row limits added to queries; SCOM alerts asked per device and its health shared; twin snapshots shared and compressed; history writes only what changed; ping rounds 128 at once; a local store of devices and events with full-text search, used when a tool is slow; the page cached and compressed, at most 64 calls at once.

## 0.53.0 · 2026-12-25 · Faster with many devices, and a fix
- Fix: 0.51.0 could not draw its page because of a mistake in one script; every release now checks every script of the page.
- Root alerts stay fast in large networks (tested with 20,000 devices and 400 down at once).
- One shared list of alerts for the AI Employee, workflows, history, the timeline, dashboards and every open page; read again after 45 s, after a change, when newer links are known, and by Refresh.

## 0.51.0 · 2026-12-25 · Interface traffic from every tool
- Performance → Interface traffic reads Cisco DNA Center (Assurance), Dynatrace (network cards of hosts) and Datadog (SNMP with Network Device Monitoring) next to SolarWinds, in the same list and chart; "Interfaces from" chooses, the first tool that knows the device answers by default.

## 0.50.1 · 2026-12-24 · The root alert in the demo
- The demo company has a camera and an access point behind the switch that is down; the Alerts page shows the switch as the root cause of one incident.
- Clearer reason under a root incident; a group of similar alerts names its first device.

## 0.50.0 · 2026-12-24 · One root alert instead of forty
- A device that is down and the alerts of everything behind it or depending on it become one incident led by the root, marked on the Alerts page; the AI Employee works one case.
- Several down devices behind a device that sent no alert: that device is named as the likely root.
- Uses the links OpsBot already knows; without them alerts are grouped as before.

## 0.49.1 · 2026-12-24 · Small update
- A software list that was not meant to be shared is no longer inside the program.

## 0.49.0 · 2026-12-24 · Post-quantum readiness, passkeys, how a page is built
- Crypto posture: TLS and SSH endpoints checked for quantum-safe key exchange, certificate and host keys, old TLS and weak ciphers; Excel and CycloneDX 1.6 CBOM; the assistant answers "which servers are not quantum-safe?".
- SSH logins can use ssh-mldsa44-ed25519 hybrid keys (OpenSSH 10.6+), by choice; "Make a new key pair".
- Passkeys for OpsBot accounts on a shared OpsBot, as a second step after the password; admins remove lost ones.
- Page Test shows how the page is built: its servers grouped by what they do.
- Microsoft Foundry Local found by "Find local AI". History lists unusual values quietly.
- The Password button of a shared OpsBot opened a "not found" page: fixed.

## 0.48.0 · 2026-12-24 · Safer and steadier
- Troubleshoot mode: the check and the rollback follow only a fix that really ran; a fix that could not run can be tried again; a check that could not run is never shown as fine; a fix runbook can name its own check; at most 3 automatic fixes per runbook and device a day; alerts matched by whole words.
- Certificates of SolarWinds, Splunk, SCOM, DNA Center and Infoblox are remembered at the first connection and checked before any password is sent.
- Reading one tool no longer waits for other readers of the same tool. Settings are saved all or nothing.
- On a shared OpsBot people see their own questions in Mission Control, and an admin sends the problem report.

## 0.47.0 · 2026-12-24 · Troubleshoot mode, decisions from Teams and mail
- **Troubleshoot mode** of the AI Employee: every case goes acknowledge → root cause → sign in and check → test → fix → verify → tell → close, shown as stages on the case, in Teams and in the mail.
- Fix runbooks run by themselves only where an admin approved them in advance (at most 3 times per case in 24 hours), then the device is checked again and a failed check runs the rollback. Otherwise the fix waits for a person.
- One-time buttons in the Teams card and the mail (Acknowledge, Run the fix, Decline) open the team page and act in the person's name; the result goes back to Teams. No Entra app needed.
- "What do you want to do?": tasks in words and the page that does it.

## 0.46.0 · 2026-12-24 · Every action in the log, problem report
- **Help → Send a problem report:** the log of the last day, 5 days, 30 days or the whole log, with a note, as a small zip; passwords and keys always masked, IP addresses by choice; mailed to the developer or saved for your own mail.
- **Every action in the log:** each action with person, outcome and time; every error with its text; refusals of rights; History events and audits; every tool call of the AI and the agents; secrets masked; roll-over at 20 MB.
- Windows Defender Firewall no longer asks: the web server page checks a free port on this PC only.

## 0.45.0 · 2026-12-24 · Rerank by the local AI, zoom of the maps
- An AI in your own network rates the knowledge candidates 0 to 10; only helpful ones are given, best first. Shown as step 4c in the inspector.
- Zoom, move, fit and full screen for the links map, relations and the network twin.

## 0.44.0 · 2026-12-24 · AI judge, deep poll sign-in, ways back
- Evaluations can be judged by the main or the backup AI (right, partly, wrong, with a reason); it advises or counts for the gate.
- Network twin deep poll signs in through NCM, DNA Center Command Runner, a saved SSH login, or a login typed for one poll and never kept.
- "Whole network" and "Clear" after a search on Network Map and Network Twin.

## 0.43.0 · 2026-12-23 · Backup AI and confidence
- A second AI service answers when the main one fails, and it is said.
- A confidence on every answer with the reason for every point lost; answers below an admin's floor are held back with the draft one click away.

## 0.42.0 · 2026-12-23 · Wall display
- Full-screen view for the operations room: state word, clock, big tiles, incidents, live map, AI team, ticker; *CANNOT CHECK* in red; glass or terminal look; `#wall`.

## 0.41.0 · 2026-12-23 · Local database and stored graph
- A database with vector search inside the EXE. The graph of relations is kept after every reading with first and last seen; it answers at once after a restart; new and gone links are shown.

## 0.40.0 · 2026-12-23 · Evaluations
- Golden set, scores for grounded, recall and relevance, release gate, a bad answer becomes a test in one click. Embeddings from a service of their own.

## 0.39.0 · 2026-12-23 · Search by meaning
- Embeddings of your AI service fused with the word search by Reciprocal Rank Fusion; off until an admin builds the index.

## 0.38.0 · 2026-12-23 · Glass-box AI
- Knowledge "How it works": passages, words and their worth, every candidate with its score and why. Mission Control keeps what the team knew per question; groundedness over time with drift marks.

## 0.37.0 · 2026-12-23 · Query Studio and script steps
- One page for SQL, SWQL, SPL and ServiceNow (run read-only) and KQL, Logs Insights, DQL, Datadog (for copying); from lists, ready-made or in words.
- Runbook script steps (PowerShell, Bash, Python) after an admin approved the script once.

## 0.36.0 · 2026-12-23 · Feels live
- Freshness beside every title, numbers that count and flash, trend lines, alerts on a line of time, a friendlier assistant.

## 0.35.0 · 2026-12-23 · AI writes for you
- Knowledge articles from solved tickets and cases; mail drafts for managers or engineers; SQL "ask in words" and "explain the result".

## 0.34.0 · 2026-12-22 · Easy to use
- Grouped menu, Simple view for new installations, find a page, an Explain helper on every page, "In short" summaries.

## 0.33.0 · 2026-12-22 · Native tool calling
- OpenAI, Azure OpenAI, Claude and Ollama models call OpsBot's tools directly; arguments checked; older models keep working.

## 0.32.0 · 2026-12-22 · Who is behind a hop
- Provider, AS, prefix, registry record and contacts of internet hops; private addresses never looked up outside; answers cached.

## 0.31.0 · 2026-12-22 · Network twin
- L2/L3 model from NCM configurations, SolarWinds routing tables, NetBox and DNA Center; snapshots and diff; path model A to B with no packet sent; careful deep poll of one device; AI tool `twin_query`.

## 0.30.0 · 2026-12-22 · Topology by neighbours
- From one device along CDP and LLDP neighbours through NCM or SSH, drawn live; compared with the known map.

## 0.29.0 · 2026-12-22 · Summaries first, events out
- Key numbers before details for SCOM, SolarWinds, NetBox and DNA Center. Events to a SIEM by syslog (UDP, TCP, TLS), HTTP POST or Splunk HEC.

## 0.28.0 · 2026-12-22 · ServiceNow in depth
- Summary of 16 key numbers, events and alerts, problems, knowledge, flows, custom fields; OAuth and identity servers (Keycloak, Okta, Entra ID, Ping); records from drafts after a typed confirmation.

## 0.27.0 / 0.27.1 · 2026-12-21 · Drafts & Checks, live map
- Change plans, problem records, knowledge from transcripts, risky-command checks. A live map in Mission Control and beside the AI Employee.

## 0.26.0 · 2026-12-21 · NCM configurations
- Changes, configurations with secrets hidden, compare, read-only commands on up to 10 devices.

## 0.25.0 · 2026-12-20 · The demo
- An invented company with a fault you start and solve; nothing real is touched.

## 0.24.0 · 2026-12-20 · Where am I?
- Live animated map of the PC, gateway, DNS, the way out and your tools; arrange the menu; Help and about.

## 0.23.0 · 2026-12-20 · Path Checker
- Router by router with TCP ports; where a fault starts; compare with a baseline; watch a path; the AI Employee checks paths of its cases.

## 0.22.0 · 2026-12-20 · Send by mail
- Every table that can be saved as Excel can be sent by mail.

## 0.21.0 · 2026-12-20 · Lists from Excel
- Node lists from Excel or CSV for maintenance; page test as picture; AppDynamics in "find a device".

## 0.20.0 · 2026-12-20 · For audits and reviews
- History sealed so tampering shows; post-mortems; what you will not see during maintenance; a good question becomes a plan.

## 0.19.0 · 2026-12-20 · Answers you can check
- Evidence under every answer; names hidden from online AI.

## 0.18.0 · 2026-12-20 · Microsoft Teams
- Cases, reminders, escalations, reports and results in your Teams channels with "Open in OpsBot".

## 0.17.0 · 2026-12-20 · Runbooks
- Your troubleshooting steps done by OpsBot: ping, trace, ports, DNS, certificate, SSH commands, rules after every step.

## 0.16.x · 2026-12-18 · Accounts and SQL Studio
- Sign-in page with Windows or OpsBot accounts (Argon2id, lockout); read-only SQL Studio for SQL Server and PostgreSQL.

## 0.15.0 · 2026-12-18 · One OpsBot for everyone
- One button sets up IIS with Windows sign-in, certificate and firewall; roles viewer, operator, admin.

## 0.14.0 · 2026-12-18 · History
- Everything that happened, kept for 13 months, optionally in your SQL Server or PostgreSQL.

## 0.13.0 · 2026-12-17 · Maintenance windows and a real job for the AI Employee
- Time zones, calendars and repeating windows; job description, tasks in plain words, shift handover; a new animated look.

## 0.12.0 · 2026-12-17 · Dashboards, world map, relations
- Nine dashboards, dashboards from a chat sentence, world map of sites, relations and impact, All Features page.

## 0.11.0 · 2026-12-17 · Maintenance in SolarWinds
- Mute, unmanage, add and remove nodes with preview, confirmation and verification.

## 0.10.0 · 2026-12-17 · All specialists, timeline, plans
- 17 specialists, Timeline of all tools, ready and own plans.

## 0.9.x · 2026-12-17 · Azure and CloudWatch
- Azure Monitor, Resource Health, Sentinel; CloudWatch alarms. SCOM sign-in fixed.

## 0.8.0 · 2026-12-17 · AppDynamics and ThousandEyes
## 0.7.0 · 2026-12-17 · Compare inventories, NetBox, DNA Center
## 0.6.0 · 2026-12-17 · The AI Employee
## 0.5.0 · 2026-12-17 · Splunk and Microsoft SCOM
## 0.4.0 · 2026-12-17 · ServiceNow
## 0.3.0 · 2026-12-17 · A team of specialists
## 0.2.0 · 2026-12-17 · Knowledge, page monitor, workflows, MCP, local AI
