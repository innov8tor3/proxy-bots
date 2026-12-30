# Smart-Dash Protocol (Snapshot Dashboards)

> **Status:** Active Draft (`v1.0`)  
> **Template Reference:** Generated using `protocols/meta/protocol-factory.md` (`v1.0`)  
> **Domain:** Shared (FM Personal OS & BOPE Ventures)  
> **Tier:** T3  
> **Boundary:** AUTO  
> **Updated:** 2026-12-30  

## 1. Purpose
Generate lightweight, scannable single-page status snapshots (Markdown tables or single-file HTML dashboards) so you—and collaborators—can see exact progress, blockers, and next actions across FM Meta, BOPE Meta, or civic projects in under 30 seconds.

## 2. Trigger
- End of a weekly sprint or **Monday Intake**.
- Ahead of a key commit-point meeting (e.g., USC Audit Meeting, HC Trustee board, Rohit accountability check-in, advisor catch-up).
- When a Landscape doc grows too dense to scan quickly during a working session.

## 3. Inputs Needed
- Active Landscape doc, WAL notes, or `governance-to-asset.md` summary.
- Current status indicators: `✅✅` Complete | `❌` Incomplete | `🕳️` Unplanned | `📦` Archived | `✋` Paused | `🏵️` Committed | `⛓️` Ops Drag.
- Target format: Markdown table (for GitHub `.md` / README) **OR** single-file HTML (glassmorphic/dark-mode ready for GitHub Pages).

## 4. Steps
1. **Define the View Scope** — Pick *one* focused lens per dashboard (e.g., *FM T1/T2 Critical*, *GP L3 Launch*, *USC Audit*, *HC Governance*, or *12-Bot Roster Status*).
2. **Pull Only Signal Rows** — Limit each dashboard to core columns: **Item / Stream** | **Tier/Domain** | **Status** | **Next Action** | **Owner / Due**. Strip narrative history.
3. **Highlight Blockers at the Top** — Group `⛓️` Ops Drag, `❌` Incomplete carryovers, and `🔴 Red` tool-fuel alerts (`fuel-gauge.md`) above completed items so bottlenecks jump off the screen.
4. **Render Cleanly** —
   - Use plain Markdown tables for fast web-UI edits in `proxy-bots` or `citizen-services`.
   - Use single-file HTML (no heavy build tools/dependencies) when publishing a visual snapshot on GitHub Pages.
5. **Stamp & Archive** — Include a `Last Updated: YYYY-MM-DD` header and link directly to the source Landscape doc or protocol.

## 5. Action Boundaries
- **AUTO:** Generating draft Markdown tables or single-file HTML snapshots from active notes, applying visual status markers, and bubbling `⛓️` Ops Drag items to the top.
- **CONFIRM:** Publishing dashboards containing partner names, club/charity schedules, or audit dates to a public GitHub Pages URL.
- **REFUSE:** Embedding private financial account numbers, personal addresses, passwords, medical details, or confidential beneficiary data inside any public HTML/MD dashboard.

## 6. Commit Point / Done Criteria
- Dashboard displays current status, active blockers, and immediate next actions on a single screen with zero clutter.
- `Last Updated` timestamp is stamped and the file is committed to its target repo (or linked from the active Landscape doc).
