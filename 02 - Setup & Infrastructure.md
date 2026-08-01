# 02 - Setup & Infrastructure

[[00 - Hermes Agent Course Hub|← Back to Master Hub]]

---

![Pre Requisites: Machine & Brain Selection](assets/prerequisites_machine_and_brain.png)

---

## 🏗️ Hosting & Cost Decisions (8:36)

When deploying Hermes Agent, you have two primary infrastructure options:

```mermaid
graph TD
    A["Deployment Choice"] --> B["Cloud VPS (Hetzner / DigitalOcean)"]
    A --> C["Local Dedicated Mac Mini / PC"]
    B --> B1["24/7 Always-On, High Uptime"]
    B --> B2["Requires SSH & Terminal Management"]
    C --> C1["Zero Monthly Server Bills"]
    C --> C2["Visual Desktop GUI & Easy Screen Control"]
```

### Cost Management: Subscription vs. API Token Billing

1. **ChatGPT Subscription Method (Recommended for Beginners)**:
   - **Cost**: Flat ~$20/month subscription.
   - **Advantage**: Flat, predictable costs with unlimited standard usage windows. Eliminates fear of accidental recursive loops generating $1,000+ API credit bills.
2. **API Token Billing (Pay-Per-Usage)**:
   - Direct API keys (`openAI`, `anthropic`).
   - Requires setting strict spending caps ($50/month hard limit) in provider dashboards.

---

## 🩺 The Buddy System: Codex as Your Repair Doctor (10:51)

To prevent getting stuck when terminal setups fail, configure **Codex** alongside Hermes using your ChatGPT brain subscription:

```
[User Phone / App] ---> [Codex Doctor] ---> [Executes Repairs / Fixes Configs] ---> [Hermes Agent Recovered]
```

### How the Buddy System Works:
- **One Brain, Two Roles**: ChatGPT subscription feeds both Hermes (execution agent) and Codex (system repair agent).
- **Remote Repair**: Enable Codex remote desktop access via the ChatGPT mobile app. Even if your Mac screen is locked or asleep, you can text Codex from your phone: *"My Hermes gateway crashed on Telegram restart, please debug and fix it."* Codex will inspect the background processes, fix port locks, and restart Hermes seamlessly.

---

## 💻 Installing Hermes Agent Desktop App (12:43 - 14:02)

1. **Download**: Obtain the latest Hermes Desktop release build from Nous Research.
2. **Installation**: Launch the installer package on your Mac/PC.
3. **Launch Terminal**:
   ```bash
   launch Hermes
   ```
4. **Primary Model Setup (OpenAI Codex / GPT-5.5)**:
   - Open **Settings** -> **Providers**.
   - Select `OpenAI Codex / GPT 5.5`.
   - Authenticate directly via standard web browser OAuth.
   - Set execution mode: `Fast Mode: High`.

---

## 📰 News Portal: Backup Brain & Redundancy (15:01)

**News Portal** serves as an essential secondary fallback provider for Hermes:

- **Multi-Modal Redundancy**: Gives Hermes instant fallback access to Claude Opus, GLM 5.2, image generation engines, and audio speech models without managing 20 separate API subscriptions.
- **Failover Setup**:
  - Primary Model: `GPT 5.5 (OpenAI Codex)`
  - Secondary Fallback: `Claude Opus / GLM 5.2 (via News Portal)`

---

## 🖥️ Enabling Computer Use (17:18)

Computer Use grants Hermes screen inspection, cursor control, and keyboard automation capabilities:

1. Open **Settings** -> **Computer Use**.
2. Click **Install KUA Driver**.
3. Grant macOS Accessibility & Screen Recording Permissions:
   - Go to `System Settings` -> `Privacy & Security` -> `Accessibility` -> Toggle `KUA Driver` ON.
   - Go to `System Settings` -> `Privacy & Security` -> `Screen Recording` -> Toggle `KUA Driver` ON.
4. If permission checks display a failure warning, take a screenshot of the permission window and send it directly to Hermes; it will diagnose its own driver status.
