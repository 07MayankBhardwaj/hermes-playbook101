# 05 - Connectors, Tools & Autopilot Skills

[[00 - Hermes Agent Course Hub|← Back to Master Hub]]

---

![MCP, CLI, and API are ways into apps](assets/mcp_cli_api_ways_into_apps.png)

---

## 🛠️ Connectors: MCPs vs. CLIs vs. APIs (1:14:52)

> *"Some apps expose one integration method, some expose two, and some expose all three. Use what the target app supports best."*

```
+-----------------------------------------------------------------------------------+
|                        THE 3 CONNECTOR PATHS INTO APPS                            |
+-----------------------------------------------------------------------------------+
|                                                                                   |
|  1. 🟩 MCP (Model Context Protocol) --> Structured tools & clean reusable schema |
|  2. 🟦 CLI (Command Line Interface) --> Fast, scriptable local terminal control   |
|  3. 🟧 API (Application Prog. Interface) -> Direct REST/GraphQL endpoint calls   |
|                                                                                   |
+-----------------------------------------------------------------------------------+
```

### Side-by-Side Comparison Matrix:

| Integration Path | Best Used For | Primary Advantage | Real-World Example |
| :--- | :--- | :--- | :--- |
| **MCP (Model Context Protocol)** | Managed 3rd-party SaaS integrations | Standardized schema; zero manual API wrapper code | Composio gateway (Gmail, Notion, Salesforce, GitHub) |
| **CLI (Command Line Interface)** | High-speed local system tasks | Scriptable, zero overhead; runs in bash/zsh sandbox | Google Workspace CLI (`gws`), `gh` GitHub CLI, `ffmpeg` |
| **Direct API** | Custom proprietary backend services | Full granular control over headers, payloads, & webhooks | Direct REST requests to internal business DBs |

---

## 🌐 Composio: The MCP Gateway to 250+ Apps (1:15:58)

Composio acts as the universal OAuth & MCP gateway, allowing Hermes to connect to hundreds of 3rd party applications without handling separate API authentication flows manually.

### Why Composio?
- **Unified OAuth Management**: Connect your accounts once via Composio dashboard; Composio securely injects refresh tokens for Hermes.
- **Action Library**: Exposes 250+ app actions (Send Gmail, Search Notion, Move GitHub Issues, Tweet on X) as standard MCP tools.

### 🚀 Step-by-Step Composio Setup Guide:

