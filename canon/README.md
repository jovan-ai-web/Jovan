# J.NEO.MEO Canon Lock v1.0

Status: FOUNDATION DRAFT — Director QC required
Repository branch: feature/jneo-meo-canon-lock-v1
Parent system: J.MUSE Mode Kreatif
Authority: JOVAN SAVE archives approved records; Director approves canon changes.

## Single Source of Truth

This directory is the authoritative home for approved story facts in J.NEO.MEO — Soll City Chronicles. Existing exports, website JSON, prompt packs, chapter files, and Reader manifests are derived outputs. They must never become competing canon sources.

## Record lifecycle

- DRAFT: proposal only; may not be treated as story fact in production.
- LOCKED: explicitly approved by the Director; eligible for chapter production.
- DEPRECATED: superseded record retained for audit; never use as active canon.

AI tools may propose changes but may not promote records to LOCKED, rewrite approved canon, or silently retcon facts.

## Production boundaries

- AI Showrunner creates scripts, storyboards, visual assets, and chapter production packages.
- Canon validation checks references and continuity before production advances.
- J.MUSE Reader consumes approved chapter data for catalog, reading, and publishing exports only. It cannot author or alter canon.
- JOVAN SAVE records approved lock state, archive references, and changelog history.
- 8n is an orchestration layer and public-facing Supabase gateway only. It must not directly write locked canon tables or bypass validated RPCs.

## Required gates

1. Every character, location, artifact, and event reference uses a registered stable ID.
2. New facts enter as DRAFT proposals.
3. Canon changes require Director approval and a changelog entry.
4. A chapter with any validator FAIL is blocked.
5. Prompt packs are generated from locked visual records; manually duplicated character descriptions are prohibited.
6. Reader exports are generated from approved chapter data and cannot feed facts back into canon.

## Existing data migration warning

data/code-c-neon-district.json is a legacy project data snapshot. It is not authoritative for Canon Lock v1.0 until each field is reconciled against approved records. Do not overwrite, delete, or silently import it. Record discrepancies in a migration report first.

## Versioning

Canon schema: 1.0.0
Change policy: additive changes require changelog; breaking schema changes require a new major version and Director approval.
