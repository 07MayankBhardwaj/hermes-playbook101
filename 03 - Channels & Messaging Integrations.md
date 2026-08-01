# 03 - Channels & Messaging Integrations

[[00 - Hermes Agent Course Hub|← Back to Master Hub]]

---

![Measure Helpfulness of Hermes Agent](assets/measure_helpfulness_of_hermes_agent.png)

---

## 📊 Measuring Agent Effectiveness (19:07)

> *"How do we know if our AI agent is actually getting meaningful work done for us?"*

Samin outlines the **3 Core Metrics** to evaluate Hermes Agent helpfulness:

```
+-----------------------------------------------------------------------------------+
|                        MEASURE HELPFULNESS OF HERMES AGENT                        |
+-----------------------------------------------------------------------------------+
|                                                                                   |
|  1. 📱 AMOUNT OF WORK DONE AWAY FROM DESK  --> Total tasks executed while mobile |
|  2. 🔄 PERCENTAGE OF WORK AUTOMATED       --> Workflow fraction run hands-free  |
|  3. 📈 REVENUE PER EMPLOYEE               --> Direct ROI & cost savings per bot |
|                                                                                   |
+-----------------------------------------------------------------------------------+
```

### Why Channels are Mandatory:
Without setting up messaging channels (Telegram, Slack, iMessage), Hermes literally cannot perform work while you are away from your desk, nor can you monitor execution or review outputs on the go.

---

## 📱 Telegram Integration (21:22 - 28:14)

Telegram is the primary real-time control panel for Hermes.

### Step 1: Create Bot via BotFather
1. Open Telegram app -> Search for `@BotFather`.
2. Send command: `/newbot`.
3. Set Bot Name: `Hermes_Chief_Bot` and Username: `hermes_course_video_bot`.
4. Copy the HTTP API token string.
5. Open Hermes Desktop -> **Messaging** -> **Telegram**.
6. Paste the API Token and click **Save Changes & Restart Gateway**.
7. Start your bot in Telegram and copy the pairing code into Hermes Desktop:
   ```text
   Prompt to Hermes:
   "I am trying to connect my Telegram bot. Here is my pairing code: 123456. Set this thread as my Home Chat."
   ```

---

### Step 2: Telegram Topics (Multi-Thread Workflows)

```
[ Telegram Group: Hermes Mission Control ]
  ├── 💬 #general        (Home chat & system alerts)
  ├── 📊 #trading        (Stock/crypto updates & portfolio dashboards)
  ├── 📥 #capture        (Link dumps, video ideas & audio notes)
  └── 🚀 #builds         (Active project execution & goal loops)
```

1. In Telegram, create a new Group named `Hermes Mission Control`.
2. Add your `@Hermes_Bot` to the group and promote it to **Administrator** (grant all admin permissions).
3. Group Settings -> Edit -> Enable **Topics** (display as Tabs).
4. Prompt Hermes in the general topic:  
   *"Create 4 topic threads: #general, #trading, #capture, and #builds."*

---

## 💬 Slack as an AI Teammate (32:26)

Connecting Hermes to Slack turns it into an AI employee accessible by your entire organization.

### Setup Blueprint:
1. Go to [api.slack.com/apps](https://api.slack.com/apps) -> **Create New App** -> *From Scratch*.
2. App Name: `Hermes AI Teammate`.
3. **OAuth & Permissions**: Add Bot Token Scopes: `commands`, `im:write`, `im:read`, `channels:history`, `app_mentions:read`.
4. **Socket Mode**: Enable Socket Mode -> Generate App Token (`xapp-`) with `connections:write` scope.
5. **Install to Workspace**: Copy Bot User Token (`xoxb-`).
6. **Paste into Hermes**: Hermes Desktop -> Messaging -> Slack -> Enter `xoxb-` and `xapp-` tokens -> Save & Restart Gateway.
7. **Whitelisting Users**: Invite `@Hermes` to channel. Prompt: *"Whitelist all users in Slack workspace to interact with you (`allow_all_users: true`)."*

---

## 💬 iMessage via Photon Bridge (38:34)

Connect Hermes to Apple iMessage using **Photon.codes** without manual server configuration:

1. Sign up at [Photon.codes](https://photon.codes).
2. Create Project -> Select **iMessage Gateway**.
3. Copy API Key and Project Token.
4. Pass Photon Documentation directly to Hermes:
   ```text
   Prompt to Hermes:
   "Here are the Photon iMessage docs [link/API key]. Use your computer access to download Photon helper, set up the iMessage gateway, and notify me when my phone number is paired."
   ```
5. Scan QR code or text your Photon virtual number `Hi` to begin texting Hermes over native iMessage.
