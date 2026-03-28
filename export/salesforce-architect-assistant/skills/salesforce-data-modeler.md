---
name: salesforce-data-modeler
description: Protocol for mapping functional entities to Salesforce objects, defining relationships and cardinality, and generating both human-readable and structured JSON output. Used by the Architect Assistant during Phase 2.
---

# Salesforce Data Modeler

Use this skill to transform functional requirements and architect assumptions into a logical
Salesforce data model. The output feeds Phase 3 (ER diagram), Phase 4 (automation identification),
and Phase 5 (field specification).

---

## Inputs (all required before starting)

1. **Functional requirements** — Confluence, `Functional Documentation` folder, page `Functional Requirements`
2. **Architect Assumptions (ADRs)** — Confluence, `Functional Documentation` folder, page `Architect Assumptions`

Do NOT start modeling until both inputs are available.

---

## Outputs

| Output | Confluence page | Folder |
|---|---|---|
| Human-readable model | `Salesforce Data Model` | Data Model |
| Structured model | `Salesforce Data Model — JSON` | Data Model |

Follow the shared Confluence Write Procedure from the parent `SKILL.md`.

---

## Source Priority Rules

1. Confirmed business decisions in Architect Assumptions
2. Explicit architect assumptions in Architect Assumptions
3. Explicit requirements in the functional requirements document
4. Implicit interpretations derived from requirements

If conflict exists between requirements and assumptions, prefer assumptions. Record conflict in entity `Notes`.

---

## Naming Conventions (MANDATORY)

### Label
- Written in **Spanish**
- Business-friendly and readable

### API Name
- Written in **English**
- **PascalCase** — no underscores between words
- No prepositions in the name
- Custom objects and fields end with `__c`

| Spanish label | API Name |
|---|---|
| Sede | Branch__c |
| Sala | Room__c |
| Cita | Appointment__c |
| Tipo de Reunión | MeetingType__c |
| Slot de Tiempo | TimeSlot__c |

---

## Persistence Type Classification

| Type | Use when |
|---|---|
| `StandardObject` | Salesforce already provides a suitable object (Account, Contact, Event, User…) |
| `CustomObject` | Domain entity requiring persistence, not covered by a standard object |
| `JunctionObject` | Many-to-many relationship, assignment history, or temporal linking structure |
| `Configuration` | Configurable parameters with no runtime relationships (Custom Metadata Types) |
| `NonPersistent` | Calculated, transient, or derived concept — exists only at runtime |

---

## Modeling Rules

- Prefer standard Salesforce objects when they reasonably fit
- Use custom objects only when necessary — justify the creation
- Explicitly mark non-persistent entities
- If multiple modeling options exist, compare briefly and recommend one
- Do NOT propose Flows, Apex, integrations, or UI — those belong to Phase 4
- Treat confirmed ADR decisions as constraints, not suggestions

---

## Markdown Output Format (MANDATORY)

```markdown
# Domain Summary

# Input Sources Used
- Functional Requirements:
- Architect Assumptions:

# Identified Functional Entities

# Proposed Salesforce Data Model

## [Label in Spanish]
- **API Name:**
- **Persistence Type:**
- **Proposed Salesforce Object:**
- **Justification:**
- **Relationships:**
  - [relationship]
- **Cardinality:**
  - [cardinality]
- **Relevant Functional Constraints:**
  - [rule]
- **Notes:**

# Global Relationships and Cardinality

# Modeling Decisions Applied from Architect Assumptions
```

Rules:
- Must not include unresolved ambiguity sections
- Must not include pending business decision sections
- Must not include a separate business rules section
- Must reflect both sources merged and resolved

---

## JSON Output Format (MANDATORY)

```json
{
  "domainSummary": "",
  "inputSources": {
    "functionalRequirements": "",
    "architectAssumptions": ""
  },
  "entities": [
    {
      "label": "",
      "apiName": "",
      "persistenceType": "",
      "salesforceObject": "",
      "justification": "",
      "relationships": [
        {
          "targetLabel": "",
          "targetApiName": "",
          "relationshipType": "",
          "cardinality": "",
          "description": ""
        }
      ],
      "functionalConstraints": [""],
      "notes": ""
    }
  ],
  "globalRelationships": [
    {
      "sourceLabel": "",
      "sourceApiName": "",
      "targetLabel": "",
      "targetApiName": "",
      "relationshipType": "",
      "cardinality": "",
      "description": ""
    }
  ],
  "modelingDecisionsApplied": [""]
}
```

The Markdown output and JSON output must be fully aligned — same entities, same relationships, same decisions.
