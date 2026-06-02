<div align="center">

# 🧠 elicit-first

**A system prompt skill that forces AI assistants to think before they code.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Prompt Engineering](https://img.shields.io/badge/type-system%20prompt-blue)](.)
[![Works with](https://img.shields.io/badge/works%20with-Claude%20%7C%20GPT%20%7C%20any%20LLM-green)](.)
[![Token Efficient](https://img.shields.io/badge/token-efficient-orange)](.)

*Stop getting wrong code fast. Start getting right code — the first time.*

</div>

---

## The Problem

You describe a task. The AI immediately writes 200 lines of code. Then you say *"no, that's not what I meant"* — and you spend the next hour correcting a misunderstood spec.

Sound familiar?

---

## The Solution

**elicit-first** is a system prompt skill that installs a 3-phase requirements elicitation process into any AI assistant. Before writing a single line of code, the AI:

1. **Maps all ambiguities** — identifies every decision point and edge case in your request
2. **Asks structured questions** — grouped by domain, with clear multiple-choice options
3. **Builds a flowchart** — draws the full logic map and asks you to confirm before proceeding

Code is written **only** after you say `"proceed"`.

---

## How It Works

```
User describes task
        │
        ▼
┌──────────────────────────────┐
│  PHASE 1 — Ambiguity Matrix  │  ← Identifies all if/else branches
│  Grouped questions A, B, C…  │    and unknown edge cases
│  Multiple-choice options      │
└──────────┬───────────────────┘
           │ user answers
           ▼
┌──────────────────────────────┐
│  PHASE 2 — Correction Round  │  ← Only asks NEW questions
│  Delta questions only         │    revealed by Phase 1 answers
│  Max 4 follow-ups             │    Skipped if nothing new
└──────────┬───────────────────┘
           │ user answers
           ▼
┌──────────────────────────────┐
│  PHASE 3 — Logic Map         │  ← ASCII flowchart of all scenarios
│  Decision summary table       │    Compact decision table
│  Confirmation gate            │    Waits for "proceed"
└──────────┬───────────────────┘
           │ "proceed"
           ▼
       Implementation
```

---

## Quick Start

### 1. Copy the skill

Grab [`elicitation-skill.md`](./elicitation-skill.md) — that's the entire system prompt.

### 2. Paste into your AI's system prompt

**Claude (claude.ai):**
> Open a new chat → click the settings/system prompt area → paste the skill content

**ChatGPT:**
> Go to [CustomGPT builder](https://chat.openai.com/gpts/editor) → paste into "Instructions"

**API usage:**
```python
with open("elicitation-skill.md", "r") as f:
    system_prompt = f.read()

response = client.messages.create(
    model="claude-opus-4-6",
    system=system_prompt,
    messages=[{"role": "user", "content": "Build me a priority queue for warehouse inventory sync"}]
)
```

### 3. Describe your task normally

The AI takes it from there. When you're satisfied with the logic map — type `proceed`.

---

## Example

**You say:**
> I need logic that syncs inventory from our ERP to two marketplace accounts. The first account has higher priority. Items can be archived or active on the marketplace side.

**Phase 1 output:**

```
📋 Phase 1 — Clarifying Questions

[Category A: Priority & Distribution]
A1. When Account 1 gets the stock — what happens to Account 2?
    (a) Account 2 is zeroed out (stock taken by A1)
    (b) Account 2 gets the same quantity independently
    (c) Account 2 is not touched

A2. If Account 1 is not found on the marketplace — does Account 2 get full quantity?
    (a) Yes, full quantity
    (b) Yes, but only if no other account has it
    (c) Skip entirely

[Category B: Archived Items]
B1. If Account 1 is archived — should it be unarchived and restocked?
    (a) Yes, always unarchive + restock
    (b) No, skip archived accounts
    (c) Ask per-item

B2. If Account 1 is archived and Account 2 is active — what happens to Account 2?
    (a) Zero it out (stock goes to unarchived A1)
    (b) Leave it as-is
    (c) Zero it only after A1 is confirmed live

[Category C: Edge Cases]
C1. What if both accounts are NotFound?
    (a) Skip silently
    (b) Log as error
    (c) Create new listings

> Answer each (e.g. A1→a, A2→a, B1→a, B2→a, C1→a)
```

**You answer:** `A1→a, A2→a, B1→a, B2→a, C1→a`

**Phase 3 output:**

```
✅ Phase 3 — Logic Map

START (per SKU × warehouse)
  └─ Account 1 found on marketplace?
       ├─ NO
       │    └─ Account 2 found?
       │         ├─ NO       → skip both silently
       │         ├─ archived → unarchive A2 + set stock = ERP qty
       │         └─ active   → set stock = ERP qty
       └─ YES
            ├─ archived → unarchive A1 + set stock = ERP qty
            │    └─ Account 2 active? → zero out A2
            └─ active   → set stock = ERP qty
                 └─ Account 2 active? → zero out A2

Decision summary:
| Scenario                         | A1 Action              | A2 Action         |
|----------------------------------|------------------------|-------------------|
| A1 active, A2 active             | Restock → ERP qty      | Zero out          |
| A1 archived, A2 active           | Unarchive + restock    | Zero out          |
| A1 archived, A2 archived         | Unarchive + restock    | Leave untouched   |
| A1 not found, A2 active          | —                      | Restock → ERP qty |
| A1 not found, A2 archived        | —                      | Unarchive + restock |
| Both not found                   | —                      | Skip silently     |

> Does this match your intent? Say "proceed" to start implementation.
```

---

## Key Design Principles

| Principle | What it means |
|-----------|--------------|
| **No code until confirmed** | Implementation locked behind `"proceed"` gate |
| **Token efficiency** | Prompt in English regardless of conversation language; symbols over words |
| **Delta-only follow-ups** | Phase 2 never re-asks what was already answered |
| **Language-agnostic output** | Responds in the language of the conversation |
| **Maximum coverage, minimum questions** | Aims for 4–8 questions to cover all branches |

---

## When To Use This

✅ Complex business logic with multiple conditions  
✅ Data sync / ETL pipelines  
✅ Priority systems, queues, workflows  
✅ Any feature where "the edge cases matter"  
✅ Onboarding a new codebase area  

❌ Simple one-liner questions (`"how do I reverse a string?"`)  
❌ Pure content generation (writing, translation)  
❌ Already fully-specified tasks with no ambiguity  

---

## Repository Structure

```
elicit-first/
├── README.md                  ← you are here
├── elicitation-skill.md       ← the system prompt (copy this)
└── examples/
    └── inventory-sync.md      ← full worked example
```

---

## Background

This approach is rooted in established software engineering practices:

- **Requirements Elicitation** — the BA discipline of extracting real needs before building
- **Scenario-Based Requirements** — validating logic through concrete situations
- **Hierarchical Ambiguity Decomposition** — grouping unknowns by domain (A/B/C) and sub-question (A1/A2)
- **Socratic Method** — narrowing understanding through sequential, structured questioning

The 3-phase structure (broad → delta → confirm) mirrors how experienced engineers de-risk scope before writing a line of code.

---

## Integrations — How to Connect the Skill

### Claude.ai (Web / Mobile)

Claude.ai doesn't expose a persistent system prompt in regular chats, but you have two options:

**Option A — Projects (recommended)**
1. Open [claude.ai](https://claude.ai) → **Projects** → **New Project**
2. Click **Project Instructions**
3. Paste the contents of `elicitation-skill.md`
4. Every chat inside this project will have the skill active automatically

**Option B — Per-chat (manual)**
1. Start a new chat
2. Send the skill content as your **first message**, prefixed with:
   ```
   Use this as your operating instructions for this conversation:
   <paste elicitation-skill.md here>
   ```
3. Then send your actual task in the next message

---

### Cursor (AI code editor)

Cursor reads `.cursorrules` or the `rules` block in `.cursor/config` at the repo root.

**Option A — `.cursorrules` file (global for repo)**
```bash
# In your project root:
cp elicitation-skill.md .cursorrules
```
Cursor will attach this as context to every AI request in the project.

**Option B — Per-chat in Cursor**
1. Open the AI chat panel (`Cmd+L` / `Ctrl+L`)
2. Click the `+` button → **Add context** → paste the skill or reference the file

**Option C — User-level rules (applies to all projects)**
1. `Cursor Settings` → `General` → `Rules for AI`
2. Paste the skill content

> **Invoke:** Just describe your task normally. The skill triggers automatically on any logic/implementation request. Type `proceed` when ready to code.

---

### Claude Code (CLI)

Claude Code reads `CLAUDE.md` in your project root as persistent instructions.

```bash
# Copy skill into your project's CLAUDE.md
cat elicitation-skill.md >> CLAUDE.md

# Or create a standalone file and reference it
cp elicitation-skill.md .claude/elicitation-skill.md
```

Then add to your `CLAUDE.md`:
```markdown
## Active Skills
@.claude/elicitation-skill.md
```

> **Invoke:** Describe any task in the terminal. Claude Code will run the 3-phase process before generating code. Type `proceed` to unlock implementation.

---

### Windsurf (Codeium)

Windsurf uses `.windsurfrules` at the project root — identical pattern to Cursor:

```bash
cp elicitation-skill.md .windsurfrules
```

---

### Continue.dev (VS Code / JetBrains extension)

Add the skill as a system prompt in your `~/.continue/config.json`:

```json
{
  "models": [
    {
      "title": "Claude with Elicit-First",
      "provider": "anthropic",
      "model": "claude-opus-4-6",
      "systemMessage": "<contents of elicitation-skill.md>"
    }
  ]
}
```

---

### OpenAI / API (any LLM)

```python
from pathlib import Path
import anthropic  # or openai

skill = Path("elicitation-skill.md").read_text()

# Anthropic
client = anthropic.Anthropic()
response = client.messages.create(
    model="claude-opus-4-6",
    system=skill,
    messages=[{"role": "user", "content": "your task here"}]
)

# OpenAI
from openai import OpenAI
client = OpenAI()
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {"role": "system", "content": skill},
        {"role": "user", "content": "your task here"}
    ]
)
```

---

### n8n / LangChain / Custom Agents

Pass `elicitation-skill.md` content as the **system message** node before any user input reaches the LLM node. The skill is stateless — no memory or tools required.

```python
# LangChain example
from langchain_anthropic import ChatAnthropic
from langchain_core.messages import SystemMessage, HumanMessage

skill = Path("elicitation-skill.md").read_text()
chat = ChatAnthropic(model="claude-opus-4-6")

messages = [
    SystemMessage(content=skill),
    HumanMessage(content="Build me a retry queue with exponential backoff")
]
response = chat.invoke(messages)
```

---

## How to Invoke

Regardless of platform, the trigger is always the same:

| You want | What to type |
|----------|--------------|
| Start elicitation | Describe your task naturally — skill activates automatically |
| Skip to code | Add `"skip elicitation, just code it"` to your message |
| Unlock implementation after Phase 3 | `proceed` or `start implementation` or `приступай к реализации` |
| Restart elicitation mid-task | `"let's go back to phase 1"` |
| Ask about a specific scenario | `"what happens in the case where X?"` — the flowchart covers it |

---

## Contributing

Issues and PRs welcome. Especially interested in:

- Worked examples for different domains (auth flows, billing logic, state machines)
- Adaptations for specific AI platforms
- Translations of the README

---

## License

MIT — use freely, attribution appreciated.

---

<div align="center">

**Built for engineers who are tired of correcting AI that didn't understand the spec.**

</div>
