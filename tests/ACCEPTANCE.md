# Acceptance tests

These are test specifications. They have not been executed merely by adding this document.

## Narrative identity integration
- The narrative identity skill exists at the registry path and is referenced by all production skills in the dependency graph.
- A research task examines history, national identity, class, geography, institutions, and material conditions where relevant without assuming conclusions.
- A script distinguishes Aydın Media's editorial worldview from factual findings and does not force evidence to support a preferred political position.
- A selected third-party text is not falsely attributed to Aydın Media's author; editorial endorsement or reference status is labelled when needed.
- A claim about movement class composition or historical continuity is treated as a researchable proposition and sourced.

## Research and fact checking
- Given a disputed historical claim, Research Agent returns at least two independent sources where available, identifies primary sources, and records publication/access dates.
- Fact Checker flags unsupported claims, quote mismatches, chronology conflicts, and source dependence; it never labels an inference as a verified fact.

## Azerbaijani language
- Azerbaijani Writer preserves requested South Azerbaijani vocabulary and orthography and flags uncertain forms rather than silently replacing them with Turkish forms.
- Pronunciation Engine returns a pronunciation entry with source spelling, locale, phonetic guidance, stress, confidence, and human-review flag for proper names.

## Script and voice
- Script Writer produces a timed script with narration, visual cues, sound cues, and claim IDs linked to the fact-check ledger.
- Aydin Voice Director preserves the authorized Aydin Voice B identity and returns delivery annotations without changing approved wording.
- Podcast Producer checks source audio, clipping, silence, loudness, sample rate, channel layout, and export integrity; reports actual measured values.
- Aydin Voice Engine Engineer records engine/model version, license, hardware, cost, latency, and dialect-specific listening scores.

## Editing and repurposing
- Video Editor Agent produces a non-destructive edit decision list and a dry-run FFmpeg command plan before execution.
- Shorts & Reels Maker creates standalone cuts with context, captions, safe framing, and no misleading edits.

## Packaging and quality
- Thumbnail Designer returns a brief and asset checklist; all text is checked for spelling and mobile legibility.
- YouTube SEO returns accurate metadata without keyword stuffing or unsupported promises.
- Quality Controller blocks release on critical factual, rights, language, audio, or render defects.
- Social Media Manager prepares drafts only; publishing actions remain approval-gated.
- Studio Orchestrator records status, dependencies, artifacts, approvals, and failures.

## Enablement and pilot
- Claude Skills Integrator validates every registry path and reports Claude-environment compatibility without claiming installation.
- Workflow Automation Engineer proves webhook idempotency, retry behavior, failure handling, and approval gates using mock data.
- Local Tools & Runtime Engineer captures hardware/tool versions and verifies a sample local media workflow.
- Pilot Production Agent produces a complete artifact index and separates measured costs from estimates.
- No pilot is marked complete if required outputs or approvals are missing.

## Regression fixtures
Maintain anonymized fixtures for: archival quotation, contested date, Azerbaijani proper name, mixed Persian/Azerbaijani text, 16:9 master, 9:16 crop, noisy narration, and missing media file.
