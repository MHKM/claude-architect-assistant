---
name: ADR Format for Architect Assumptions
description: Defines the Architecture Decision Record (ADR) format to be used when generating the Architect Assumptions document. Each resolved decision or assumption must follow this structure, capturing context, the decision itself, and its consequences for downstream design.
argument-hint: Use this skill whenever generating or updating an Architect Assumptions document.
tools: []
---

# ADR Format for Architect Assumptions

This skill defines the standard format for documenting architecture decisions and assumptions
produced during the functional clarification process.

Each entry must follow the **ADR (Architecture Decision Record)** structure below.

---

## Entry format

```md
## ADR-[NNN] - [Short descriptive title]

**Status:** Accepted | Assumed | Open  
**Date:** YYYY-MM-DD

### Context
[Why this decision was needed. Describe the ambiguity or functional situation that forced a choice.]

### Decision
[The confirmed decision or assumption in clear, concise terms.]

### Consequences
[What this decision implies for the data model, process logic, or implementation.
What alternatives are now ruled out.]
```

---

## Status values

| Status | When to use |
|---|---|
| `Accepted` | Explicitly confirmed by the user/stakeholder |
| `Assumed` | Inferred by the architect as the most reasonable option; not explicitly confirmed |
| `Open` | Still unresolved; kept for tracking purposes |

---

## Numbering

- Use sequential three-digit numbering: `ADR-001`, `ADR-002`, etc.
- Number by order of resolution, not by topic.

---

## Document structure

```md
# Architect Assumptions — [Project name]

Generated on: [date]  
Source: Functional requirements from Confluence space [space key]

---

## Index

| ADR | Title | Status |
|---|---|---|
| ADR-001 | [title] | Accepted |
| ADR-002 | [title] | Assumed |

---

[One ADR entry per decision, using the format above]
```

---

## Rules

- Do NOT collapse multiple decisions into one ADR entry.
- The **Context** section must explain why the question arose from the requirements.
- The **Consequences** section must include at least one concrete impact on the Salesforce data model or process design.
- If a decision was not explicitly confirmed by the user, mark it as `Assumed`.
- Keep language precise and implementation-oriented — this document feeds the Salesforce Data Modeler directly.
