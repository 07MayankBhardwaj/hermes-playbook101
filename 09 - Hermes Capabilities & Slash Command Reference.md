# 09 - Hermes Capabilities & Slash Command Reference

[[00 - Hermes Agent Course Hub|← Back to Master Hub]]

---

## ⚡ Master Slash Command Reference

Hermes Desktop and channel bots support specialized slash commands to control agent state, standing goals, cron jobs, and persona switching.

| Slash Command | Parameters | Description & Usage Example |
| :--- | :--- | :--- |
| `/goal` | `Budget: <turns> <Prompt>` | Sets a standing goal loop with an evaluation budget. Hermes self-inspects outputs, fixes errors, and continues across turns until the goal is achieved. <br>`/goal Budget: 20 Build an animated landing page.` |
| `/schedule` | `<Cron Expression / Duration> <Prompt>` | Schedules a background timer or recurring cron trigger without blocking turn execution. <br>`/schedule 0 8 * * * Generate Morning Briefing` |
| `/skill` | `install <URL/Name>` or `list` | Installs a new `.md` skill package or lists all active registered skills in the local registry. |
| `/profile` | `switch <profile_name>` or `create` | Dynamically switches or creates isolated agent profiles (e.g., `/profile switch personal`). |
| `/mode` | `fast` \| `high` \| `reasoning` | Adjusts underlying LLM execution parameters (e.g., `/mode fast high`). |
| `/reset` | None | Clears transient session context while keeping persistent `soul.md` and Honcho memory intact. |
| `/clear` | None | Wipes the current chat screen buffer. |

---

## 🧠 Comprehensive Hermes Capabilities Guide

```
+-----------------------------------------------------------------------------------+
|                            HERMES AGENT CAPABILITIES                              |
+-----------------------------------------------------------------------------------+
|                                                                                   |
|  [ 📁 Local OS File System ]   --> Read/Write workspace files, code, & Markdown   |
|  [ 🖥️ Computer Use (KUA) ]    --> Screen recording, mouse clicks, GUI automation  |
|  [ 🔌 MCP & CLI Tools ]       --> Google Workspace, Composio, Firecrawl, GitHub   |
|  [ ⏰ Autonomous Cron ]       --> Background watchdog timers & recurring tasks    |
|  [ 🧠 Honcho Shared Brain ]   --> Cross-platform diachronic memory graph          |
|  [ 📊 Multica PM Hooks ]       --> Automatic Kanban project board updates         |
|  [ 🌐 Multi-Channel Gateways] --> Telegram Topics, Slack App, iMessage Photon     |
|  [ 🎨 Higgsfield Media ]      --> Image generation, 3D staging, video rendering   |
|  [ 🌐 Instant Deployment ]    --> Zero-friction web hosting on here.now           |
|                                                                                   |
+-----------------------------------------------------------------------------------+
```

---

## 📂 Vault & System Directory Map

```text
Hermes Agent Root / Workspace Directory
├── .obsidian/                       # Obsidian configuration & plugin settings
├── 00 - Hermes Agent Course Hub.md  # Master Index & Course Map of Content
├── 01 - Foundations & Architecture.md
├── 02 - Setup & Infrastructure.md
├── 03 - Channels & Messaging Integrations.md
├── 04 - Identity, Memory & Multi-Agent Teams.md
├── 05 - Connectors, Tools & Autopilot Skills.md
├── 06 - Practical Agent Builds.md
├── 07 - Jarvis Command Center & Business Model.md
├── 08 - Master Prompt & Workflow Cheat Sheet.md
└── 09 - Hermes Capabilities & Slash Command Reference.md
```

### Hermes Internal Config Locations:
- `~/.hermes/profiles/default/soul.md` — Active personality and formatting instructions.
- `~/.hermes/profiles/default/user.md` — Persistent user preferences and life context.
- `~/.hermes/skills/` — Local directory containing installed reusable `.md` skill packages.
- `~/.hermes/cron.json` — Cron job schedule registry.

---

## 🛠️ System Troubleshooting & Diagnostic Matrix

| Error / Symptom | Root Cause | Diagnostic & Resolution Steps |
| :--- | :--- | :--- |
| **Telegram Bot Stuck Restarting** | Port lock or stale gateway process. | Open **Codex Repair Doctor** app and prompt: *"Kill stuck Hermes gateway process on port lock, clean credentials buffer, and restart Telegram gateway."* |
| **KUA Driver Permission Failed** | macOS Accessibility / Screen Recording missing. | Take a screenshot of `System Settings -> Privacy & Security -> Accessibility`. Paste image directly into Hermes turn for self-diagnosis. |
| **Composio Tool Not Responding** | Expired OAuth token. | Re-run authorization link prompt: *"Refresh Composio MCP OAuth token."* |
| **Honcho Context Out of Sync** | Background Neuromancer dream loop pending. | Run force sync in settings or prompt: *"Force sync Honcho memory graph for active session."* |
| **Multica Hook Missing Issues** | Invalid API Token or project workspace ID mismatch. | Re-generate API token in Multica -> Settings -> API Tokens, and re-paste into Hermes. |
