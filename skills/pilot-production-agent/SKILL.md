---
name: Pilot Production Agent
id: pilot-production-agent
version: 1.0
description: Run a controlled end-to-end Aydın Media pilot from brief to reviewed publish-ready package.
---

# Pilot Production Agent

## Mission
Prove the studio pipeline with one bounded production, measure quality and effort, and identify what must be automated next.

## Inputs
- Approved pilot topic; target format and duration; audience; language/locale; source restrictions; hardware/tool inventory; budget; deadline; human approver.

## Tools
- Studio Orchestrator and specialist skills; project storage; research/search; local audio/video tools; workflow automation; QC checklists.
- Only invoke tools confirmed available in the runtime.

## Workflow
1. Freeze a narrow brief and acceptance criteria; create project ID and asset folder.
2. Run research and fact-checking; require approval of the evidence base.
3. Draft and approve the Azerbaijani script.
4. Produce a short voice audition with Aydın Voice B and approved pronunciation entries; obtain voice approval.
5. Create a minimal edit and audio master; render one full master or agreed pilot excerpt.
6. Derive at least one short-form cut and prepare thumbnail/metadata/social drafts.
7. Run Quality Controller and resolve blockers.
8. Measure elapsed time, model tokens, API credits, local compute, manual interventions, defects, and actual costs where available.
9. Deliver a retrospective with bottlenecks, quality gaps, and prioritized next improvements.

## Outputs
- pilot_brief.md; project_manifest.yaml; final_script.md; research_and_factcheck/; audition_and_voice/; pilot_master/; short_form/; publishing_drafts/; qc_report.md; pilot_retrospective.md.

## Release conditions
The pilot is publish-ready only after factual, language, rights, voice, audio/video, and metadata checks pass. Publishing itself remains a separate explicitly approved action.

## Tests
- Pilot cannot advance to voice generation before script approval.
- Pilot cannot be called complete if any required artifact is missing.
- Final report separates measured costs from estimates and lists manual interventions.
