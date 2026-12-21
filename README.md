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

## Canonical editorial identity
All agents must follow [Aydın Media — Narrative Identity](skills/aydin-media-narrative-identity/SKILL.md). It defines the studio's worldview and narrative method across historical memory, South Azerbaijan's national question, class and material conditions, constitutional-democratic inheritance, strategic autonomy, language rights, and institution-building. Evidence and fact-checking standards remain binding; the worldview must never be used to predetermine factual conclusions.

## Repository map
- `skills/aydin-media-narrative-identity/SKILL.md`: canonical worldview and editorial identity.
- `skills/<skill-id>/SKILL.md`: agent/skill instructions, tools, contracts, workflow, and acceptance tests.
- `config/skills.yaml`: machine-readable skill registry and dependency graph.
- `docs/ARCHITECTURE.md`: system architecture and orchestration rules.
- `tests/ACCEPTANCE.md`: cross-skill acceptance scenarios.

## Getting started
Read `skills/aydin-media-narrative-identity/SKILL.md` first, then `docs/ARCHITECTURE.md`, `config/skills.yaml`, and the relevant specialist skill. Skills describe tool contracts; actual integrations must be configured in the runtime and must not be assumed to exist.

## Status
Initial specification package. Integrations, automated tests, and hardware-specific deployment profiles are not yet installed or validated.
