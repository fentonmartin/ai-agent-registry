# Changelog

All notable changes to this project are documented here. Versions follow
the year-based scheme described in the [README](README.md#versioning).

## [Unreleased]

### Added
- GitHub Pages site (`index.md`, Cayman theme with dark overrides).
- n8n section in the import guide.
- `requirements.txt`, unit tests (`tests/`), and a Python 3.9–3.13 CI matrix.
- Stricter validation: required fields, file and folder layout, L2 parent
  rules, key prefixes, and persona counts quoted in the docs.
- `.gitattributes`, `CHANGELOG.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`,
  and issue/PR templates.

### Changed
- Working standards re-synced from the live Hermes deployment (2026-12-18):
  `sync/standards/` updated for Zan (adds the `/skill council` rule for
  ambiguous decisions), Ian-Opt and Ran-Web, with four new files for
  Ian-QA-EndToEnd, Ian-QA-Security, Ian-UX-Accessibility and Ran-Web-SEO.
- Eight personas had their working standards as unmarked text (Zan,
  Ian-DevOps, Ian-Opt, Ran-Web and the four L3s above). They now sit inside
  the `ian-sync:standards` markers, so `ian_sync.py --apply-personas`
  updates them in place instead of appending a duplicate block.
- `ecc-mapping` and `ecc-fit` applied to the five L2/L3 personas that were
  still missing them.
- Held back on purpose: the newer standards for Ban, Ian, Pan, Ian-API,
  Ian-Plan, Ian-QA, Ian-UI, Ran-Brand and Wan name thirteen `/skill`
  references that are not imported or native yet (`investor-outreach`,
  `backend-patterns`, `change-impact`, `docs-governance`, `module-regression`,
  `test-collaboration`, `frontend-patterns`, `coding-standards`,
  `product-capability`, `brand-discovery`, `content-engine`, `crosspost`,
  `frontend-slides`). They stay on the previous text until those skills are
  imported and mapped, so `ian_sync.py --audit` stays green.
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

[Unreleased]: https://github.com/fentonmartin/ai-agent-registry/compare/v2026.0.1...HEAD
[v2026.0.1]: https://github.com/fentonmartin/ai-agent-registry/releases/tag/v2026.0.1
