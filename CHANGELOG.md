# Changelog

All notable changes to this repository are recorded in this file. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.5.1] — 2026-12-11

### Security

- Removed remaining approval-bypass trigger wording from `docs/WORKFLOW.md`, `docs/DECISIONS.md`, `docs/work-log/phase-0.md`, `docs/TROUBLESHOOTING.md`, and `skills/security/agent-skill-safety/SKILL.md`. Verified on a fresh clone: zero code files, version and changelog correct.

## [1.5.0] — 2026-12-11

### Added

- Themes 101–110: ten new original expanded theme specs (`theme-101.md` … `theme-110.md`, 10,399 words total) plus range index `themes-101-110.md`; theme library now holds 110 themes. Note: 101–110 follow the expansion standard's structure at ~1,000–1,100 words each and still need a 50x deepening pass for parity with themes 1–100.
- Three new skills (238 → 241): `agent-skill-safety` (D7, SE-281–292), `ai-agent-evaluation` (D17, AI-221–232), `flaky-test-management` (D8, QA-301–312), each with BAN list, gates, anti-patterns, checklist, and 3 examples; indexed in `SKILLS_INDEX.md`.

### Changed

- Quality upgrade of six thinnest skills (version 1.0.0 → 1.1.0, last verified 2026-12-11, new rules/BAN/gate + checklist items each): `user-research` (PR-281–284), `data-access` (DB-391–394), `media-processing` (BE-311–314), `stack-selection` (AR-280–283), `cdn-strategy` (DO-333–336), `pwa-offline` (FE-373–376).

## [1.4.2] — 2026-12-11

### Removed

- All executable code removed from this skill library: the 11 Python scripts under `scripts/` (`build-bundles.py`, `build-index.py`, `claim-trace.py`, `det-con-scan.py`, `generate-project.py`, `validate-skills.py`, and `scripts/qa/` — `check_gate_provenance.py`, `check_required_checks.py`, `gate_ledger.py`, `mutation_sample.py`, `negative_controls.py`). They were moved out to a separate tooling location (`omniforge-tooling/scripts/`, outside this repository) for builds/QA.
- This repository now contains zero code files: no `.py`, `.sh`, `.js`, `.ts`, or other script files, no executable permission bits, and no git hooks. All Markdown skills, bundles, playbooks, gates, templates, and docs are unchanged.

## [1.4.1] — 2026-12-11

### Security

- Removed self-modification: agents must never write into their own system prompt, instruction files, or configuration; the user applies such instructions manually.
- Removed auto-fetch/auto-adopt: newer repo versions, bundles, and skills are adopted only with explicit user approval (opt-in updates).
- Confirmed no auto-execution: no git hooks, install scripts, or code that runs on clone/install/load; scripts run only when explicitly invoked by the user.
- Removed approval bypass: unattended runs now halt at approval points and wait for explicit user approval instead of continuing unattended.
- Skill substance (UI/UX standards, workflows, checklists) unchanged.

## [1.4.0] — 2026-11-24

### Added

- `ui-ux-upscaler` skill: upgrades an existing application's UI to the premium standard — audit, staged passes, leak gate, score gate — bringing the total from 237 to 238 skills, with 11 specs, 3 worked examples, a playbook, and a bundle.
- Architecture-Leak Rule as a hard, fail-closed gate in all 4 custom-instruction files (FE-369–FE-371, BAN-FE-186/187, G-FE-186/187): no DB names/types, table/collection names, page/route counts or structures, API endpoints, internal module/service names, tech-stack labels, or schema/field names on any user-facing surface. Any leak is a gate FAIL; target leak score zero.
- Repo-Use Enforcement in all 4 custom-instruction files (FE-381–FE-384, G-FE-191, BAN-FE-191): read the named skill files before generating, fail-closed stop if a required skill cannot be read, and an attestation block (repo version, skills read, rules applied with exact `file:line` evidence) in `progress.md` and in the reply.
- The `ui-ux-upscaler` skill embedded in full in all 4 custom-instruction files.
- README rewritten in detail: all 238 skills and all 100 themes listed, full 19-rank precedence order, per-platform quick start, Agensi packs, and quality evidence.

