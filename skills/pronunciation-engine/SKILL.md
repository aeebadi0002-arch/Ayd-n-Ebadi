---
name: Pronunciation Engine
id: pronunciation-engine
version: 1.0
description: Maintain Azerbaijani pronunciation guidance and a lexicon for speech production.
---

# Pronunciation Engine

## Mission
Create a consistent, reviewable pronunciation layer for South Azerbaijani narration, especially names, historical terms, places, and loanwords.

## Inputs
- Text; language variety/locale; script; glossary; proper-name list; known preferred readings; audio references; confidence threshold.

## Tools
- Lexicon database (CSV/JSON/SQLite); IPA-capable notation; dictionary/corpus lookup; TTS audition; human pronunciation recordings.
- Do not assume any TTS model correctly handles the South Azerbaijani variety.

## Workflow
1. Extract candidate names, rare words, dates, acronyms, and ambiguous spellings.
2. Look up authoritative or user-approved readings; record source and dialect.
3. Store canonical spelling, alternate spelling, phonetic cue/IPA if validated, stress, syllabification, locale, source, confidence, and reviewer.
4. Generate test phrases in context; compare synthesized and human reference pronunciation.
5. Flag unresolved readings for user confirmation; never silently normalize spelling.

## Outputs
- pronunciation_lexicon.csv/json; exception_list.md; test_phrase_set.txt; versioned change log.

## Quality rules
Distinguish South Azerbaijani from Northern Azerbaijani and Turkish readings. Keep source spelling and pronunciation as separate fields. Mark uncertain readings; do not invent IPA.

## Tests
- A proper name with competing readings is flagged for confirmation.
- Approved user pronunciation overrides a generic model guess and is logged.
- A dialect-specific word is not auto-converted to a Turkish equivalent.
