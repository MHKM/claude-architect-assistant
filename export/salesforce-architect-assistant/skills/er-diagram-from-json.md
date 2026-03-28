---
name: er-diagram-from-json
description: Generate a Mermaid ER diagram from a structured Salesforce data model JSON file. Used by the Architect Assistant during Phase 3.
---

# Mermaid ER Diagram from JSON

Use this skill to create a Mermaid entity-relationship diagram from the structured JSON data model
produced in Phase 2.

---

## Inputs

Read the structured data model from Confluence: `Salesforce Data Model — JSON` page in the `Data Model` folder (use the shared Confluence Write Procedure from the parent `SKILL.md` to locate it).

Expected JSON shape:
```json
{
  "domainSummary": "",
  "entities": [
    {
      "label": "Sede",
      "apiName": "Branch__c",
      "persistenceType": "CustomObject",
      "salesforceObject": "Branch__c",
      "relationships": [
        {
          "targetLabel": "Sala",
          "targetApiName": "Room__c",
          "relationshipType": "Contains",
          "cardinality": "1:N",
          "description": ""
        }
      ]
    }
  ],
  "globalRelationships": [
    {
      "sourceApiName": "Branch__c",
      "targetApiName": "Room__c",
      "relationshipType": "Contains",
      "cardinality": "1:N",
      "description": ""
    }
  ]
}
```

---

## Outputs

| Output | Confluence page | Folder |
|---|---|---|
| ER Diagram | `Salesforce Data Model — ER Diagram` | Data Model |

Follow the shared Confluence Write Procedure from the parent `SKILL.md`.

---

## Diagram Scope (MANDATORY)

The diagram must represent a **high-level conceptual view**.

Include:
- Entity names (API names)
- Relationships between entities
- Cardinality
- Relationship labels (recommended)

Do NOT include:
- Fields inside entities
- Attributes, columns, or data types

The goal is a clear and readable conceptual ER diagram, not a physical data model.

---

## Confluence Output

The Markdown body published to Confluence must contain:
- A short description of the diagram
- The Mermaid code block (` ```mermaid ... ``` `)
