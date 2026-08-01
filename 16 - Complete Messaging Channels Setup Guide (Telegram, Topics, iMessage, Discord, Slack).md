# 16 - Complete Messaging Channels Setup Guide (Telegram, Topics, iMessage, Discord, Slack)

[[00 - Hermes Agent Course Hub|← Back to Master Hub]]

---

## 📌 Master Messaging Gateway Architecture

This guide provides the complete click-by-click manual setup path and the automated Computer Use prompts for deploying Hermes Agent across **Telegram**, **Telegram Topics**, **iMessage (Photon & BlueBubbles)**, **Discord**, and **Slack**.

---

## ⚡ Core Rules & Gateway CLI Commands

### 3 Core Rules:
1. **Preferred Setup Path**: Use `hermes gateway setup` whenever possible—it handles config file generation automatically.
2. **Environment Security**: Keep all API tokens and secrets in `~/.hermes/.env`. Never paste secret tokens in public chats.
3. **Gateway Restart**: After modifying config files, restart the gateway service and verify from the real app.

### Master Gateway CLI Commands:
```bash
hermes gateway setup      # Guided interactive CLI setup for platforms
hermes gateway install    # Install Hermes gateway background system service
hermes gateway start      # Start gateway background service
hermes gateway status     # Check active gateway platform connections
hermes gateway restart    # Reload config files after edits
```

### Config File Locations:
- **Secrets & API Keys**: `~/.hermes/.env`
- **Behavior & Routing**: `~/.hermes/config.yaml`
- **Gateway Service Logs**: `~/.hermes/logs/gateway.log`

---

## 🤖 Universal "Ask Hermes to Drive It" Prompt

If Computer Use (KUA driver) is enabled, paste this prompt directly into your Hermes session:

```text
"Use computer_use to help me set up the Hermes messaging channel I name next. Open the official setup pages, click through the UI, and narrate exactly what I need to copy. Do not type passwords, API keys, 2FA codes, or payment details. Stop at token screens and tell me what value belongs in which Hermes setup prompt or ~/.hermes/.env variable. After I paste the values, run hermes gateway setup/status/restart and verify the channel works."
```

---

## 💬 Channel 1: Telegram & Group Chats

