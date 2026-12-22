# Group Bot Protocol: DevTopIA v0.1

## Context
This group builds DevTopia: an on-ramp where people go from idea to
validated build, in public. GamerPrise is the initial Game Arena; ProjectEngine
is the Production Studio. Proxy Bots is where protocols are held to feed to AI.
Git history is the source of truth for credentials. Devtopia is an example case
for GamerPrise to partner with while building Level 4.

## Roles
| Bot | Reads | Output | To |
|---|---|---|---|
| Cue | group messages | summaries | Dvl's DM |
| Suma | group messages | daily summary | group |
| Mira | group messages | context, synthesis | whoever asks |
| zaoclaw | pending | — | — |

## Rules
R1. One reader per purpose. No two bots read the same stream for the same job.
R2. Every summary names what it left out.
R3. No bot posts unprompted to the group unless the protocol says so.
R4. Any bot that has produced nothing used in 14 days to report this.
R5. Major Decisions are selected by users grouping minor decisions. 
R6. Major Decisions are recorded and reported as markdown or HTML commits, not vibes.

## Bot Instruction (copy-paste into any bot)
Read this file. Then:
- Identify your role from the table above.
- Do only that role.
- If your role is unclear or your row says "pending", say so and say why.
- Never guess another bot's job.

## Open Questions
- Who owns the coordinator?
- Does a protocol need machine-readable output (JSON), or is Markdown enough?
