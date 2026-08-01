# 15 - Extra Topics & Specialized Reference

[[00 - Hermes Agent Course Hub|← Back to Master Hub]]

---

![OpenAI Codex Locked Screen Remote Control Update](assets/codex_locked_screen_remote_access.png)

---

## 🌟 Extra Topic 1: Codex Remote Locked-Screen Mac Control

### Overview & Technical Breakthrough
- **Official Announcement**: *"Codex can now securely use apps on your Mac from your phone, even when your Mac is locked and the screen is off."*
- **Why This Changes Everything**:
  - Previously, local Mac Mini / PC deployments faced a major limitation: locking the screen or letting the display sleep would block background computer-use automation and remote repair scripts.
  - With this update, OpenAI Codex can securely execute app control, terminal fixes, and process restarts directly from your mobile ChatGPT app **while your Mac Mini display remains locked and dark**.

---

### 🛡️ How it Works with Hermes & The Buddy System

```
[Phone / Mobile App] ---> [Codex Remote Daemon] ---> [Accesses Locked Mac Applications] ---> [Restarts Hermes / Fixes Crash]
```

1. **Mac Status**: Locked screen, dark display, zero active local users sitting at the desk.
2. **Hermes Gateway Issue**: Hermes crashes or encounters a port collision while executing a background cron job.
3. **Mobile Trigger**: You send a message to Codex from your phone's ChatGPT app:  
   *"Codex, my Hermes agent gateway crashed on port 8080. Please access terminal on my locked Mac, kill the stale process, and restart Hermes."*
4. **Execution**: Codex securely connects to the macOS daemon, unlocks system process execution in the background, fixes the crash, and sends a confirmation back to your phone.

---

### 🔑 Security & Configuration Safeguards
- **Authentication**: Requires initial local device pair & secure token handshake between the macOS Codex app and your mobile ChatGPT account.
- **Sandboxed Privileges**: Restrict Codex app execution permissions in macOS System Preferences to prevent unauthorized file system wipes.
