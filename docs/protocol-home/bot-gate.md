# Bot-Gate Protocol (`AUTO / CONFIRM / REFUSE`)

> **Status:** Active Draft (`v1.0`)  
> **Template Reference:** Generated using `protocols/meta/protocol-factory.md` (`v1.0`)  
> **Domain:** Shared (FM Personal OS & BOPE Ventures)  
> **Tier:** T3  
> **Boundary:** CONFIRM  
> **Updated:** 2026-12-30  

## 1. Purpose
Establish a single safety and permissioning standard governing what all `proxy-bots`, 12-agent roster bots, and community bots (Mira, Hermes, Bonfires) can execute automatically, what needs human sign-off, and what they must strictly refuse.

## 2. Trigger
- Creating or updating any bot/agent workflow, `.md` protocol, or `agents.md` / `persona.md` file.
- Connecting an AI agent to external accounts (Gmail, Google Drive, GitHub, Telegram, Discord, crypto wallets).
- Reviewing a new action request from a community or collaborator bot.

## 3. Inputs Needed
- Proposed bot action and target system (e.g., Gmail label, GitHub commit, public post, financial transfer).
- Risk level (reversible vs. irreversible; private vs. public; zero-cost vs. paid).
- Human owner responsible for sign-off.

## 4. Steps
1. **Classify the Action** — Map every requested bot action into exactly one gate:
   - **`AUTO`:** Reversible, low-risk, internal-only tasks (drafting text, applying labels, summarizing PDFs, flagging `⛓️` Ops Drag, saving `.md` drafts, emitting fuel warnings).
   - **`CONFIRM`:** External-facing, destructive, financial, or reputational actions (sending emails, deleting files/originals, publishing public GitHub repos, signing off H&S/Trustee reports, API tier upgrades).
   - **`REFUSE`:** Unsafe, irreversible, or high-liability actions (sharing private IDs/credentials/medical records publicly, executing unapproved crypto transactions, overriding legal/tax filings, looping failing API calls).
2. **Enforce Whitelists** — For community bots (TG/Discord), restrict links and integrations to approved whitelist URLs (X, LinkedIn, Substack, GitHub) and apply volume limiters.
3. **Require Explicit Human Check for `CONFIRM`** — Bot must pause, present a concise draft or summary, and wait for explicit approval before executing.
4. **Log Refusals Cleanly** — When hitting `REFUSE`, halt immediately, state the reason in one sentence, and escalate to the human owner without retrying.
5. **Version & Link** — Record the assigned gate in the header of every protocol file using the `protocol-factory.md` standard.

## 5. Action Boundaries
- **AUTO:** Classifying new draft actions, enforcing rate/volume limiters, and pausing on `CONFIRM` triggers.
- **CONFIRM:** Promoting any action from `CONFIRM` to `AUTO`, or changing whitelist URLs/permissions on live community bots.
- **REFUSE:** Bypassing human sign-off on financial, legal, medical, credential, or irreversible deletion actions.

## 6. Commit Point / Done Criteria
- Every active bot or protocol has an explicit `AUTO / CONFIRM / REFUSE` gate declared in its header.
- Zero unapproved external, destructive, or sensitive actions are permitted in automated flows.
