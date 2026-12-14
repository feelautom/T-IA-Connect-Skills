---
name: tia-op-project-languages
description: Manage project languages and translate project texts. Use before translating. Déclencheurs : langues du projet, traduire les textes, export des textes.
---

# Project languages and texts

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- get_project_languages: project languages and editing language.

## Procedure

1. set_project_languages to add languages.
2. export_project_texts, translate, import_project_texts.

## Siemens rules and pitfalls

- Texts typed in the project are created in the editing language, not in the interface language: set it before typing.
- Keep identifiers and placeholders unchanged in translations.

## Verify

- Export again and check no text of the new language is empty.

## Source

TIA Portal information system (help), topics: Project text basics; Exporting project texts; Working with multiple languages.