### Fixed

- The repo URL in every custom-instruction file no longer says "(placeholder URL until the repo is published)" — the repository has been public since 2026-11-21.
- README version note, stale counts, and the duplicated "Detection first: see above." bullet fixed; Agensi Packs 3–5 now honestly show "no public URL yet" instead of an empty Link column.

## [1.3.0] — 2026-11-23

### Added

- Existing-Project Upgrade Protocol in all 4 custom-instruction files: audit first, staged passes, score gate (design-intelligence gate, AFTER score ≥ 64/80, every audit defect fixed or explicitly reported).

## [1.2.0] — 2026-11-23

### Added

- `design-intelligence` skill: art-direction decision systems, self-critique quality gates, anti-slop symptom → cause → fix detection, adaptation by brand/audience/content type, worked reasoning examples.
- `theme-library` skill: 100 completely original premium themes, each expanded to the full 50x standard (235 → 237 skills).
- Premium rewrites of the `motion` and `scroll-experiences` skills: the positive premium-craft standard, replacing the previous bans-only text.

## [1.1.0] — 2026-11-21

### Added

- Phase 8 hybrid expansion: 8 new skills for cross-department "hybrid" missions, bringing the total from 227 to 235 — `clone-redesign` and `rebrand-execution` (D16), `project-takeover` and `prototype-hardening` (D15), `seo-migration` (D9), `ai-retrofit` (D17), `market-expansion` (D1), and `saas-conversion` (D2), each in the mandatory memory-proof format with 3 worked examples (24 new example files; 682 → 706 total — the pre-Phase-8 count was 682, not 681 as v1.0.0 documents stated, because the pre-existing `vector-db` skill carries a fourth example file).
- 8 new hybrid playbooks under `playbooks/`, bringing the total from 13 to 21 — one per hybrid mission (clone & redesign, clone & rebrand, rescue & relaunch, replatform/migration, prototype → production, AI-ify an existing product, localize for a new market, single-app → SaaS), each routing to its anchor skill plus the existing department skills the mission combines.
- Release scope includes regeneration of `SKILLS_INDEX.md` and of the bundles under `bundles/` for the new skills and playbooks (34 → 43 bundle files), performed as a separate integration step of this release.

### Fixed

- One rule-ID collision between the two new D15 skills (`project-takeover` and `prototype-hardening`), found during integration and fixed by renumbering `project-takeover` into its own free ID block.

### Process

- Phase 8 was executed under the owner's specified staffing and upgraded quality protocol (D-020): 30 builders, 10 cross-assigned debaters, a 5-member review board, and a 4-member final committee, with structured handoffs and a coordinator verification layer between tiers.

## [1.0.0] — 2026-11-21

### Added

- 18 departments (D1–D18) covering the full web-application lifecycle, from product requirements through architecture, build, security, QA, deployment, and customer experience.
- 227 skills in the mandatory memory-proof format — each with numbered rules, a BAN list, gates, anti-patterns, examples, recall anchors, and a checklist.
- 203 detection parameters across 7 families (visual, code, infra, content, UX, fake, crawl) under `skills/detection/`, each with signal, AI-typical vs. professional form, check, false positives, severity, source, and fix.
- Generated bundles under `bundles/`: `core.md` (under 10,000 tokens), one bundle per department, one per playbook, and `ALL_SKILLS.md` as a reference-only single file that must never be loaded whole.
- 13 project playbooks under `playbooks/`, one per common web-app type, each stating goal, department order, skills to load, gates by ID, failure handling, definition of done, and a worked mini-example.
- Gate registry under `gates/`: the 69 inherited acceptance gates, the G-QA-01…10 skill-release QA protocol, and `DEFECT_TAXONOMY.md`.
- Ready-to-paste custom instructions under `custom-instructions/` for Muse, Claude, Google AI Studio, and generic agents.
- `BOOTSTRAP.md` repo-first protocol (including the 19-rank skill precedence order) and the script-generated `SKILLS_INDEX.md` catalog of every skill.
