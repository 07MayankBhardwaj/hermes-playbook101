# 10 - Alignment Framework: The 5 Pillars of Hermes

[[00 - Hermes Agent Course Hub|← Back to Master Hub]]

---

![5 Pillars of Hermes Alignment](assets/alignment_5_pillars.png)

---

## 🎯 Core Framework Definition

Hermes is not designed as a generic one-size-fits-all chatbot; it is systematically aligned around **5 Core Organizational Pillars**:

```
+-----------------------------------------------------------------------------------+
|                        THE 5 PILLARS OF HERMES ALIGNMENT                          |
+-----------------------------------------------------------------------------------+
|                                                                                   |
|  1. 👤 KNOW YOU          --> Personal identity, communication style, tone         |
|  2. 💼 KNOW YOUR BUSINESS --> Offers, SOPs, products, tech stack, revenue goals   |
|  3. 👥 KNOW YOUR CUSTOMERS--> ICP, support history, CRM context, inquiries        |
|  4. ⚙️ KNOW YOUR PREFERENCES--> Format rules, approval thresholds, guardrails     |
|  5. 🔄 KNOW YOUR WORKFLOWS--> Agentic loops, skill files, cron watchdogs          |
|                                                                                   |
+-----------------------------------------------------------------------------------+
```

---

## 📌 Deep Dive into the 5 Pillars

### Pillar 1: Designed to Know YOU
- **Mechanism**: `user.md` + Honcho Memory Graph + Voice Memos.
- **What Hermes Learns**: Your personality, working hours, decision-making logic, strengths, weaknesses, health goals, and individual voice tone.
- **Key Files**: `user.md`, `soul.md`, Honcho Diachronic User Card.

---

### Pillar 2: Designed to Know YOUR BUSINESS
- **Mechanism**: Multica Workspace + Workspace CLI + Google Drive/Docs MCP.
- **What Hermes Learns**: Your company offer stack, pricing models, marketing channels, internal documentation, team roles, and revenue targets.
- **Key Files**: Multica workspace projects, `business_sop_skills/`, pricing menus.

---

### Pillar 3: Designed to Know YOUR CUSTOMERS
- **Mechanism**: Composio (Gmail/CRM) + Skool Bot + AgentMail.to + Social Scrapers.
- **What Hermes Learns**: Your ideal customer profile (ICP), common support questions, client communication preferences, lifetime value, and leads database.
- **Key Tools**: `agentmail.to` inbox, Skool Community manager cron, Firecrawl lead scrapers.

---

### Pillar 4: Designed to Know YOUR PREFERENCES
- **Mechanism**: `soul.md` Formatting Rules + Curator Memory Pruning.
- **What Hermes Learns**: How you prefer information delivered (e.g., concise bullet points vs. HTML dashboards), approval boundaries before sending emails, and visual design themes (e.g., dark mode, pixel art).
- **Key Files**: `soul.md`, profile mode rules, feedback loops.

---

### Pillar 5: Designed to Know YOUR WORKFLOWS
- **Mechanism**: Automatic Skill Generation + Cron Job Watchdogs + `/goal` Command Loops.
- **What Hermes Learns**: The multi-step processes you run repeatedly (e.g., morning briefings, 1-video-to-30-assets content repurposing, two-pass video editing, copy-trading).
- **Key Tools**: `.md` Skill files, `cron.json` schedules, standing `/goal` execution budgets.

---

## 🛠️ Operational Alignment Implementation Guide

### Automated 5-Pillar Alignment Prompt
Copy and paste this into Hermes Desktop to audit your alignment:

```text
"Run a 5-Pillar Alignment Audit on my workspace:
1. Review user.md to confirm you know ME (personality, schedule, voice).
2. Review Multica projects to confirm you know MY BUSINESS (offers, targets, team).
3. Review AgentMail & CRM context to confirm you know MY CUSTOMERS (ICP, tickets).
4. Review soul.md to confirm you know MY PREFERENCES (formatting, rules).
5. Review skills/ and cron.json to confirm you know MY WORKFLOWS (autopilots, routines).
Report any missing context or gaps in a consolidated report."
```
