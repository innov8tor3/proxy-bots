# Commit-Point & Repo-Routing Protocol

> **Status:** Active Draft (`v1.0`)  
> **Domain:** Shared (FM Personal OS & BOPE Ventures)  
> **Tier:** T3  
> **Boundary:** CONFIRM  
> **Updated:** 2026-12-30  
> **Repo:** `innov8tor3/proxy-bots`  
> **Template:** [`protocol-factory.md`](protocol-factory.md)

## 1. Purpose
Eliminate document sprawl and end-of-session "where does this go?" friction by enforcing a single Commit-Point rule and clear routing across GitHub repositories, transient Google Docs, and paper lists.

## 2. Trigger
Run at the end of every focused work session (early morning slot, coffee shop session, or major AI synthesis pass) whenever new rules, assets, HTML snapshots, or action outputs have been produced.

## 3. Inputs Needed
- Raw session output (`.md` protocol, `.html` page, AI summary, or red/bold action items).
- Destination check: Is this permanent/reusable, or temporary/scratchpad?

## 4. Steps
1. **Classify the artefact:**
   - **Reusable protocol or Personal OS / bot rule** -> `innov8tor3/proxy-bots`
   - **GamerPrise product, GP L1–L6 pages, HR/Health protocols** -> `innov8tor3/project-engine`
   - **Civic/trustee work (USC audits, Harrow Carers policies)** -> `innov8tor3/citizen-services`
   - **Commons discovery, audience matching, Michel Bauwens work** -> `innov8tor3/audience-finder`
   - **Active scratchpad / live meeting notes only** -> Transient GDoc or Keep (must be cleared on monthly refresh).
2. **Run a quick hygiene check:** Strip API keys, sensitive personal/bank/BUPA details, or raw internal IDs before committing to any public repo.
3. **Commit via GitHub Web UI:** Create or update the lowercase kebab-case file (e.g., `commit-points.md`), using a short message (`add: <name> v1.0` or `update: <name> v1.1`).
4. **Close the loop:** Mark the originating item on your Weekly Action List or Landscape doc with `✅` and link to the committed GitHub URL instead of duplicating the text.

## 5. Action Boundaries
- **AUTO:** Draft the commit summary, propose the target repo/path, and check formatting against `protocol-factory.md`.
- **CONFIRM:** Human approves the final file placement and performs the GitHub Web UI commit (especially before publishing anything to a public repo).
- **REFUSE:** Never commit private financial records, legal case files, medical/BUPA membership details, or unprocessed bulk email dumps to GitHub.

## 6. Commit Point / Done Criteria
Complete when the session's durable output lives in **one** canonical GitHub file, sensitive data is excluded, and no duplicate copy is left floating in an untracked Google Doc or scratchpad.
