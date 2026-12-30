# Protocol-Factory Meta-Protocol

> **Status:** Active Draft (`v1.0`)  
> **Repo:** `innov8tor3/proxy-bots`  
> **Purpose:** Convert raw notes, landscape documents, Telegram threads, or voice/text brain-dumps into clean, version-controlled Markdown protocols in under 10 minutes.  
> **Core Rule:** Speed is our friend — ship signal first, refine in future commits.

---

## 1. When to Trigger This Protocol

Use this meta-protocol whenever:
- A recurring task or **Ops Drag** appears more than twice.
- A landscape doc, Google Keep note, or Telegram thread contains buried rules worth keeping.
- An AI agent (Gemini, Grok, Mira) needs repeatable instructions instead of a fresh prompt every session.
- You need to turn messy **FM Meta** or **BOPE Meta** context into a permanent **Commit Point**.

Do **not** use this for one-off tasks or raw brainstorming.

---

## 2. The 4-Step Factory Loop

1. **Extract (Raw Input)**
   Paste the messy source text (landscape snippet, TG chat, email thread, or rough bullets) directly into your AI assistant with the **Factory Prompt** in Section 4.

2. **Standardize (Markdown Output)**
   Force the output into the **Protocol Template** in Section 3. No sprawling prose, no deep edge-case essays on `v1.0`.

3. **Gate & Check (Safety + Ownership)**
   Assign two labels before saving:
   - **Action Boundary:** `AUTO` | `CONFIRM` | `REFUSE`
   - **Target Repo:** `proxy-bots` | `project-engine` | `citizen-services` | `audience-finder`

4. **Commit (Web UI Drop)**
   Create or edit the `.md` file directly in GitHub's browser UI, commit with a short message (`add: <protocol-name> v1.0`), and stop tweaking. Link it from your landscape doc if needed.

---

## 3. Standard Protocol Template

Copy this skeleton for every new protocol:

```markdown
# [Protocol Name]

> **Status:** Draft | Active | Paused | Archived  
> **Domain:** FM (Personal OS) | BOPE (Ventures) | Shared  
> **Tier:** T1 | T2 | T3 | T4  
> **Boundary:** AUTO | CONFIRM | REFUSE  
> **Updated:** YYYY-MM-DD  

## 1. Purpose (1–2 sentences)
What friction or drag does this remove?

## 2. Trigger
When do I (or an agent) run this?

## 3. Inputs Needed
- Input 1
- Input 2

## 4. Steps
1. Step one (actionable verb first)
2. Step two
3. Step three

## 5. Action Boundaries
- **AUTO:** Safe to execute without asking.
- **CONFIRM:** Draft and wait for human sign-off.
- **REFUSE:** Never execute; escalate or drop.

## 6. Commit Point / Done Criteria
How do we know this run is complete, and where does the output live?
