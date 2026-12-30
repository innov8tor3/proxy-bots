# Governance-to-Asset Protocol

> **Status:** Active Draft (`v1.0`)  
> **Template Reference:** Generated using `protocols/meta/protocol-factory.md` (`v1.0`)  
> **Domain:** BOPE (Ventures / Civic Commons)  
> **Tier:** T4  
> **Boundary:** CONFIRM  
> **Updated:** 2026-12-30  

## 1. Purpose
Turn slow, recurring charity and sports club governance obligations (Harrow Carers Trustee due diligence, Uxbridge Sports Club H&S audits) into clean, reusable Markdown dashboards and public assets inside `citizen-services`—reducing Trustee drag and building verifiable proof of work.

## 2. Trigger
- Upcoming board, subcommittee, or audit commit point (e.g., USC Audit Meeting **20/1/27**, HC 8-meeting annual cycle).
- Receipt of updated policy documents, audit spreadsheets, or large board paper bundles (post-`heavy-comms.md` triage).
- Need to publish transparent, navigable policies after leaving an umbrella body (e.g., Carers Trust transition).

## 3. Inputs Needed
- Raw governance input (H&S policy updates, board bundle summary, meeting notes, spreadsheet action items).
- Target repository folder: `citizen-services` (e.g., `citizen-services/carers/` or `citizen-services/usc/`).
- Stakeholder owners (e.g., Marcus Robinson, John Maloney, Stephen Otter for USC; PK/GB/Trustees for HC).

## 4. Steps
1. **Extract Commit Points** — Pull only concrete decisions, action owners, deadlines, and compliance gaps from raw board packs or audit notes. Ignore conversational fluff.
2. **Tag Status Clearly** — Map every item using standard indicators: `✅✅` Complete, `❌` Incomplete, `🕳️` Unplanned, `✋` Paused, `⛓️` Ops Drag.
3. **Convert to Structured Asset** — Generate a clean, single-file Markdown report, ToDo tracker, or policy index (linking back to central storage where originals live).
4. **Sanitize Before Publishing** — Strip any confidential personal data, beneficiary details, private emails, or unapproved draft disputes.
5. **Commit & Circulate** — Save the sanitized asset into `citizen-services`, share the link ahead of the next commit-point meeting, and log the "audited complete" date.

## 5. Action Boundaries
- **AUTO:** Distilling non-sensitive meeting notes into draft action lists, formatting Markdown tables/checklists, and applying status markers.
- **CONFIRM:** Publishing policy indexes or diligence reports to a public GitHub repo, circulating finalised docs to Trustee boards or club committees, or announcing public transitions.
- **REFUSE:** Uploading confidential charity beneficiary records, personal contact lists, or unredacted legal/HR disputes to public GitHub repositories.

## 6. Commit Point / Done Criteria
- Governance meeting or policy update produces at least one clean, version-controlled asset in `citizen-services`.
- Every open action has a named owner and target date.
- Originals remain safely archived in the organisation's central storage (not trapped in personal email).
