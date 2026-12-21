# Aydın Media Studio

A modular, local-first AI media production system for research, Azerbaijani-language writing, scripting, voice production, editing, publishing preparation, and quality assurance.

## Principles
- Prefer free, open-source, and locally executable tools where practical.
- Keep provider-specific integrations optional and replaceable.
- Separate language-model tokens from audio/video generation credits.
- Require evidence for factual claims and preserve source provenance.
- Use South Azerbaijani language conventions when the project specifies them; do not silently normalize to Turkish or Northern Azerbaijani.
- The Aydın voice profile is an authorized, user-owned voice identity. The selected target is **Voice B**: preserve the speaker's identity while improving delivery, pacing, articulation, and expressive control. Initial spoken language: Azerbaijani.
- Never publish, send, overwrite, or delete external content without explicit authorization.

## Repository map
- `skills/<skill-id>/SKILL.md`: agent/skill instructions, tools, contracts, workflow, and acceptance tests.
- `config/skills.yaml`: machine-readable skill registry and dependency graph.
- `docs/ARCHITECTURE.md`: system architecture and orchestration rules.
- `tests/ACCEPTANCE.md`: cross-skill acceptance scenarios.

## Getting started
Read `docs/ARCHITECTURE.md`, then `config/skills.yaml`, then the relevant skill's `SKILL.md`. Skills describe tool contracts; actual integrations must be configured in the runtime and must not be assumed to exist.

## Status
Initial specification package. Integrations, automated tests, and hardware-specific deployment profiles are not yet installed or validated.
