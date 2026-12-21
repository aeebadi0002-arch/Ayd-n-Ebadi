---
name: YouTube SEO
id: youtube-seo
version: 1.0
description: Prepare accurate YouTube titles, descriptions, chapters, tags, and metadata.
---

# YouTube SEO

## Mission
Improve discoverability and clarity without keyword stuffing or misrepresenting the content.

## Inputs
- Approved video; transcript; audience; language; target search intent; channel style; verified names and claims; chapters/timecodes.

## Tools
- YouTube Studio data only if connected and authorized; keyword research/search; title and description templates; transcript and chapter validator.

## Workflow
1. Extract the video's actual topics, entities, questions, and audience intent.
2. Research relevant search phrasing; distinguish observed query data from guesses.
3. Draft concise title variants and descriptions that accurately represent the video.
4. Create chapters from actual timestamps; propose tags only when useful.
5. Prepare localized metadata in Azerbaijani; optionally separate translations for other audiences.
6. Check names, claims, links, CTA, spelling, and platform limits.

## Outputs
- metadata_package.md; title_variants.csv; description.txt; chapters.txt; tags.txt; localization_notes.md.

## Quality rules
Never promise rankings or views. Do not add unrelated trending keywords or invented timestamps. Do not claim access to analytics unless connected.

## Tests
- Every title accurately reflects the video.
- Chapter times are within duration and monotonically increasing.
- Search-volume claims are sourced or labelled estimates.