1. **Sign Up**: Create an account at [Composio.dev](https://composio.dev).
2. **Get API Key**: Navigate to Dashboard -> **API Keys** -> Copy your key (`comp_...`).
3. **Connect Apps in Composio**:
   - In Composio dashboard, search for target app (e.g. `Gmail`, `GitHub`, `Notion`, `Slack`).
   - Click **Connect** and complete the OAuth authorization flow.
4. **Connect Composio to Hermes**:
   ```bash
   # Add Composio MCP server to Hermes configuration
   hermes config set mcp.composio.api_key "comp_YOUR_API_KEY_HERE"
   hermes mcp add composio
   ```
5. **Verify Connected Tools in Hermes**:
   ```bash
   hermes mcp status
   ```

---

## 💻 Installing the Google Workspace CLI (`gws`) (1:18:11)

For users who prefer CLI efficiency over MCP overhead for Google Workspace (Gmail, Calendar, Drive, Docs):

```bash
# Install Google Workspace CLI tool
npm install -g @google/gws-cli

# Authenticate with Google account
gws auth login

# Allow Hermes to use gws commands
hermes tool enable gws
```

---

## ⏰ Cron Jobs: Autonomous Autopilot Use Cases (1:19:01)

![Cron is Autopilot Over Time](assets/cron_autopilot_over_time_examples.png)

> *"Use Cron when work should happen later or repeatedly without human initiation."*

---

## 📊 BUILD #1: Morning-Briefing Autopilot (1:20:26)

![Real Telegram Morning Briefing Delivery](assets/real_telegram_morning_briefing_delivery.png)

### Objective & Real Telegram Output Structure:
An automated briefing bot that executes every morning at 8:00 AM, outputting a clean digest directly into Telegram:
- **Urgent Emails (last 24h)**: Summarizes emails from key contacts (e.g. Dani, Bill Gates, Sam Altman).
- **Slack Overview**: Flags important channel topics without noise.
- **AI Trending Topics**: High-priority news items matching your business focus.
- **Prep / Follow-up Tasks**: Converts action items into a task checklist.
- **Multica + Hermes Integration**: Automatically registers task `HER-16` under the dedicated `Daily Briefing Autopilot` project board.

---

## 📦 Packaging Into a Reusable Skill (1:26:36)

![Skills are Reusable Playbooks](assets/skills_are_reusable_playbooks.png)

> *"Skills are reusable playbooks. They teach Hermes when and how to run a workflow (Do steps, Avoid mistakes, Verify output)."*

Once you test a multi-tool prompt sequence, save it into a reusable **Skill** so Hermes can re-run it with a single command or cron schedule:

```bash
# Create reusable skill package
hermes skill create morning-briefing

# Execute skill on demand
hermes /skill morning-briefing
```

---

## 🔄 Agentic Workflows & the 5-Step Recipe (1:28:21)

![Agentic Workflows are Loops](assets/agentic_workflows_are_loops_5_steps.png)

> *"A build is not one prompt. It is a repeatable cycle."*

### The 5-Step Agentic Loop Architecture:
```
+-----------------------------------------------------------------------------------+
|                           THE 5-STEP REPEATABLE AGENTIC LOOP                      |
+-----------------------------------------------------------------------------------+
|                                                                                   |
|  1. 🔍 RESEARCH --> Scrape web, query APIs, search databases & inspect context    |
|  2. 📝 PLAN     --> Formulate explicit step-by-step strategy & file blueprints    |
|  3. ⚙️ CREATE   --> Write code, generate graphics, compose draft emails/reports   |
|  4. ✅ REVIEW   --> Run automated tests, linting, syntax checks, & quality audit  |
|  5. 🚀 SHIP     --> Deploy build, send chat notification, or publish asset        |
|                                                                                   |
+-----------------------------------------------------------------------------------+
```

---

## 📋 Master List of 20 Agentic Autopilot Workflows

![Master List of 20 Agentic Autopilot Workflows](assets/master_list_20_agentic_autopilot_workflows.png)

| # | Autopilot Workflow | Execution Trigger & Description |
| :--- | :--- | :--- |
| **1** | **Morning Briefing** | Every morning at 8 AM, use Gmail, Calendar, Drive, Slack, and web research MCPs to summarize what matters today. |
| **2** | **Inbox Triage** | Every hour, check Gmail for urgent emails, label them, summarize them, and draft replies. |
| **3** | **Lead Follow-Up** | Every morning, check CRM or Google Sheets for new leads and draft personalized follow-up emails. |
| **4** | **Client Update Report** | Every Friday, pull updates from Slack, Drive, docs, and project boards, then generate a client-ready weekly report. |
| **5** | **Content Research** | Every morning, search X, YouTube, Reddit, Google, or news sources for trends in your niche and save content ideas. |
| **6** | **Social Posting Queue** | Every day, check approved posts in a Google Sheet or Notion database and schedule or post them. |
| **7** | **Meeting Prep** | One hour before every meeting, pull calendar details, past emails, notes, and docs, then create a prep brief. |
| **8** | **Drive Organizer** | Every night, scan new Google Drive files, rename them, organize them into folders, and flag anything missing context. |
| **9** | **Invoice / Payment Check** | Every morning, check Stripe, QuickBooks, or email for unpaid invoices and draft polite follow-ups. |
| **10** | **Competitor Monitor** | Every day, scrape competitor websites, pricing pages, newsletters, or socials and summarize changes. |
| **11** | **Job / Application Tracker** | Every morning, check new job postings or applicant updates, summarize matches, and update a Sheet. |
| **12** | **Community Manager** | Every hour, check Slack, Discord, Skool, or Circle for unanswered questions and draft replies. |
| **13** | **Customer Support Digest** | Every few hours, pull new support tickets, group them by issue, and flag urgent ones. |
| **14** | **Personal Finance Check** | Every morning, pull bank/expense data if connected, categorize transactions, and summarize unusual spending. |
| **15** | **Research Database Updater** | Every week, search for new papers, articles, or market reports and add summaries to a knowledge base. |
| **16** | **Price Drop Monitor** | Every few hours, check product pages or supplier prices and alert when something drops below a threshold. |
| **17** | **Hiring Assistant** | Every day, check inbound resumes, summarize candidates, and rank them against role criteria. |
| **18** | **Sales Pipeline Cleanup** | Every Friday, check CRM stages, stale deals, missing next steps, and draft reminders. |
| **19** | **Newsletter Builder** | Every week, collect best links, notes, and social posts, then draft a newsletter. |
| **20** | **Executive Assistant Loop** | Every morning and evening, check calendar, inbox, tasks, and projects, then give a concise daily plan and end-of-day summary. |
