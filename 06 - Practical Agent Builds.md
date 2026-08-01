# 06 - Practical Agent Builds

[[00 - Hermes Agent Course Hub|← Back to Master Hub]]

---

## 🚀 BUILD #2: Animated Website with `/goal` (1:32:37)

![How We Build the Website With /goal](assets/build2_how_we_build_website_with_goal_loop.png)

![Real Telegram /goal Animated Website Prompt](assets/real_telegram_goal_animated_website_prompt.png)

---

## 🏢 BUILD #3: Property Marketing Kit (1:43:31)

![Sleeper Offer: Turn Photos into a Real Estate Marketing Agency](assets/build3_sleeper_offer_property_marketing_agency.png)

---

## 🎯 How to Get Clients: The 3 Core Channels (1:52:33)

![3 Ways to Get Clients](assets/3_ways_to_get_clients.png)

---

## 📸 BUILD #4: Instagram Thread Carousels & Social Content System (1:55:50)

![Social Content System Overview](assets/social_content_system_overview.png)

---

### 🎥 Two-Pass AI Video Editing Architecture (2:10:53)

![Video Editing Equals 2 Skills](assets/video_editing_equals_2_skills.png)

---

## 🛒 BUILD #5: E-Com Ad Factory & Skool Community Manager (2:16:16)

### 🐱 Skool Community Manager Bot (2:19:59)

![Skool Community Manager Architecture](assets/skool_community_manager_architecture.png)

> *"Answers questions. Manages people. 24/7."*

#### 4-Step User & Value Flow:
1. **People Ask in Skool**: Members post questions (e.g., trade alert definitions, option strategy explanations, risk rules).
2. **Cat Assistant AI Answers & Helps**: Hermes acts as `Cat Assistant AI`, fetching facts from Honcho & replying directly.
3. **Community Gets Help Fast & Consistent**: Questions answered instantly, everyone gets a response, accurate & on-brand answers.
4. **Community Grows Stronger**: Higher retention, more active discussions, and stronger member engagement.

#### ⚙️ How It Runs (Hermes + Cron Schedules):
- **Step 1**: Create a dedicated Skool account (`cat_assistant_ai`).
- **Step 2**: Securely connect Skool API credentials to Hermes.
- **Step 3**: Define rules (Check daily, learn from conversations, answer everyone, remain helpful & on-brand).
- **Step 4**: Set Crontab schedules:
  ```bash
  0 9 * * * /tmp/skool-bot-morning.sh   # 9:00 AM Morning check
  0 13 * * * /tmp/skool-bot-midday.sh   # 1:00 PM Midday reply sweep
  0 18 * * * /tmp/skool-bot-evening.sh  # 6:00 PM Evening summary
  30 9 * * 1 /tmp/skool-bot-weekly.sh   # Mon 9:30 AM Weekly learning report
  ```

---

![Skool Bot Multica & Cron Verification Logs](assets/skool_bot_multica_and_cron_verification_logs.png)

#### 📋 Multica Autopilot Integration (`Cat Assistant Skool Community Manager`):
- **Project ID**: `5177e0de-9178-4bd8-a4d4-d0c9c87c488d`
- **Issue Tracking**:
  - `HER-57`: Morning Community Check (Checked 7 posts, 5 replied, 1 escalated -> status `done`).
  - `HER-58`: Midday Reply Sweep (Prioritized new members -> status `todo`).
  - `HER-59`: Evening Community Summary (Top questions & escalations report -> status `todo`).
  - `HER-60`: Weekly Learning Report (Blockers & FAQ suggestions -> status `todo`).

---

### ✉️ Giving Your Agent Its Own Email: AgentMail Setup (2:24:17)

![AgentMail Portal (Y Combinator Backed)](assets/agentmail_portal_y_combinator.png)

> *"AgentMail is the email inbox API for AI agents. It gives agents their own email inboxes, just like Gmail does for humans."*

---

![AgentMail API Key & Prompt for Coding Agents](assets/agentmail_api_key_and_coding_agent_prompt.png)

#### Python SDK Setup:
```python
from agentmail import AgentMail

client = AgentMail()
inbox = client.inboxes.create(username="testhermes123", domain="agentmail.to")
```

#### Production Coding Agent Prompt:
```text
You have access to AgentMail - an Email API for Agents. The llms.txt file is a very good starting point. Read it first, then go from there based on what the user needs.

llms.txt (overview + all doc links):
https://docs.agentmail.to/llms.txt
llms-full.txt (complete reference with inline code examples):
https://docs.agentmail.to/llms-full.txt
```

---

![AgentMail First Email Received Verification](assets/agentmail_first_email_received_verification.png)

#### 📩 Verification Email Output:
- **Sender**: `zach <testhermes123@agentmail.to>`
- **Subject**: `First Email I'm awake`
- **Message**:
  > *"Hey Samin, Good news — I have my own email address now. If you ever need anything done, you can email me here or forward me something you want me to take care of. I can help review, summarize, draft, organize, follow up, or turn things into tasks. Very excited to finally have an inbox. — Hermes"*

---

## 📈 BUILD #6: Self-Improving Congress Trading Bot (2:26:20)

### Strategy & Data Flow:
```
+-----------------------------------------------------------------------------------+
|                     CONGRESSIONAL COPY-TRADING BOT FLOW                           |
+-----------------------------------------------------------------------------------+
|                                                                                   |
|  1. 📊 QUIVERQUANT  --> Scrapes stock purchases disclosed by US Congress members  |
|  2. 🧠 HERMES EVAL   --> Analyzes sentiment, portfolio weight, & historical ROI  |
|  3. 📈 COINVEST      --> Executes paper/live trades automatically via API         |
|  4. 🔄 SELF-IMPROVE  --> Reviews trade performance weekly; refines buying rules    |
|                                                                                   |
+-----------------------------------------------------------------------------------+
```

- **QuiverQuant Integration (2:30:07)**: Tracks congressional stock disclosures (e.g. Tim Moore, Nancy Pelosi).
- **Coinvest Execution (2:34:02)**: Executes buy/sell signals on Coinvest trading platform.

---

## 🧘 Health & Longevity Coach (2:36:40)

- Monitors daily Whoop/Oura ring health metrics, analyzes sleep & HRV data, and pushes custom meal/workout recommendations to Telegram every morning.
