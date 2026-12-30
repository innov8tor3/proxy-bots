# Fuel-Gauge Protocol

> **Status:** Active Draft (`v1.0`)  
> **Template Reference:** Generated using `protocols/meta/protocol-factory.md` (`v1.0`)  
> **Domain:** Shared (FM Personal OS & BOPE Ventures)  
> **Tier:** T3  
> **Boundary:** AUTO  
> **Updated:** 2026-12-30  

## 1. Purpose
Monitor AI tool usage, API limits, and throttling across Gemini, Grok, and Mira so a sudden rate limit, token cap, or Drive glitch never halts active protocol builds or project momentum.

## 2. Trigger
- Any AI tool returns a rate-limit, monthly quota, or cooldown warning (e.g., Mira 8-day refresh, Grok throttling, Gmail API parse pause).
- Before kicking off a heavy multi-pass batch job (e.g., email cross-checks, full repo sweeps, large HTML generation).
- When a tool exhibits temporary access bugs (e.g., Gemini/Drive read failure).

## 3. Inputs Needed
- Active task type (Workspace triage, HTML/MD generation, TG chat synthesis).
- Current tool status (Green / Amber / Red) for Gemini, Grok, and Mira.
- Latest saved commit point (GitHub `.md`, Google Doc, or local snapshot).

## 4. Steps
1. **Check Fuel Status** — Assign a quick status to the active tool:
   - `🟢 Green`: Normal headroom — proceed.
   - `🟡 Amber`: Approaching cap, slow responses, or heavy batch ahead — chunk work and save commit points more frequently.
   - `🔴 Red`: Throttled, capped, or broken — halt immediately and switch.
2. **Route by Tool Strength** — Match the task to the right engine:
   - **Gemini:** Primary for Google Drive / Gmail access, synthesis, and large-context drafting.
   - **Grok:** Backup for rapid HTML generation and security sweeps on stored snapshots.
   - **Mira:** Internal Telegram chat extraction and community-layer protocol drafts (avoid heavy external lookups).
3. **Chunk Heavy Operations** — Never run full-inbox parses or massive multi-file sweeps in one call; split into small domain batches to avoid multi-hour API pauses.
4. **Save Before Switching** — Drop a quick commit point (GitHub `.md` or working Landscape snippet) before toggling tools so zero context is lost.
5. **Log Fuel Warnings** — If running a shared/community bot (e.g., Mira/Hermes in TG), output a brief DM fuel warning when usage hits Amber.

## 5. Action Boundaries
- **AUTO:** Checking status, chunking batch prompts, saving intermediate `.md` commit points, switching to an available backup tool, and emitting DM fuel warnings.
- **CONFIRM:** Upgrading paid API tiers, purchasing extra token credits, or disabling an active community bot due to cap exhaustion.
- **REFUSE:** Retrying heavy failing API loops repeatedly (burns quota and deepens cooldown pauses).

## 6. Commit Point / Done Criteria
- Active session transitions smoothly to a working tool with zero lost progress.
- Any `🔴 Red` outage or cooldown date is noted in the active Landscape doc so future sessions route around it automatically.
