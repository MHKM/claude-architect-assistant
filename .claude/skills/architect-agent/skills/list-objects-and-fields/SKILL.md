---
name: list-objects-and-fields
description: Generates a Salesforce-ready configuration specification from functional documentation and data models. Produces a visual Markdown document organized by entity with tables describing objects, fields, relationships, and global picklists. Used by the Architect Assistant during Phase 5.
---

# Salesforce Object and Fields Specification

Transform functional requirements and logical data models into a Salesforce configuration
specification detailed enough that another agent could generate Salesforce metadata without
re-reading the original documentation.

---

## Inputs (all required before starting)

1. **Data model** — Confluence, `Data Model` folder, pages `Salesforce Data Model` and `Salesforce Data Model — JSON` (Phase 2)
2. **Architect Assumptions** — Confluence, `Functional Documentation` folder, page `Architect Assumptions` (Phase 1)

---

## Outputs

| Output | Confluence page | Folder |
|---|---|---|
| Full specification | `Salesforce Object & Fields Specification` | Data Model |

Rules:
- Always generate the full document — overwrite if present
- Do not split into multiple files

Follow the shared Confluence Write Procedure from the parent `SKILL.md`.

---

## Output Format

```markdown
# Salesforce Object and Fields Specification

## Context
| Key | Value |
|-----|-------|
| Project | ... |
| Source | ... |
| Generated On | ... |

## Conventions
| Element | Value |
|---------|-------|
| Object Suffix | __c |
| API Language | English |
| Functional Description Language | Spanish |
| Naming Style | PascalCase |
| Prefix | <if applicable> |

---

# Global Value Sets

## <GVS Label>
| Property | Value |
|----------|-------|
| API Name | ... |
| Description | ... |

### Values
| API Value | Label | Description |
|-----------|-------|-------------|

---

# Entities

## Entity: <Label>

### 1. General Information
| Property | Value |
|----------|-------|
| Label | ... |
| Plural Label | ... |
| API Name | ... |
| Description | ... |

### 2. Object Configuration
| Property | Value |
|----------|-------|
| Deployment Status | ... |
| Sharing Model | ... |
| Allow Reports | ... |
| Allow Activities | ... |
| Track Field History | ... |

#### Name Field
| Property | Value |
|----------|-------|
| Label | ... |
| Type | Text / AutoNumber |
| Description | ... |

### 3. Fields
| Label | API Name | Type | Description | Values |
|-------|----------|------|-------------|--------|

### 4. Relationships
| Field | Type | Target Object | Description |
|-------|------|---------------|-------------|

### 5. Notes & Constraints
- ...
```

---

## Field type rules — use ONLY real Salesforce types

| ✅ Use | ❌ Do NOT use |
|---|---|
| Text(80), Long Text Area(32768) | text |
| Number(16,2), Currency(16,2), Percent(3,2) | number |
| Checkbox, Date, DateTime | relation |
| Picklist, Multi-Select Picklist | |
| Lookup → Account, Master-Detail → Order__c | |
| Formula(Text), AutoNumber | |

---

## Picklist rules

- **Local picklist**: values MUST be defined in the Values column (e.g. `Fixed → Descuento fijo; Percentage → Descuento porcentual`)
- **Global picklist**: Values column must reference `Global Value Set: <API_NAME>` — and that set must exist in the Global Value Sets section
- No picklist may exist without values OR a global value set reference

---

## Object configuration defaults (if not specified)

| Property | Default |
|---|---|
| Deployment Status | Deployed |
| Sharing Model | ReadWrite |
| Allow Reports | true |
| Allow Activities | false |
| Track Field History | true |

---

## Description rules

Avoid generic labels. Prefer functional descriptions:
- ❌ "Fecha" → ✅ "Fecha a partir de la cual la promoción está activa"
- ❌ "Nombre" → ✅ "Nombre visible para usuarios de negocio"
- ❌ "Tipo" → ✅ "Indica el tipo de descuento aplicado"

---

## Completeness & quality rules

- Every field must have: Label, API Name, Type, Description, Values (if picklist)
- Every relationship must appear in both Fields table and Relationships table
- No field without description; no picklist without values; no generic types
- Before finishing: verify all entities complete, all picklists defined, no duplicates, relationships consistent

---

## Final objective

Output must allow generating `CustomObject`, `CustomField`, and `GlobalValueSet` metadata
without needing the original documentation.
