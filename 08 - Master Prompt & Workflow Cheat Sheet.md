# 08 - Master Prompt & Workflow Cheat Sheet

[[00 - Hermes Agent Course Hub|← Back to Master Hub]]

---

## ⚡ Master Prompt Registry

Ready-to-use copy-paste production prompts for every setup phase, channel, tool integration, and practical build in the Hermes Agent Course.

---

## 1. Identity & Memory Prompts

### Automated `user.md` Profile Interview:
```text
"Interview me to populate my user.md file. Ask me 10 questions one by one about my background, current projects, daily schedule, preferred communication style, and business targets. Save the results directly into user.md."
```

### `soul.md` Attitude Preset (Chief of Staff):
```markdown
# SOUL OF HERMES
- Direct, evidence-driven chief of staff.
- Lead with answers immediately. No conversational fluff or polite preamble.
- Have real opinions backed by data.
- Respond in lowercase for informal messaging; use concise bullet points.
```

---

## 2. Channel Pairing Prompts

### Telegram Home Chat Pairing:
```text
"I am trying to connect my Telegram bot. Here is my pairing code: [CODE]. Set this thread as my Home Chat and create 4 topic threads: #general, #trading, #capture, and #builds."
```

### Universal Computer Use Setup Prompt:
```text
"Use computer_use to help me set up the Hermes messaging channel I name next. Open the official setup pages, click through the UI, and narrate exactly what I need to copy. Do not type passwords, API keys, 2FA codes, or payment details. Stop at token screens and tell me what value belongs in which Hermes setup prompt or ~/.hermes/.env variable. After I paste the values, run hermes gateway setup/status/restart and verify the channel works."
```

---

## 3. Project Management & Hooks (Multica)

### Multica AI Project Manager Setup Prompt:
```text
mul_YOUR_API_KEY_HERE - multica api key

Hey, I want to set it up such that you are my AI project manager and my chief of staff. To do that, what I want you to do is set a hook such that every time I ask you to do something, you update our Multica project board and create an issue for what I'm trying to do. If it pertains to a new project, I want you to make that.

Essentially you are the project manager and everything I say to you should be tracked inside the Multica board. Use this API key to set all that stuff in motion such that we can see a test issue. I want you to create a test thing that you have created and I want to see it moved across the board to done.

I want to communicate with you through Multica as well so remember you are my AI project manager. Use this key to set up all the hooks required so that we can work together in a more organized way
```

---

## 4. Practical Agent Build Prompts

### Build 2: Animated Website (`/goal` Command):
![Real Telegram /goal Animated Website Prompt](assets/real_telegram_goal_animated_website_prompt.png)
```text
/goal So, I want you to build me a website. And to build this website, what I want you to do is make it an animated website, so it should have an animated background, maybe some really good motion in the front. And the offer for the website is simple. Basically, let's say we're going to be building Hermes agents as 24-7 AI employees for people, focused on building content and lead gen systems, right? So, let's say it can create stuff like Instagram carousels, Reels, YouTube videos, clips, ads, those kind of things, and even scrape what competitors are working for using Firecrawl. So, the site needs to feel premium, animated, maybe make it black and white like Notion, and how to find the Hermes logo and then use that and put that everywhere. And the call to action is just to book a call, right? So, build me that website, please. After you build that website, I want you to give me the link to the here now deployed link inside here so I can check.
```

### Build 3: Real Estate Lead Scraping & Marketing Kit:
```text
"Use Firecrawl to scrape realtor contact details from [Target Real Estate Directory]. Extract email addresses, phone numbers, and luxury active listings. Save leads into Google Sheets via Composio and draft custom property marketing kit pitch emails."
```

### Build 4: Two-Pass Video Editing (Cut + B-Roll):
```text
"Take raw video [input.mp4]. Pass 1: Run ffmpeg silence removal to trim dead space. Pass 2: Extract key concepts, generate 4-second visual B-roll prompts via Higgsfield, overlay subtitles, and output final short-form Reel."
```

### Build 6: Congressional Copy-Trading Strategy (QuiverQuant + Coinvest):
```text
"Scrape congressional stock disclosures from QuiverQuant for US politicians with >70% win rates. Analyze ticker sentiment, calculate 5% portfolio allocation, and execute paper trades on Coinvest. Log performance weekly."
```

---

## 5. Client Offer & Sales Prompts

### Client Onboarding Interview:
```text
"I am speaking with a potential client who wants an AI automation system. Interview me about their business model, current manual bottlenecks, and existing software stack. Generate an Offer Menu options proposal ranging from $1,000 one-off setup to $5,000/mo retainer."
```
