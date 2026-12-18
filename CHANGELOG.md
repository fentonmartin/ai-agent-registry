# Changelog

All notable changes to this project are documented here. Versions follow
the year-based scheme described in the [README](README.md#versioning).

## [Unreleased]

## [v2026.0.3] - 2026-12-18

Includes everything since v2026.0.1 that was not listed under v2026.0.2.

### Added
- GitHub Pages site (`index.md`, Cayman theme with dark overrides).
- n8n section in the import guide.
- `requirements.txt`, unit tests (`tests/`), and a Python 3.9–3.13 CI matrix.
- Stricter validation: required fields, file and folder layout, L2 parent
  rules, key prefixes, and persona counts quoted in the docs.
- `.gitattributes`, `CHANGELOG.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`,
  and issue/PR templates.

### Changed
- Working standards re-synced from the live Hermes deployment (2026-12-18).
  `sync/standards/` now holds the current text for all 26 personas that
  carry a standards block (12 updated, 4 new: `ian-qa-endtoend`,
  `ian-qa-security`, `ian-ux-accessibility`, `ran-web-seo`). Highlights:
  Zan gets the `/skill council` rule, Ian a coding baseline, and Ban,
  Ian-API, Ian-UI, Ran-Brand and Wan name the skills they now import.
- Seven more ECC skills imported from v2.2.3 and mapped: `investor-outreach`,
  `backend-patterns`, `frontend-patterns`, `coding-standards`,
  `brand-discovery`, `content-engine`, `crosspost` (35 imports in total,
  with `x-api` now counted). All are Markdown only.
- Not imported on purpose: `product-capability` (reference only) and
  `frontend-slides` (ships shell and Python scripts). Pan, Wan, Ian-Plan and
  Ian-QA standards do not name them or four skills that exist only on ECC
  `main` and not in a release (`change-impact`, `docs-governance`,
  `module-regression`, `test-collaboration`), so `ian_sync.py --audit` stays
  green. Revisit when a release ships them.
- 17 personas had their working standards as unmarked text. They now sit
  inside the `ian-sync:standards` markers, so `ian_sync.py --apply-personas`
  updates them in place instead of appending a duplicate block.
- `ecc-mapping` and `ecc-fit` applied to the five L2/L3 personas that were
  still missing them.
- Qan's metadata and docs now match its prompt: quotes & captions, not pricing.
- Ian and Ian-Plan route engineering work to the Ian-* specialists.
- Language policy: prompts in English, triggers may be bilingual, and
  personas reply in the user's language. Zan and Wan were translated.
- Output paths use `<OUTPUT_DIR>/<yymmdd>-...` instead of a hard-coded
  `scratch/output/261004-`.
- Persona frontmatter is consistent: `Name — Description` titles, and
  `help`/`triggers` on every persona.
- Private sensitive patterns moved out of the repo into a gitignored file
  plus a CI secret.

### Fixed
- `ian_sync.py --check` crashed with `KeyError: 'native'` on mapping items we
  wrote ourselves. Native items are now skipped when checking the ECC tree.
- `check_duplicates.py` crashed on the Ban-Sales reference templates, which
  made the CI job fail on every push since 2026-10-30. It now skips
  `references/` and `assets/`, like the validator.
- `ian_sync.py --audit` failed on the seven Ban-Sales personas, which were
  neither mapped nor listed; they are now in `not_assessed`.
- The sync no longer writes a second top-level `agent:` key into
  `config.yaml`, which made YAML drop either the hierarchy or the
  personalities. Legacy blocks are migrated automatically.
- The documented hierarchy format now matches what the validator reads.
- Identity token names in the example config and docs (`<REPO_PATH>`,
  `<DASHBOARD_PORT>`).
- `check_duplicates.py` crashing on Windows with non-ASCII persona files.
- The CI sync check could never fail.
- Contradictory counts, labels and broken tables across README, index and
  docs.

## [v2026.0.1] - 2026-10-25

Initial public release: 32 personas (L0: 2, L1: 11, L2: 19), the
`sync_personas.py` sync script for Hermes, validators, and import guides
for AutoGen, CrewAI and LangGraph.

[Unreleased]: https://github.com/fentonmartin/ai-agent-registry/compare/v2026.0.3...HEAD
[v2026.0.3]: https://github.com/fentonmartin/ai-agent-registry/compare/v2026.0.2...v2026.0.3
[v2026.0.2]: https://github.com/fentonmartin/ai-agent-registry/releases/tag/v2026.0.2
[v2026.0.1]: https://github.com/fentonmartin/ai-agent-registry/releases/tag/v2026.0.1
