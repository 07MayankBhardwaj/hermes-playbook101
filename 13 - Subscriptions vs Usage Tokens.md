# 13 - Subscriptions vs. Usage (Tokens)

[[00 - Hermes Agent Course Hub|← Back to Master Hub]]

---

![Subscriptions vs. Usage (Tokens) - How OpenAI Pricing Works](assets/subscriptions_vs_usage_tokens.png)

---

## 💰 How OpenAI Pricing Works for AI Agents

Understanding model billing is crucial before running automated agents to avoid unexpected costs.

---

## 🔍 Side-by-Side Billing Comparison Matrix

| Feature | 1. Subscription (ChatGPT Plus) | 2. Usage (API + Tokens) |
| :--- | :--- | :--- |
| **Billing Model** | Flat monthly fee ($20/month) | Pay-as-you-go per token |
| **Usage Visibility** | Managed behind scenes (Unseen tokens) | Direct token counters (Input/Output) |
| **Access Inclusions** | GPT-4o, GPT-4o mini, DALL-E, File Uploads | Raw API endpoints for developers/agents |
| **Best For** | Human users in official web/mobile app | Developers & tools (Hermes, Claude Code) |
| **Cost Risk** | Zero (Fixed $20/mo cap) | Variable (Loops can accrue high bills) |

---

## 🧩 What Are Tokens?

Tokens are the fundamental atomic units of text that AI models read (Input) and write (Output).

- **Example**: `"Hello, how are you?"` = `["Hello", ",", " how", " are", " you", "?"]` = **6 Tokens**.
- **Input Tokens**: What you send to the model (Prompts, file context, system messages).
- **Output Tokens**: What the model returns (Replies, generated code, execution steps).

### Sample API Token Pricing (GPT-4o Baseline Reference):
- **Input Tokens**: ~$5.00 / 1 Million tokens
- **Output Tokens**: ~$15.00 / 1 Million tokens

---

## 💡 Key Architectural Difference for Hermes

- **Subscription Method**: Connects Hermes via ChatGPT OAuth using your $20/mo subscription. Keeps costs flat and predictable.
- **API Token Method**: Direct API keys (`sk-...`). Provides higher throughput and rate limits, but requires setting strict spending caps ($50/mo limit) to prevent runaway agent loops.
