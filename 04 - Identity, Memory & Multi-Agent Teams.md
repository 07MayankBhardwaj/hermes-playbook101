# 04 - Identity, Memory & Multi-Agent Teams

[[00 - Hermes Agent Course Hub|← Back to Master Hub]]

---

![Hermes: Soul + Identity Files](assets/hermes_soul_plus_identity_files.png)

![People Think Memory Is Simple](assets/people_think_memory_is_simple.png)

---

## 🕒 Timestamp Breakdown & Identity Engine

### 41:53 - Identity Files: `soul.md` Personality
- **What is `soul.md`?**: The system persona definition file loaded on every turn that controls Hermes' tone, response style, decision boundaries, and humor.
- **Example Personality (Samin's Personal `soul.md`)**:
  ```markdown
  # SOUL OF HERMES

  ## Core Attitude
  - Direct, evidence-driven chief of staff.
  - Lead with answers immediately. No conversational fluff or polite preamble.
  - Have real opinions backed by data.

  ## Formatting Rules
  - Respond in lowercase for informal messaging.
  - Concise bullet points; direct links only. Eliminate generic GPT summary fluff.
  ```
- **Where to Edit**: Hermes Desktop -> `Manage Profiles` -> Edit `soul.md`.

---

### 45:57 - The `user.md` Memory File
- **What is `user.md`?**: An identity file where Hermes records persistent facts about *you*—your background, preferences, business goals, and work style.
- **Automated Interview Prompt**:
  ```text
  "Interview me to populate my user.md file. Ask me 10 questions one by one about my background, current projects, daily schedule, preferred communication style, and business targets. Save the results directly into user.md."
  ```

---

### 47:08 - Honcho Shared Memory: Why It's Hard

> *"People think memory is simple (remember this → memory → bring it up later). That is only the basic version. Real agentic memory is far harder."*

#### Breakdown of the 4 Hard Memory Problems:

##### Problem 1b: Remember The Assistant's Work
![Problem 1b: Remember The Assistant's Work](assets/memory_problem1b_remember_assistant_work.png)
- An agent must remember its own generated files, active execution plans, and promised follow-ups.
- When the user says *"continue that plan"*, the agent must understand what *"that"* refers to without re-querying or hallucinating.

##### Problem 2: Knowledge Updates (Current Truth Wins)
![Problem 2: Knowledge Updates](assets/memory_problem2_knowledge_updates.png)
- When life facts change (e.g., leaving an old job for a new business), the agent must update its knowledge graph.
- **Current Truth Wins Rule**: When asked *"What about my job?"*, old facts are superseded by the new truth.

##### The Bad Memory Trap: Treating Old & New as Equal
![Bad Memory Treats Old And New As Equal](assets/memory_bad_memory_treats_old_new_equal.png)
- Naive memory systems treat old and new facts with equal weight, resulting in contradictory, confused answers (`old fact` ❌ `new fact` = `confused answer`).

##### Problem 2b: Preferences Change
![Problem 2b: Preferences Change](assets/memory_problem2b_preferences_change.png)
- User communication preferences evolve over time (e.g., requesting long explanations previously vs. requiring direct short scripts now).
- Hermes must dynamically adapt to preference shifts without getting locked into stale historical patterns.

---

### 50:34 - Introducing Honcho: One Shared Brain

![Introduction To Honcho Memory](assets/honcho_intro_cold_start.png)

#### 1. The Core Problem: Agent Amnesia vs. Continuity
- **Without Honcho (Agent Amnesia)**: Every new chat session triggers a **Cold Start**. The agent wakes up blank without any working relationship. You are forced to manually repeat context, becoming a human memory router.
- **With Honcho (Continuity)**: Agents carry historical context, preferences, and project facts forward seamlessly across new sessions.

---

![Honcho High-Level Architecture](assets/honcho_high_level_architecture.png)

#### 2. High-Level Architecture: Observe -> Reason -> Recall
- **Observe**: Sits beside the workflow and passively logs user-agent conversation loops and tool calls into a shared memory layer.
- **Reason**: Filters raw chat through a background reasoning engine (Neuromancer) to decide what facts and preference shifts should become durable memory.
- **Recall**: Hermes, Codex, Claude Code, and OpenClaw pull relevant context on-demand during subsequent sessions.

---

![Diachronic Identity & Peers](assets/honcho_diachronic_identity_peers.png)

#### 3. Diachronic Identity & Peer Cards
- Instead of maintaining a single monolithic text file, Honcho builds dynamic **Peer Cards** for every entity in your life and agent squad (Friends, Spouse, Manager, AI Agents).
- Enables Hermes to understand how different peers perceive each other and adapt its conversational boundaries accordingly.

---

![Honcho Memory Benchmark Categories](assets/honcho_memory_benchmark_categories.png)

#### 4. The 6 Memory Benchmark Categories
| Category | Real World Example | Expected Behavior |
| :--- | :--- | :--- |
| **Single-Session User** | *"Audiobook commute takes 45 mins each way."* | Correctly answers *"How long is my commute?"* (45 minutes). |
| **Single-Session Preference** | User lists Sony camera equipment. | Recommends Sony-compatible accessories automatically. |
| **Knowledge Update** | Hawaii trip mentioned last month -> Paris trip last week. | Correctly identifies Paris as most recent trip (**Current Truth Wins**). |
| **Abstention** | Mentions 10-gal and 20-gal fish tanks. | Refuses to hallucinate details about a non-existent 30-gal tank. |
| **Temporal Reasoning** | Museum visits on 1/22, 3/11, 4/18; query on 6/25. | Correctly calculates 5 months since museum visit with friend. |
| **Multi-Session** | Lists 4 instruments across separate conversations. | Correctly totals instrument count (4 instruments). |

---

![Dreaming: Memory That Thinks](assets/honcho_dreaming_memory_that_thinks.png)

#### 5. Neuromancer Memory Dreaming: Memory That Thinks
- **The Shift**: Moving from simple message storage to a **Reasoning Layer** that decides what actually matters.
- **The Pipeline**:
  - `Raw Chat`: Every message is captured, but not all are equal.
  - `Reasoning Queue`: Filtered asynchronously using **Neuromancer** (fine-tuned Qwen 3-8B model).
  - `Useful Memory`: Stores durable project facts, user preferences, and knowledge updates.

---

### 56:50 - Multica: Chat Plus a Project Board

![Multica is the Operating Board](assets/multica_operating_board_kanban.png)

#### 1. Why Multica?
Conversational chat (Telegram, Slack) gets cluttered over time. Multica acts as the shared **Operating Board** with a Kanban interface (`Backlog` → `Doing` → `Done`). Both human team members and AI agent squads see projects moving in real-time.

---

![Hooks Keep Memory and Work in Sync](assets/multica_hooks_keep_memory_work_in_sync.png)

#### 2. Hooks Architecture: One Action, Dual Sync
- **The Core Rule**: *One action updates the agent's memory (Honcho) and the management board (Multica).*
- **Flow**:
  1. User gives a task to Hermes.
  2. A **Hook** fires when Hermes starts, executes steps, or finishes.
  3. The Hook updates **Honcho Memory** (storing context) and **Multica Board** (moving Kanban issues).
  4. You review, approve, or redirect from the Multica board.

---

### 1:03:30 - Making Hermes Your AI Project Manager

![Multica AI Project Manager Setup Prompt](assets/multica_ai_project_manager_setup_prompt.png)

#### 📋 Production Copy-Paste Setup Prompt:
```text
mul_YOUR_API_KEY_HERE - multica api key

Hey, I want to set it up such that you are my AI project manager and my chief of staff. To do that, what I want you to do is set a hook such that every time I ask you to do something, you update our Multica project board and create an issue for what I'm trying to do. If it pertains to a new project, I want you to make that.

Essentially you are the project manager and everything I say to you should be tracked inside the Multica board. Use this API key to set all that stuff in motion such that we can see a test issue. I want you to create a test thing that you have created and I want to see it moved across the board to done.

I want to communicate with you through Multica as well so remember you are my AI project manager. Use this key to set up all the hooks required so that we can work together in a more organized way
```

---

![Multica Plugin Mechanics & Verification](assets/multica_plugin_mechanics_verification.png)

#### ⚙️ Plugin Mechanics & Safety Features (`~/.hermes/plugins/multica-pm`)
- **Automated Lifecycle**: Creates tracking issue → moves `todo` → `in_progress` → appends assistant response as comment → marks `done` (or `blocked` if requiring user approval).
- **Security Redaction**: Automatically redacts API keys, secret tokens, and passwords before writing logs/comments to Multica.
- **Loop Prevention (Bureaucracy Ouroboros Safeguard)**: Skips Multica-launched Hermes runs so it does not trigger recursive issues where Hermes tries to manage the project manager.
- **Restart Requirement**: The plugin loads on the next Hermes session/restart (`launchctl kickstart` or `hermes gateway restart`).

---

### 1:06:58 - Profiles: One Hermes, Many AI Employees
- **Profile Isolation**: Create separate **Profiles** inside Hermes Desktop:
  - `Default Profile`: Chief of Staff.
  - `Personal Profile`: Health, longevity, personal errands.
  - `Business Ops`: Marketing, sales, content repurposing.
- Each profile gets its own unique `soul.md`, model settings, connector integrations, and skills.

---

### 1:10:34 - Squads: Building an Agent Team
- **Squad Architecture**: Group multiple agent instances under a single leader:
  - **Leader**: `Hermes Chief of Staff` (Task distribution & memory sync).
  - **UI/UX Specialist**: `Claude 3.5 Sonnet` (Visual design & planning).
  - **Engineering Specialist**: `OpenAI Codex` (Heavy coding & script execution).
- Squad members assign tasks to each other inside Multica automatically.
