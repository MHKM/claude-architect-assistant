# Claude Code Instructions

This repository contains the Salesforce Architect Assistant agent and all its skills.

## Agent entry point

The main agent is defined in `.claude/skills/architect-agent/SKILL.md`.

When the user asks for architecture work, reads this file first and follows its pipeline.

---

## Skills location

All skills live under `.claude/skills/architect-agent/skills/`:

| Skill | Phase | File |
|---|---|---|
| `adr-format` | Support | `.claude/skills/architect-agent/skills/adr-format/SKILL.md` |
| `functional-clarifier` | Phase 1 | `.claude/skills/architect-agent/skills/functional-clarifier/SKILL.md` |
| `salesforce-data-modeler` | Phase 2 | `.claude/skills/architect-agent/skills/salesforce-data-modeler/SKILL.md` |
| `er-diagram-from-json` | Phase 3 | `.claude/skills/architect-agent/skills/er-diagram-from-json/SKILL.md` |
| `automation-identifier` | Phase 4 | `.claude/skills/architect-agent/skills/automation-identifier/SKILL.md` |
| `list-objects-and-fields` | Phase 5 | `.claude/skills/architect-agent/skills/list-objects-and-fields/SKILL.md` |
| `data-model-to-jira-task` | Phase 6 | `.claude/skills/architect-agent/skills/data-model-to-jira-task/SKILL.md` |

---

## How to invoke the agent

```
# Run full pipeline from Phase 1
> Act as Architect Assistant. Requirements: <Confluence URL or local path>

# Run a specific phase
> Run phase 4 on the current project

# Edit a skill
> Update the automation-identifier skill to also identify Experience Cloud components
```

---

## Input / Output conventions

| Path | Purpose |
|---|---|
| `/input/functional-requirements.md` | Functional requirements (local fallback) |
| `/input/architect-assumptions.md` | ADRs output from Phase 1 |
| `/output/data-model.md` | Human-readable data model (Phase 2) |
| `/output/data-model.json` | Structured data model (Phase 2) |
| `/output/data-model-mermaid.mmd` | Mermaid ER diagram (Phase 3) |
| `/output/automation-spec.md` | Automation specification (Phase 4) |
| `/output/salesforce_fields_description.md` | Object & fields spec (Phase 5) |

---

## Editing skills

Claude Code can read, edit, and create skill files directly. After editing:

1. Test the skill by running its phase
2. Commit the changes to the repo
3. Export to Claude.ai by zipping `.claude/skills/architect-agent/` and uploading manually

---

## Atlassian configuration

cloudId, spaceId, project key and Confluence folder structure are defined in
`.claude/skills/architect-agent/SKILL.md` under the **Atlassian Configuration** section.
