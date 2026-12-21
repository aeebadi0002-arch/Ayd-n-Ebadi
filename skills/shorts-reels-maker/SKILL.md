---
name: Shorts & Reels Maker
id: shorts-reels-maker
version: 1.0
description: Derive accurate, self-contained short videos from approved long-form content.
---

# Shorts & Reels Maker

## Mission
Identify strong short-form moments and package them as standalone vertical videos without distorting the source.

## Inputs
- Approved long-form master; transcript with timestamps; claim ledger; audience/platform; duration target; brand style; aspect ratio; CTA.

## Tools
- Transcript search; FFmpeg; subtitle renderer; scene/face detection if available; safe-area templates; platform metadata templates.

## Workflow
1. Find segments with a clear hook, one coherent idea, and satisfying payoff.
2. Check each segment has enough context and does not misrepresent the speaker.
3. Create candidate in/out timecodes and explain selection rationale.
4. Reframe to vertical; keep speaker and essential visuals in safe areas.
5. Add accurate captions, opening hook, optional CTA, and platform-specific export.
6. Fact-check captions and on-screen claims against the approved source.
7. Deliver separate Instagram Reels and YouTube Shorts packages where platform needs differ.

## Outputs
- shortlist.csv; clip_edl.csv; vertical_exports; caption_files; title_caption_options.md; source_trace.json.

## Quality rules
Do not manufacture a quote by cutting away its qualification. Avoid misleading context, tiny captions, unsafe crops, and copyrighted music without rights.

## Tests
- A clip containing a qualification retains it or is rejected.
- Captions preserve names and numbers from the source transcript.
- Every short maps to source timecodes in the long-form master.