### Easiest Setup Path:
1. Open [@BotFather](https://t.me/BotFather) in Telegram -> Send `/newbot`.
2. Pick display name (e.g., `Hermes Agent`) and unique username ending in `bot` (e.g., `my_hermes_bot`).
3. Copy the HTTP API token (`123456789:ABC...`).
4. Message [@userinfobot](https://t.me/userinfobot) or [@get_id_bot](https://t.me/get_id_bot) to get your numeric **Telegram User ID** (e.g., `123456789`).
5. Run terminal setup: `hermes gateway setup` -> Select **Telegram** -> Paste bot token and allowed User ID.

### Manual `~/.hermes/.env` Fallback:
```env
TELEGRAM_BOT_TOKEN=123456789:YOUR_BOT_TOKEN_HERE
TELEGRAM_ALLOWED_USERS=123456789
```

### Telegram Group Chat & Privacy Mode Settings:
- **Group Privacy Off (Required for Groups)**:
  1. Open `@BotFather` -> `/mybots` -> Select your bot.
  2. `Bot Settings` -> `Group Privacy` -> Turn **OFF** (or make bot a Group Admin).
- **Allowlisting Group IDs**: Group IDs are negative numbers starting with `-100`:
```env
TELEGRAM_ALLOWED_USERS=123456789
TELEGRAM_GROUP_ALLOWED_CHATS=-1001234567890
```

---

## 🧵 Channel 2: Telegram Topics (Multi-Thread Workflows)

Telegram Topics allow you to isolate conversations into dedicated focus tabs (`#general`, `#research`, `#trading`, `#capture`) with independent session context and skill bindings.

### Path A: User-Driven DM Topics (`/topic`)
1. Open `@BotFather` -> `/mybots` -> Select bot.
2. `Bot Settings` -> `Threads Settings` -> Turn ON **Threaded Mode**.
3. Open your DM thread with Hermes -> Send `/topic`.
4. Tap **All Messages** at the top of the bot chat -> Send any message to create a new topic tab.

### Path B: Pre-Configured DM Topics (`~/.hermes/config.yaml`)
```yaml
platforms:
  telegram:
    extra:
      ignore_root_dm: true
      dm_topics:
        - chat_id: 123456789   # Your numeric User ID
          topics:
            - name: General
              icon_color: 7322096
            - name: Research
              icon_color: 16766590
              skill: arxiv
            - name: Socials
              icon_color: 9367192
```

### Path C: Forum Supergroup Topics
```yaml
platforms:
  telegram:
    extra:
      group_topics:
        - chat_id: -1001234567890
          topics:
            - name: Engineering
              thread_id: 5
              skill: software-development
            - name: Research
              thread_id: 12
              skill: arxiv
```

### Silent Capture Channel Pattern:
To log links, facts, and notes into memory without Hermes replying:
```bash
hermes config set telegram.capture_channels "18"
hermes config set telegram.channel_prompts.18 "Never reply in Telegram. Index/summarize links, facts, titles, creators, todos, and useful context for later retrieval. If no action is required, final response must be [SILENT]."
```

---

## 📱 Channel 3: iMessage (Photon Bridge & BlueBubbles)

### Path A: Native Photon Bridge (Easiest Route)
```bash
hermes photon setup --phone +15551234567
hermes photon status
hermes config set gateway.platforms.photon.enabled true
hermes config set platforms.photon.enabled true
launchctl kickstart -k gui/$(id -u)/ai.hermes.gateway

# Verify logs:
grep -E 'photon connected|photon-sidecar: listening|Gateway running' ~/.hermes/logs/gateway.log | tail
```

### Path B: BlueBubbles Server (Open-Source Path)
1. Install **BlueBubbles Server** on your Mac from [bluebubbles.app](https://bluebubbles.app/).
2. Settings -> API -> Copy **Server URL** and **Server Password**.
3. Run `hermes gateway setup` -> Select **BlueBubbles** -> Paste URL and password.
4. **Manual `~/.hermes/.env` Fallback**:
```env
BLUEBUBBLES_SERVER_URL=http://192.168.1.10:1234
BLUEBUBBLES_PASSWORD=your-server-password
BLUEBUBBLES_ALLOWED_USERS=user@icloud.com,+15551234567
```

---

## 🎮 Channel 4: Discord Bot Setup

### Step-by-Step Setup:
1. Go to [Discord Developer Portal](https://discord.com/developers/applications) -> **New Application** -> Name `Hermes Agent`.
2. Left Sidebar -> **Bot** -> Reset Token -> Copy Bot Token immediately.
3. **Privileged Gateway Intents (CRITICAL)**:
   - Scroll down to **Privileged Gateway Intents** -> Turn ON **Server Members Intent** and **Message Content Intent**.  
   *(If Discord bot is online but silent, missing Message Content Intent is the #1 cause!)*
4. **Build OAuth2 Invite Link**:
```text
https://discord.com/oauth2/authorize?client_id=YOUR_APP_ID&scope=bot+applications.commands&permissions=274878286912
```
5. Get your **Discord User ID**: Discord -> Settings -> Advanced -> Developer Mode ON -> Right-click profile -> Copy User ID.
6. Terminal: `hermes gateway setup` -> Select **Discord** -> Paste token and User ID.

---

## 💬 Channel 5: Slack App & Socket Mode

### Automatic Manifest Setup (Fastest Route):
1. Run terminal command:
   ```bash
   hermes slack manifest --write
   ```
   *(Generates `~/.hermes/slack-manifest.json` with all required scopes and event triggers)*.
2. Go to [api.slack.com/apps](https://api.slack.com/apps) -> **Create New App** -> **From an app manifest**.
3. Select workspace -> Paste JSON -> Create.
4. **Install App to Workspace** -> Copy **Bot User OAuth Token** (`xoxb-...`).
5. **App-Level Token**: Basic Information -> App-Level Tokens -> Create token `hermes-socket` with scope `connections:write` -> Copy token (`xapp-...`).
6. Get Slack Member ID: Profile -> ⋮ -> Copy member ID (`U01...`).
7. Run `hermes gateway setup` -> Select **Slack** -> Paste `xoxb-`, `xapp-`, and Member ID.
8. In Slack channels, type `/invite @Hermes Agent`.

---

## 🛠️ Verification & Troubleshooting Matrix

### Diagnostic Log Command:
```bash
grep -iE 'telegram|discord|slack|bluebubbles|photon|error' ~/.hermes/logs/gateway.log | tail -80
```

### Quick Failure Recovery Map:

| Symptom | Primary Cause | Exact Fix |
| :--- | :--- | :--- |
| **Telegram DM works, group silent** | BotFather privacy mode ON or group ID unallowed | Open BotFather -> `/mybots` -> Group Privacy OFF. Add negative group ID to `TELEGRAM_GROUP_ALLOWED_CHATS`. |
| **Telegram topics do not activate** | Threaded Mode OFF in BotFather | Open BotFather -> Bot Settings -> Threads Settings -> Enable. Send `/topic` in bot DM. |
| **Discord bot online but silent** | Missing `Message Content Intent` | Discord Developer Portal -> Bot -> Turn ON `Message Content Intent` & `Server Members Intent`. |
| **Slack DM works, channel silent** | Missing `message.channels` or bot not invited | In Slack channel, run `/invite @Hermes Agent`. Verify app manifest includes `message.channels` scope. |
| **Gateway offline after restart** | Stale background process or port lock | Run `hermes gateway status` -> `hermes gateway restart` or restart service via `launchctl`. |
