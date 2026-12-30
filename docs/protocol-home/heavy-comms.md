# Heavy-Comms Protocol

> **Status:** Active Draft (`v1.0`)  
> **Template Reference:** Generated using `protocols/meta/protocol-factory.md` (`v1.0`)  
> **Domain:** Shared (FM Personal OS & BOPE Ventures)  
> **Tier:** T3  
> **Boundary:** CONFIRM  
> **Updated:** 2026-12-30  

## 1. Purpose
Prevent oversized email attachments (such as Harrow Carers board bundles or legal packs) from exhausting Google Drive storage (74–80% capacity) or stalling Trustee and personal triage workflows.

## 2. Trigger
- An incoming email arrives with large attachments or multi-document bundles (e.g., HC governance packs, legal PDFs, property schedules).
- Gmail storage usage spikes or approaches threshold levels (currently ~35% of total 15 GB quota).
- Sparky / Gmail filter flags a message under the `heavy` label.

## 3. Inputs Needed
- Flagged email thread with oversized attachment(s).
- Target temporary workspace: Google Drive `PDF+ AI Triage` folder.
- Target permanent home (if civic/governance): `citizen-services` GitHub repo (e.g., `carers/` subfolder) or dedicated offline/HC storage.

## 4. Steps
1. **Label & Isolate** — Tag the email with the `heavy` label immediately; keep it out of peak morning T1/T2 focus slots.
2. **Extract to Triage Zone** — Download and move the attachment into the Google Drive `PDF+ AI Triage` folder so AI tools can parse it cleanly without re-reading the full inbox.
3. **Chunk & Distill** — Use Gemini (or NotebookLM) to break large bundles into concise action summaries, key dates, and due diligence checkpoints.
4. **Commit to Permanent Asset** — Save distilled civic/trustee outputs as Markdown inside the appropriate repo (e.g., `citizen-services/carers`) rather than leaving raw files circulating in email.
5. **Reclaim Quota** — Once verified and archived externally (or handed back to the originating organisation's own space, e.g., HC Gmail space), strip or delete the oversized email/attachment from personal Gmail and empty Trash.

## 5. Action Boundaries
- **AUTO:** Applying the `heavy` label, routing extracted PDFs into the AI Triage folder, and generating draft summaries/checklists.
- **CONFIRM:** Deleting original emails with attachments from Gmail, emptying Trash, or publishing distilled governance reports to a public GitHub repository.
- **REFUSE:** Uploading confidential personal, medical, or sensitive charity beneficiary data to public AI folders or public GitHub repos.

## 6. Commit Point / Done Criteria
- Oversized attachment is distilled into a concise summary or action list.
- Storage impact is cleared (email archived/deleted after verification, Drive quota reclaimed).
- Any recurring sender burden (e.g., HC board bundles) is flagged for ownership transfer to the originating body.
