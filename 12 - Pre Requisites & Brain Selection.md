# 12 - Pre Requisites & Brain Selection

[[00 - Hermes Agent Course Hub|← Back to Master Hub]]

---

![Pre Requisites: Machine & Brain Selection](assets/prerequisites_machine_and_brain.png)

---

## 🛠️ System Prerequisites Breakdown

### 1. Machine Selection
- **Path Options**: Cloud VPS vs. Personal Computer.
- **Samin's Recommendation**: Use an **old computer or spare Mac Mini**.
  - Provides a visual desktop GUI interface.
  - Easier to monitor and control local executions.
  - Eliminates recurring cloud server costs.

---

### 2. Brain (Model) Selection Strategy
- **Core Principle**: *"Hermes can use any brain. You choose. Swap brains depending on the task."*
- **Primary Brain Recommendation**:
  - **ChatGPT Subscription**: Best bang for buck, flat monthly billing (~$20/mo), unlimited baseline usage window.
- **Backup Brain Recommendation**:
  - **Nous Portal (News Portal) Subscription / Pay-per-token**: Serves as a zero-downtime secondary backup brain. Grants instant access to Claude, Grok, GLM, image, and audio models.

---

## 🧠 Brain Swapping Matrix

```
                      +-----------------------------+
                      |     HERMES AGENT HARNESS    |
                      +-----------------------------+
                                     |
         +---------------------------+---------------------------+
         |                           |                           |
         v                           v                           v
+------------------+        +------------------+        +------------------+
|   GPT (OpenAI)   |        | CLAUDE (Anthropic|        |    GROK (xAI)    |
| • Primary Model  |        | • UI/UX Design   |        | • Real-time Web  |
| • General Logic  |        | • Coding & Spec  |        | • Uncensored Tech|
+------------------+        +------------------+        +------------------+
```

| Model / Brain | Optimal Task Domain | Provider Configuration |
| :--- | :--- | :--- |
| **GPT-5.5 (OpenAI)** | Primary daily Chief of Staff, routine tasks | ChatGPT Subscription (OAuth) |
| **Claude 3.5 / Opus (Anthropic)** | Complex UI/UX design, visual planning, deep reasoning | Nous Portal / Anthropic API |
| **Grok (xAI)** | Uncensored technical research, real-time social context | xAI API / Nous Portal |
| **GLM 5.2 / Local Models** | Zero-cost offline tasks, confidential local data | News Portal / Local Ollama |
