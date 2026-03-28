---
name: automation-identifier
description: Identifies and catalogs all Salesforce automations and custom developments (Flows, Apex, LWC, validation rules, integrations) required to implement the functional requirements. Produces a structured specification for delivery planning. Used by the Architect Assistant during Phase 4.
---

# Automation & Custom Development Identifier

Use this skill to identify every automation, custom component, and integration required to bring
the Salesforce data model to life.

---

## Inputs (all required before starting)

1. **Functional requirements** — Confluence, `Functional Documentation` folder, page `Functional Requirements`
2. **Architect Assumptions (ADRs)** — Confluence, `Functional Documentation` folder, page `Architect Assumptions`
3. **Data model** — Confluence, `Data Model` folder, pages `Salesforce Data Model` and `Salesforce Data Model — JSON`

Do NOT start if any input is missing. Run Phase 2 first.

---

## Outputs

| Output | Confluence page | Folder |
|---|---|---|
| Automation specification | `Salesforce Automation & Development Specification` | Technical documents |

Follow the shared Confluence Write Procedure from the parent `SKILL.md`.

---

## Two-Phase Execution Protocol

Do NOT generate the full specification until the architect validates the proposal table in Phase A.

---

### Phase A — Proposal & Architect Validation (REQUIRED FIRST)

#### Step A1 — Scan requirements and ADRs for automation needs

| Question | Likely mechanism |
|---|---|
| Does this auto-change data when a record is saved? | Record-Triggered Flow or Apex Trigger |
| Does this require a guided user interaction? | Screen Flow or LWC |
| Does this run at a scheduled time without user input? | Scheduled Flow or Batch Apex |
| Does this validate data integrity before saving? | Validation Rule |
| Does this deduplicate records? | Duplicate + Matching Rule (or Apex) |
| Does this call an external system? | Apex Callout / Integration |
| Does logic exceed Flow governor limits? | Apex Trigger + Service Class |
| Does this require a custom UI? | LWC Component |
| Does this drive event-driven communication? | Platform Event |
| Does this process large volumes asynchronously? | Batch Apex |

#### Step A2 — Classify by category

- **CUSTOM** — Bespoke user-facing components: wizards, LWC, custom pages, Experience Cloud apps
- **AUTO** — Background behaviors: Record-Triggered Flows, Scheduled Flows, Apex Triggers, Validation Rules, Duplicate Rules, Scheduled/Batch Apex, Platform Events, integrations

| Category | Mechanism | Use when |
|---|---|---|
| CUSTOM | Screen Flow | Multi-step wizard; embedded in page or launched from button |
| CUSTOM | LWC Component | Custom UI on record/app pages; real-time data or complex interactivity |
| CUSTOM | Auto-launched Flow | Reusable logic called by another Flow, Apex, or REST API |
| AUTO | Record-Triggered Flow | Auto-execute on record save; linear or moderately branching logic |
| AUTO | Scheduled Flow | Fixed intervals; no user interaction |
| AUTO | Apex Trigger | Complex logic, cross-object DML in bulk, callouts, or Flow governor limit breaches |
| AUTO | Apex Service Class | Reusable business logic invoked from triggers, flows, APIs, or batch jobs |
| AUTO | Batch Apex | Async processing of large record sets |
| AUTO | Scheduled Apex | Time-based execution requiring Apex complexity |
| AUTO | Validation Rule | Simple field-level integrity check; no DML |
| AUTO | Duplicate / Matching Rule | Prevent duplicate records at insert/update |
| AUTO | Platform Event | Event-driven, fire-and-forget, cross-system |
| AUTO | Integration (Callout) | Outbound HTTP REST/SOAP call to external system |

#### Step A3 — Assign complexity

| Level | Criteria |
|---|---|
| **Low** | Single object, linear logic, ≤5 field operations, no external calls |
| **Medium** | Cross-object logic, conditional branching, bulk considerations, or minor integration |
| **High** | Complex multi-branch logic, external integrations, governor limit risk, Platform Events, or custom LWC with real-time data |

#### Step A4 — Present proposal tables and STOP

```
## Proposal — Custom Developments
| ID | Name | Mechanism | Complexity | Linked ADR/Requirement | Notes |
|---|---|---|---|---|---|

## Proposal — Automations
| ID | Name | Mechanism | Complexity | Linked ADR/Requirement | Notes |
|---|---|---|---|---|---|
```

Ask the architect (in the user's language) to review the proposal tables: confirm each row, request changes, remove items, or add new ones before the full specification is generated.

Wait for architect's response. Incorporate feedback before proceeding.

---

### Phase B — Full Specification (only after architect approval)

Generate one section per item, grouped: **Custom Developments** first, then **Automations**.

```markdown
# Salesforce Automation & Development Specification

## Context
| Key | Value |
|-----|-------|
| Project | ... |
| Source | ... |
| Generated On | ... |

---

## Section 1 — Custom Developments

### Summary
| ID | Name | Mechanism | Complexity | Linked ADR/Requirement |
|---|---|---|---|---|

### CUSTOM-[NNN] — [Name]
| Property | Value |
|----------|-------|
| Mechanism | ... |
| Entry Point | ... |
| Target Object(s) | ... |
| Complexity | ... |
| Linked Requirements | ... |

#### Functional Purpose
#### User Journey / Logic Summary
#### Input Data
#### Output / Side Effects
#### Notes & Open Questions

---

## Section 2 — Automations

### Summary
| ID | Name | Mechanism | Complexity | Linked ADR/Requirement |
|---|---|---|---|---|

### AUTO-[NNN] — [Name]
| Property | Value |
|----------|-------|
| Mechanism | ... |
| Trigger / Entry Point | ... |
| Target Object(s) | ... |
| Complexity | ... |
| Linked Requirements | ... |

#### Functional Purpose
#### Logic Summary
#### Input Data
#### Output / Side Effects
#### Notes & Open Questions

---

## Data Model Gaps
| Gap | Object | Field API Name | Type | Reason |
|---|---|---|---|---|
```

---

## Coverage Checklist

Before presenting Phase A tables, verify items for ALL applicable:

- [ ] Field auto-population rules
- [ ] Status transitions
- [ ] Assignment and routing logic
- [ ] Notification triggers (email, SMS, in-app)
- [ ] Deduplication logic
- [ ] Virtual meeting link generation
- [ ] Availability calculation and slot conflict detection
- [ ] Holiday / schedule enforcement
- [ ] Buffer time enforcement
- [ ] Integration callouts
- [ ] Scheduled jobs
- [ ] Custom UI interactions
- [ ] Validation rules

---

## Working Rules

- Phase A always comes first — never skip to full specification
- Describe WHAT needs to exist, not HOW to code it
- Do NOT assign story points — use Low/Medium/High complexity
- Prefer Flow over Apex unless Flow clearly cannot handle the requirement
- Always reference the ADR or requirement driving each item
- Flag missing data model fields explicitly in Data Model Gaps
- Do NOT duplicate entries from Phase 5 (Object & Fields Specification)
