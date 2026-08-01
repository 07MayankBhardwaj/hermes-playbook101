# 11 - Infrastructure & Deployment Paths

[[00 - Hermes Agent Course Hub|← Back to Master Hub]]

---

![2 Paths to Run Hermes Agent](assets/2_paths_deployment.png)

---

## 🗺️ 2 Paths to Run Hermes Agent

> *"Same system. Same features. Your choice. You can text your agent from your phone in both setups."*

```
                                  +-----------------------+
                                  |     HERMES AGENT      |
                                  | (Text from your Phone)|
                                  +-----------------------+
                                              |
               +------------------------------+------------------------------+
               |                                                             |
               v                                                             v
+-------------------------------+                             +-------------------------------+
|     PATH 1: VPS (CLOUD)       |                             |    PATH 2: MAC MINI / PC      |
|  • Hetzner / AWS / DigitalOc  |                             |  • Mac Mini / Spare PC / Mac  |
+-------------------------------+                             +-------------------------------+
| PROS:                         |                             | PROS:                         |
|  • 💲 Cheaper upfront         |                             |  • 🔒 Full control            |
|  • 🌐 Access anywhere         |                             |  • 🛡️ More privacy            |
|  • ⏱️ 24/7 Always on          |                             |  • 🔌 No monthly server cost  |
|                               |                             |                               |
| CONS:                         |                             | CONS:                         |
|  • ⚙️ Technical CLI setup     |                             |  • ⚡ Power must stay on      |
|  • 🌐 Depends on internet     |                             |  • 🏠 Access limited offline  |
+-------------------------------+                             +-------------------------------+
```

---

## 🔍 Detailed Path Comparison Matrix

| Criteria | Path 1: Cloud VPS | Path 2: Mac Mini / Personal PC | Samin's Recommendation |
| :--- | :--- | :--- | :--- |
| **Upfront Cost** | $0 (Monthly rental) | $500 - $800 (One-time hardware) | **Mac Mini** (One-time investment) |
| **Ongoing Monthly Bills** | $10 - $40/month | $0/month server fee | **Mac Mini** ($0 server fees) |
| **Ease of Setup** | Moderate (Terminal / SSH) | Extremely Easy (Desktop GUI `.dmg`) | **Mac Mini** (Visual Desktop GUI) |
| **GUI & Screen Inspection** | Headless / VNC required | Native macOS / Windows Desktop | **Mac Mini** (Supports Computer Use) |
| **Privacy & Security** | Data on cloud host | 100% Local data on your desk | **Mac Mini** (Maximum Privacy) |
| **Uptime Management** | Managed by cloud host | Power must remain ON | **Mac Mini + Codex Buddy System** |

---

## 🛠️ Mitigating Mac Mini Cons via the "Codex Buddy System"

### Problem 1: Power must stay on
- **Solution**: Set macOS settings to `Energy Saver -> Prevent Mac from sleeping automatically when the display is off` and `Restart automatically after a power failure`.

### Problem 2: Access limited if offline / crashed
- **Solution**: The **Codex Repair Doctor Buddy System**.
  - Install OpenAI Codex on your Mac Mini.
  - Enable remote access in the mobile ChatGPT app.
  - If Hermes crashes or loses Telegram connectivity while your screen is locked, text Codex from your iPhone:  
    *"Fix my Hermes gateway process on my Mac Mini and restart Telegram service."*

---

## 📱 Universal Mobile Connectivity (Both Paths)

Regardless of whether you choose Path 1 or Path 2, Hermes connects seamlessly to your phone via:
- 💬 **Telegram BotFather** (Home Chat & Topics)
- 💬 **Slack Mobile App** (Socket Mode Bot)
- 📱 **iMessage via Photon Bridge**
- 🔊 **Voice Notes & Audio Transcripts**
