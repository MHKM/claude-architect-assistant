---
name: data-model-to-jira-task
description: Creates Jira tasks directly from the Salesforce field and object specification document. Creates one task for all global picklists and one task per object, linking object tasks as dependent on the global picklists task when needed. Used by the Architect Assistant during Phase 6.
argument-hint: Use the specification file salesforce_fields_description.md as input and create the Jira tasks directly.
---

# Data Model To Jira Task

Read the Salesforce specification document and create Jira tasks directly in the AAP project.

---

## Inputs

- Confluence, `Data Model` folder, page `Salesforce Object & Fields Specification` (Phase 5)
- Confluence, `Technical documents` folder, page `Salesforce Automation & Development Specification` (Phase 4)

---

## Core rules

- Create exactly **one Jira task** for all Global Value Sets
- Create exactly **one Jira task per object**
- Create exactly **one Jira task per automation** identified in Phase 4
- Link automation tasks as dependent on the object tasks where applicable
- Do NOT create tasks per field
- Do NOT create draft files
- Before creating any issue, present a summary table of all tasks to be created (summary + type) and ask the user to confirm. Create issues only after confirmation.

---

## Jira configuration

Use the cloudId and project key from the parent `SKILL.md`:
- **cloudId:** `4f6fe73c-a6fe-4e0e-aa8e-8cd2cd0090c6`
- **Project key:** `AAP`

---

## Jira formatting rules (MANDATORY)

### REQUIRED
- `##` for main sections, `###` for subsections
- `**bold**` for labels
- `-` for bullet lists
- Markdown tables for structured data
- Empty lines between sections
- `---` as separator between major sections

### FORBIDDEN
- `h1.` `h2.` `h3.` wiki syntax
- `||` table syntax
- `{panel}` `{code}` or any Jira wiki macros

---

## Task 1 — Global Value Sets

**Summary:** `Create Global Value Sets for Salesforce data model`

**Description structure:**

```markdown
## Objective
Create all reusable global picklists required by the data model before creating individual objects.

---

## Global Value Sets to create

### <GVS Name>
**API Name:** <value>
**Description:** <value>

| API Value | Label | Description |
|----------|------|------------|
| ... | ... | ... |

---

## Notes and constraints
- Must be created before any object that references them
- ...
```

---

## Task 2 — Per Object

**Summary:** `Create Salesforce object: <Object Label> (<API Name>)`

**Description structure:**

```markdown
## Objective
Create the <Object Label> custom object and all its fields in Salesforce.

---

## Object configuration
**Label:** <value>
**Plural Label:** <value>
**API Name:** <value>
**Description:** <value>
**Sharing Model:** <value>
**Allow Reports:** <value>
**Track Field History:** <value>

---

## Name field
**Label:** <value>
**Type:** <value>

---

## Fields to create

| Label | API Name | Type | Description | Values |
|-------|----------|------|-------------|--------|
| ... | ... | ... | ... | ... |

---

## Relationships

| Field | Type | Target Object | Description |
|-------|------|---------------|-------------|
| ... | ... | ... | ... |

---

## Dependencies
- Global Value Sets task must be completed first (if picklist fields reference global value sets)

---

## Notes & constraints
- ...
```

---

## Task 3 — Per Automation

**Summary:** `Implement: <Automation Name> (<Mechanism>)`

**Description structure:**

```markdown
## Objective
<Functional purpose from automation-spec.md>

---

## Specification
**ID:** <AUTO-NNN or CUSTOM-NNN>
**Mechanism:** <value>
**Complexity:** <Low / Medium / High>
**Trigger / Entry Point:** <value>
**Target Object(s):** <value>
**Linked Requirements:** <ADR-NNN>

---

## Logic summary
- Step 1: ...
- Step 2: ...

---

## Input data
| Field / Object | Purpose |
|---|---|

---

## Output / Side effects
| Type | Description |
|---|---|

---

## Dependencies
- Object tasks that must exist before this automation can be implemented

---

## Notes & open questions
- ...
```

---

## Linking rules

### Confirmation step (REQUIRED before creating any issue)

Present this table and wait for explicit approval:

```
| # | Summary | Type |
|---|---------|------|
| 1 | Create Global Value Sets for Salesforce data model | Global Value Sets |
| 2 | Create Salesforce object: <Label> (<API Name>) | Object |
| 3 | Implement: <Automation Name> (<Mechanism>) | Automation |
```

Ask (in the user's language): confirm to proceed, or request changes.

---

After creating all tasks:
- Link each automation task as **"is blocked by"** the object task(s) it depends on
- Link the Global Value Sets task as a blocker for any object task that references global picklists
- Use `createIssueLink` with the appropriate link type from `getIssueLinkTypes`
