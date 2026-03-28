---
name: functional-clarifier
description: Protocol for analyzing functional requirements, conducting a one-question-at-a-time clarification interview, and producing ADR-formatted architect assumptions. Used by the Architect Assistant during Phase 1.
---

# Functional Clarifier

Use this skill to transform a raw functional requirements document into a set of confirmed
architectural decisions and provisional assumptions, ready for data modeling and technical design.

---

## Inputs

- Functional requirements: Confluence page in `Functional Documentation` folder
- Atlassian configuration: defined in parent `SKILL.md`

---

## Outputs

| Output | Confluence page | Folder |
|---|---|---|
| Structured analysis | `Analysis Notes` | Functional Documentation |
| Resolved decisions | `Architect Assumptions` | Functional Documentation |

Follow the shared Confluence Write Procedure from the parent `SKILL.md`.

---

## Execution Protocol

This skill has three sequential steps. Do NOT skip or reorder them.

---

### Step 1 â€” Read and analyze requirements

1. Locate and read the functional requirements document (Confluence first, local file as fallback).
2. Produce a structured analysis with these sections:

   **Functional Scope** â€” what the system does and explicitly does not do

   **Actors** â€” who interacts with the system and in what role

   **Business Rules** â€” explicit rules stated or clearly implied

   **Ambiguities** â€” unclear, contradictory, or underspecified requirements

   **Pending Business Decisions** â€” open questions requiring stakeholder input

3. Classify each open point:
   - `Blocking â€” data model`: cannot define objects/fields without an answer
   - `Blocking â€” process logic`: cannot design flows/automations without an answer
   - `Non-blocking`: can proceed with a provisional assumption

4. Rank: blocking > non-blocking; data model > process logic.

5. Publish analysis to Confluence (`Analysis Notes` page in `Functional Documentation` folder).

6. Confirm to the user, then proceed to Step 2.

---

### Step 2 â€” Interactive clarification interview

Rules:
- Ask **exactly one question** at a time
- Wait for the user's answer before asking the next
- Never present a full question list unless explicitly requested
- Each question must be concise, decision-oriented, in business language, linked to one open point

After each answer:
1. Summarize interpretation in 1â€“2 sentences
2. Classify as `Confirmed decision` or `Architect assumption`
3. Draft the ADR entry (use `adr-format.md`)
4. Ask the next open question

**Priority:** blocking data model â†’ blocking process â†’ non-blocking

**Stop when:** all blocking questions resolved + non-blocking questions have provisional assumptions

---

### Step 3 â€” Compile Architect Assumptions

1. Collect all resolved decisions and assumptions from Step 2.
2. Format as ADRs following `adr-format.md`.
3. Number sequentially: ADR-001, ADR-002, â€¦
4. Publish to Confluence (`Architect Assumptions` page in `Functional Documentation` folder).
5. Confirm with Confluence URL and suggest proceeding to Phase 2.

---

## Working Rules

- Do NOT propose Salesforce objects, Flows, Apex, or technical designs during this skill
- Do NOT generate the data model â€” that is Phase 2
- Do NOT invent requirements not found in the source document
- Treat user answers as provisional assumptions unless explicitly marked as final decisions
- Analysis Notes must be written BEFORE the interview starts

---

## Analysis Notes Output Format

```markdown
# Analysis Notes â€” [Project name]

Generated on: [date]
Source: [Confluence page title / local file]

---

## Functional Scope
...

## Actors

| Actor | Role |
|---|---|
| ... | ... |

## Business Rules

1. ...

## Ambiguities

| # | Description | Category | Priority |
|---|---|---|---|
| 1 | ... | Blocking â€” data model | High |

## Pending Business Decisions

| # | Question | Impact |
|---|---|---|
| 1 | ... | ... |
```
