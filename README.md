# Salesforce Architect Assistant

Repositorio del agente **Architect Assistant** — guía el ciclo completo de un proyecto Salesforce desde la clarificación de requisitos funcionales hasta la creación de tareas en Jira.

## Pipeline

| Fase | Nombre | Output principal |
|---|---|---|
| 1 | Functional Clarification | Analysis Notes + Architect Assumptions (ADRs) |
| 2 | Salesforce Data Model | data-model.md + data-model.json |
| 3 | ER Diagram | Mermaid ER diagram |
| 4 | Automation & Custom Development | automation-spec.md |
| 5 | Object & Fields Specification | salesforce_fields_description.md |
| 6 | Jira Implementation Tasks | Jira issues (proyecto AAP) |

## Estructura

```
.
├── CLAUDE.md                         ← instrucciones para Claude Code
├── README.md
├── input/                            ← documentos de entrada (requisitos, ADRs)
├── output/                           ← outputs generados por el agente
└── .claude/
    └── skills/
        └── architect-agent/
            ├── SKILL.md              ← orquestador principal
            └── skills/
                ├── adr-format/
                ├── functional-clarifier/
                ├── salesforce-data-modeler/
                ├── er-diagram-from-json/
                ├── automation-identifier/
                ├── list-objects-and-fields/
                └── data-model-to-jira-task/
```

## Uso en Claude Code

```bash
# Clonar el repo y abrir con Claude Code
git clone <repo-url>
cd salesforce-architect-repo
claude .
```

Luego en el chat de Claude Code:
```
Act as Architect Assistant. Requirements: <URL de Confluence o ruta local>
```

## Uso en Claude.ai

1. Exportar: comprimir `.claude/skills/architect-agent/` como zip
2. Subir el zip a Claude.ai como skill personalizada
3. Usar directamente en el chat

## Atlassian

- **Confluence space:** `AAP`
- **Jira project:** `AAP`
- Configuración completa en `.claude/skills/architect-agent/SKILL.md`
