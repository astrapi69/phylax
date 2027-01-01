# Documentation freshness audit - 2027-01-01

**Audit date:** 2027-01-01 | **Commit:** 961f2c2 (`develop`, I-19, #74)

---

## Summary

Read-only audit of the nine documentation surfaces against the code and
`git log --oneline -200`. The previous freshness audit is
`2026-11-01-doc-freshness.md` (commit f3f9818). Since then the repo was
renamed to Befaro, and v1.2.0, v1.2.1 and v1.3.0 shipped (tag `v1.3.0`,
`804341b`). Five non-merge commits sit on `develop` after the tag
(`c71b336`, `475499d`, `b0fb932`, `0159e35`, `961f2c2`). The remote branch
`origin/release/v1.3.1` (`72075e6`) exists and is not merged into `main`.

Findings that were already in the 2026-11-01 audit and are still open are
marked **carried**. ADR headers are all conformant now. B2 counts the two
CHANGELOG rows as one finding.

| Category                          | Count  |
| --------------------------------- | ------ |
| A - stale claim (must-fix)        | 13     |
| B - missing coverage (should-fix) | 4      |
| C - stylistic drift (nice-to-fix) | 4      |
| **Total**                         | **21** |

Highest-leverage items:

- **A8 / A5** `docs/CONCEPT.md:183,281,293` and `README.md:228` still say
  multi-profile is not in the MVP / deferred. `docs/ROADMAP.md:208` and
  CHANGELOG 1.3.0 (M-09) show it shipped. Carried since 2026-09-01.
- **A1 / A2** `.claude/prompts/audit.md:3,19` (the seed of every agent
  audit) says "React 18" and the `befaro-` storage prefix. The code uses
  React 19 (ADR-0021) and `phylax-` keys (`CLAUDE.md`, Storage-Key rule).
- **A9** `.claude/rules/architecture.md:74-75` names the database `befaro`
  and omits three tables; `src/db/schema.ts:51` opens `phylax` and adds
  `lab_reports`, `timeline_entries`, `document_blobs`.

---

## Per-file findings

### .claude/prompts/audit.md

| File:Line     | Type            | Priority | Reason                                                                                                                                                        | Recommended Action                                                  |
| ------------- | --------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `audit.md:3`  | A - stale claim | P1       | "React 18 + TypeScript PWA". `package.json` has `react ^19.2.6` (ADR-0021). **Carried** since 2026-07-01 (fifth audit in a row).                              | Replace "React 18" with "React 19".                                 |
| `audit.md:19` | A - stale claim | P1       | Storage-Key convention quoted as `befaro-`/`befaro.`. `CLAUDE.md` (Browser-Storage-Key-Konvention) keeps `phylax-`/`phylax.`; `src/` uses `phylax-theme` etc. | Quote the `phylax-` prefix, point to TD-20 (`docs/ROADMAP.md:437`). |

### README.md

| File:Line           | Type            | Priority | Reason                                                                                                                                                                   | Recommended Action                                |
| ------------------- | --------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------- |
| `README.md:221`     | A - stale claim | P2       | "Vite 7 / Vitest 4". `package.json`: `vite ^8.0.11`. **Carried**.                                                                                                        | Change to "Vite 8".                               |
| `README.md:225`     | A - stale claim | P2       | "inline document delete (P-16)". ROADMAP places P-16 under "Legal disclosure" (`docs/ROADMAP.md:371`). **Carried**. Exact ROADMAP P-16 wording not re-read: [TBD].       | Align with the ROADMAP P-16 definition.           |
| `README.md:228`     | A - stale claim | P1       | "Deferred: Phase 8 multi-profile (deprioritised 2026-05-01)". `docs/ROADMAP.md:208` "Phase 8: Multi-Profile (activated 2026-06-02)"; M-09 shipped in 1.3.0. **Carried**. | Move multi-profile to the shipped list.           |
| `README.md:231`     | A - stale claim | P3       | "2632 unit tests across 279 files". `find src -name "*.test.ts*"` finds 302 files now. Counts were not re-run this audit.                                                | Refresh via `make test`, or drop the hard number. |
| `README.md:407-414` | A - stale claim | P2       | "pull requests are deferred" / "accepted after v1.0.0 ships". v1.0.0 shipped 2026-04-18 (`CHANGELOG.md:829`); ADR-0024/0025 define PR flow. **Carried**.                 | Rewrite to the Gitflow PR policy.                 |
| `README.md:220`     | B - missing     | P3       | "I-series, DEPS-01..03". ROADMAP lists DEPS-07 and DEPS-09 as done and DEPS-08 open (`docs/ROADMAP.md:473-485`).                                                         | Extend range or say "DEPS-series".                |

### docs/CONCEPT.md

| File:Line        | Type            | Priority | Reason                                                                                                                   | Recommended Action                                               |
| ---------------- | --------------- | -------- | ------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------- |
| `CONCEPT.md:183` | A - stale claim | P1       | "Im MVP wird genau ein Profil pro Installation unterstützt." Multi-profile shipped (M-series, ROADMAP:208). **Carried**. | Describe the shipped profile switcher and active-profile header. |
| `CONCEPT.md:281` | A - stale claim | P1       | Phase table row "8 (Zukunft) Multi-Profil". Phase 8 was activated 2026-06-02.                                            | Mark phase 8 as umgesetzt.                                       |
| `CONCEPT.md:293` | A - stale claim | P1       | Non-goal "Multi-Profil nicht im MVP". Contradicts shipped state.                                                         | Remove or reword as "seit 1.1.0 vorhanden".                      |

### CLAUDE.md

| File:Line                     | Type            | Priority | Reason                                                                                                                                                                                                                                                                                             | Recommended Action                          |
| ----------------------------- | --------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| `CLAUDE.md` (Projektstruktur) | A - stale claim | P2       | Tree shows `src/i18n/ # Übersetzungen (de, en)`. Translations live in `src/locales/{de,en}` (the Sprache section of the same file says `src/locales/<lang>/*.json`); `src/i18n/` holds config only. Tree also omits `src/pwa`, `src/router`, `src/test`, `tests/e2e-production`, `tests/fixtures`. | Update the tree, or mark it as abbreviated. |

### docs/ROADMAP.md

| File:Line            | Type            | Priority | Reason                                                                                                                                                            | Recommended Action                      |
| -------------------- | --------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| `ROADMAP.md:9-12`    | A - stale claim | P2       | States finished tasks go to CHANGELOG `[Unreleased]`. `CHANGELOG.md:8` `[Unreleased]` is empty although five commits landed after `v1.3.0` (see CHANGELOG below). | Fill `[Unreleased]` (see B2).           |
| `ROADMAP.md:208-210` | A - stale claim | P3       | "see `CHANGELOG.md` `[Unreleased]` for the rollup" for M-01..M-05. Those entries are in released sections now, `[Unreleased]` is empty.                           | Point to the released version sections. |

### CHANGELOG.md

| File:Line            | Type        | Priority | Reason                                                                                                                                                                                                                                                 | Recommended Action                                                                                    |
| -------------------- | ----------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| `CHANGELOG.md:8`     | B - missing | P2       | `[Unreleased]` empty. Missing: BUG-22 header touch targets (`0159e35`, user-visible), I-18 (`b0fb932`), I-19 (`961f2c2`), DEPS-09 (`475499d`), DEPS-08 rules note (`c71b336`). `grep` finds BUG-22, I-17..I-19 in none of ROADMAP, BACKLOG, CHANGELOG. | Add entries; decide whether `release/v1.3.1` (`72075e6`) already carries them (not inspected: [TBD]). |
| `CHANGELOG.md:10-29` | B - missing | P3       | v1.3.0 section lists M-09 and DEPS-07 only. I-16 (`5641b34`), TD-25 (`546fb06`) landed before the tag and have no CHANGELOG entry.                                                                                                                     | Backfill if maintainers want infra tasks listed.                                                      |

### docs/decisions/

| File:Line         | Type | Priority | Reason                                                                                                                         | Recommended Action |
| ----------------- | ---- | -------- | ------------------------------------------------------------------------------------------------------------------------------ | ------------------ |
| `docs/decisions/` | Info | P3       | ADR-0001..0025 are contiguous (25 files). All 25 carry `**Date:**` and `**Status:**` lines. No numbering gap, no header drift. | None.              |

### docs/manual-smoke/

| File:Line                                    | Type        | Priority | Reason                                                                                                                                                                                                | Recommended Action              |
| -------------------------------------------- | ----------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| `manual-smoke/README.md:98-107`              | B - missing | P2       | Backlog table has 8 rows; directory holds 12 smoke files. Missing: `bug-20-21-iphone-backup-import.md`, `d-04-seo-social-metadata.md`, `im-06-field-level-merge.md`, `m-09-active-profile-header.md`. | Add four rows with status.      |
| `manual-smoke/README.md:100,101,105,106,107` | Info        | P3       | Five rows still read "Pending walk" (P-01, P-07-d, P-22b/c/d, IM-05, AIP). Oldest walk-dates are April 2026. Maintainer-bound.                                                                        | Maintainer walks or downgrades. |

### docs/audits/

| File:Line                      | Type            | Priority | Reason                                                                                                                                                                                         | Recommended Action                                                   |
| ------------------------------ | --------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `audits/current-coverage.md:3` | A - stale claim | P3       | "Audit date: 2026-05-04", title "Post P2/P3 Closure". Eight months old. Coverage is enforced by CI; figures not re-run.                                                                        | Re-run `make test-coverage`, archive old file per quality-checks.md. |
| `audits/README.md`             | B - missing     | P3       | Does not mention the `freshness/` directory (now 4 files with this one) or its recurring-agent origin. Root also holds five dated audit files outside `history/` ([TBD]: intended as current). | Add a `freshness/` paragraph.                                        |

### .claude/rules/

| File:Line                                   | Type            | Priority | Reason                                                                                                                                                                                                                                              | Recommended Action                                           |
| ------------------------------------------- | --------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| `architecture.md:74-75`                     | A - stale claim | P1       | "One database `befaro`" and a table list of eight. `src/db/schema.ts:51` `super('phylax')` (CLAUDE.md keeps the name on purpose, TD-20). Schema v2/v3 add `lab_reports`, `timeline_entries` (`schema.ts:65`) and `document_blobs` (`schema.ts:81`). | Name `phylax` (legacy, TD-20) and list the 11 tables.        |
| `release-workflow.md` Step 3                | C - style       | P3       | Runs `npm ci`, `npm run typecheck`, `npm run test:e2e`, although `ai-workflow.md` requires Make targets. Says "All five must pass" above a list of six commands.                                                                                    | Use Make targets, fix the count.                             |
| `prioritization.md`, `pr-ci-shepherding.md` | C - style       | P3       | German rule files use ASCII transliteration ("ergaenzt", "gruen", "oeffnet"). `CLAUDE.md` Umlaut-Regel forbids automatic transliteration; `prioritization.md` itself demands real umlauts.                                                          | Convert to Unicode umlauts (content-neutral).                |
| `.claude/rules/*`                           | C - style       | P3       | Language of rule files is mixed (`tdd.md`, `reusability.md`, `prioritization.md`, `pr-ci-shepherding.md` German; the rest English). `CLAUDE.md` Sprache section does not classify rule files.                                                       | Add rule files to the Sprache section: [TBD] which language. |

---

## Cross-file consistency

| Topic                 | Claims                                                                                                                                                                                                                     | Verdict                                                                          |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Storage prefix        | `CLAUDE.md`: `phylax-`. `audit.md:19`: `befaro-`. Code (`src/`): `phylax-*` keys.                                                                                                                                          | audit.md wrong (A2).                                                             |
| IndexedDB name        | `CLAUDE.md`: `phylax`. `architecture.md:74`: `befaro`. `schema.ts:51`: `phylax`.                                                                                                                                           | architecture.md wrong (A9).                                                      |
| Multi-profile status  | ROADMAP:208 shipped; CHANGELOG 1.3.0 M-09 shipped; README:228 deferred; CONCEPT:183,281,293 MVP/future.                                                                                                                    | README, CONCEPT wrong (A5, A8).                                                  |
| Frontend versions     | `package.json`: React 19, Vite 8, TypeScript 6, Vitest 4. README:221 Vite 7; audit.md:3 React 18.                                                                                                                          | Fix README, audit.md (A1, A3).                                                   |
| Bundle budgets        | `.size-limit.json` 350/20/15/380/250/130/145 KB; `quality-checks.md` Performance budget lists the same values.                                                                                                             | Consistent (c71b336 aligned them).                                               |
| Coverage gates        | `vite.config.ts:237-258` crypto and `db/repositories` 100%; `quality-checks.md` same.                                                                                                                                      | Consistent.                                                                      |
| Gitflow target branch | ADR-0025, `ai-workflow.md`: task PRs target `develop`, `main` only for release/hotfix. This routine's stored prompt says PR against `main`.                                                                                | Routine prompt predates ADR-0025. This PR targets `develop`; update the routine. |
| Dependencies          | `package.json` runtime deps are inside the locked list in `coding-standards.md`; dev deps too. `zod` is not a direct dependency.                                                                                           | Consistent.                                                                      |
| Em-dash ban           | None in README, CLAUDE.md, CONCEPT, ROADMAP, CHANGELOG, ADRs, rules. Hits only in `manual-smoke/im-05-option-b-merge.md:219-222`, `im-06-field-level-merge.md:241,370`, and one in `roadmap-history/2026-05-02-v1.1.0.md`. | C1 below.                                                                        |

### Cross-file style finding

| File:Line                                                                                                                            | Type      | Priority | Reason                                                                                                                                     | Recommended Action                                       |
| ------------------------------------------------------------------------------------------------------------------------------------ | --------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------- |
| `manual-smoke/im-05-option-b-merge.md:219-222`, `im-06-field-level-merge.md:241,370`, `roadmap-history/2026-05-02-v1.1.0.md` (1 hit) | C - style | P3       | Em-dash (and en-dash) characters in docs, banned by `CLAUDE.md` principle 7 and `coding-standards.md`. Lines 219-222 are sign-off records. | Replace with hyphen or comma in a dedicated docs commit. |

---

## Recommended fix batch

| Rank | Batch                                                                                                                            | Findings                    | Effort |
| ---- | -------------------------------------------------------------------------------------------------------------------------------- | --------------------------- | ------ |
| P0   | none                                                                                                                             | -                           | -      |
| P1   | `audit.md` fixes (React 19, `phylax-` prefix); one docs PR                                                                       | A1, A2                      | 5 min  |
| P1   | Multi-profile wording in README and CONCEPT                                                                                      | A5, A8                      | 30 min |
| P1   | `architecture.md` DB name and table list                                                                                         | A9                          | 10 min |
| P2   | README stack line, P-16 line, contributing section                                                                               | A3, A4, A7                  | 20 min |
| P2   | CLAUDE.md tree, ROADMAP/CHANGELOG contract, fill `[Unreleased]` (BUG-22 etc.)                                                    | A10, A12, B2                | 30 min |
| P2   | manual-smoke README: four missing rows                                                                                           | B1                          | 10 min |
| P3   | Test counts, coverage audit refresh, audits README, DEPS range, release-workflow wording, umlauts, em-dashes, rule-file language | A6, A11, A13, B3, B4, C1-C4 | 1-2 h  |

---

## Out-of-scope observations

- Not re-run this audit: `make test`, `make test-coverage`, mutation scores
  (`quality-checks.md` baselines dated 2026-04-16), bundle sizes. Counts
  in README and coverage file are compared by file count only.
- `origin/release/v1.3.1` (`72075e6`) has no merged release PR into `main`;
  `main` is at `804341b` (v1.3.0) and `develop` is 7 commits ahead.
- `docs/ci-gates.md:9-13` lists job IDs while the checks display as
  "Unit Tests (Node X)" etc. (`.github/workflows/ci.yml:39`); I-17 (`2b20640`)
  already notes this, not re-verified.
- Branch protection on `develop`/`main` was documented as absent on
  2026-11-24 (`docs/ci-gates.md`); current state not checkable offline.
