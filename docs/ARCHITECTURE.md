# Aydın Media Studio — Architecture

## Design goals
A local-first, provider-neutral production system. Use open-source tools where practical; use hosted models only when quality, speed, or hardware constraints justify them. Skills are task contracts, not autonomous permissions.

## Canonical editorial layer
The skill `skills/aydin-media-narrative-identity/SKILL.md` is the canonical worldview and editorial-method reference. All production and enablement skills must consult it. It governs intellectual framing, topic priorities, and narrative principles; it does not override specialist evidence standards, safety controls, source attribution, or human approvals.

Its central orientation connects past, present, and future; examines national identity and historical memory, South Azerbaijan's national question, class and material conditions, constitutional-democratic inheritance, strategic autonomy, language as social/economic power, and nation-building capacity. The worldview is left-oriented in social/class analysis and national in its approach to identity and political rights. Claims about social composition, historical continuity, and structural conflict remain researchable propositions, not assumed facts.

## Two layers of agents
### Production layer
Research Agent, Fact Checker, Azerbaijani Writer, Script Writer, Aydin Voice Director, Pronunciation Engine, Podcast Producer, Video Editor Agent, Shorts & Reels Maker, Thumbnail Designer, YouTube SEO, Quality Controller, Social Media Manager, and Studio Orchestrator.

### Enablement layer
- Claude Skills Integrator packages and validates the canonical skill library for Claude-compatible use.
- Workflow Automation Engineer implements n8n workflows, retries, approvals, and observability.
- Local Tools & Runtime Engineer provisions and benchmarks the workstation toolchain.
- Aydin Voice Engine Engineer evaluates and integrates authorized speech engines for Voice B.
- Pilot Production Agent runs a bounded end-to-end production and measures actual quality, time, and cost.

## Production pipeline
1. Studio Orchestrator receives a brief and creates a project manifest.
2. Research Agent gathers primary and secondary sources.
3. Fact Checker audits claims and evidence.
4. Azerbaijani Writer normalizes language, spelling, terminology, and register.
5. Script Writer creates the approved narrative and production script.
6. Aydin Voice Director annotates delivery; Pronunciation Engine supplies approved pronunciations.
7. Podcast Producer generates and masters narration; human voice owner approves voice model and samples.
8. Video Editor Agent builds an edit decision list and invokes allowlisted FFmpeg commands.
9. Shorts & Reels Maker derives short-form edits from approved long-form masters.
10. Thumbnail Designer and YouTube SEO prepare platform assets and metadata.
11. Quality Controller runs editorial, factual, audio, video, accessibility, and rights checks.
12. Social Media Manager prepares platform-specific packages; publishing requires explicit human approval.

## Enablement sequence
1. Inventory hardware and validate the toolchain.
2. Validate the skill library for the target Claude environment.
3. Implement n8n automation with mock data and approval gates.
4. Benchmark voice engines using an approved sample and South Azerbaijani test corpus.
5. Run one pilot production; measure actual token/API/compute costs and human interventions.
6. Only then expand automation and production volume.

## Core contracts
- Every project has a unique project_id, brief, target audience, language/locale, format, deadline, rights notes, and approval state.
- Every artifact has an owner skill, version, status, source references, and output path.
- Claims use stable claim IDs and evidence records (URL/title/publisher/date/accessed date/excerpt or locator/reliability notes).
- Distinguish verified fact, attributed claim, interpretation, and unresolved question.
- Preserve South Azerbaijani preferences when requested. Do not silently convert Azerbaijani to Turkish or another dialect.
- Voice identity data and recordings are sensitive assets. Use only the user's own voice or voices with documented permission. Do not expose raw samples or credentials in logs.
- Never fabricate sources, quotes, analytics, platform results, tool execution, or test results.
- External publishing, messaging, account changes, and destructive file operations require explicit approval.
- Prefer deterministic local processing for trimming, muxing, loudness, subtitles, and batch exports.

## Suggested tool adapters
- Research: browser/search connector, scholarly catalogs, archive catalogues, local citation store.
- Local media: FFmpeg/ffprobe, Audacity, Kdenlive or DaVinci Resolve, Whisper/WhisperX where language support is validated.
- Speech: replaceable TTS/voice-cloning adapter; evaluate Azerbaijani output before production.
- Orchestration: n8n for workflows; Python CLI for deterministic jobs; optional MCP adapters.
- Storage: Git for skill specs and code; project media stored separately with backups and access control.

## Runtime safety
Use an allowlist for shell commands and filesystem roots. Never pass arbitrary user text directly to a shell. Validate paths, duration, codec, output format, and file existence. Keep secrets in environment/secret manager, not repository files. Require confirmation before overwrite, delete, publish, or paid API use.

## Project state
```yaml
project_id: string
status: intake | researching | scripting | voice | editing | review | approved | published | blocked
language: az
locale: azb-South-Azerbaijan
assets: []
claims: []
approvals:
  research: pending
  script: pending
  voice_sample: pending
  final_master: pending
  publishing: pending
```
