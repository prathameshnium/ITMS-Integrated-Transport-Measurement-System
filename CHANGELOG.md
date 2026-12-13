# Changelog

All notable changes to the Integrated Transport Measurement System (ITMS) documentation repository will be documented in this file.

## [2026-12-14]

### Added
- Public instrument operating ranges synced with PICA (`10 nΩ – 10 PΩ`, `20 Hz – 2 MHz`, `10⁻¹⁵ A` pyroelectric resolution, and Lake Shore 340/350 manuals).
- Explicit probe status tracking: 2 operational inserts (Cryogenic Insert, PPMS Interface) and 1 planned insert (Probe 3).
- Sphinx layout template with Schema.org JSON-LD structured data for SEO and per-page plagiarism-bot `noindex`/`nofollow`/`noarchive` meta tags.
- `RSW-2026` presentation entry in `docs/source/research_impact.md`.

### Changed
- Updated GitHub Actions workflows to Node 24-compatible versions and added Sphinx build checks on pull requests.
- Unpinned Sphinx documentation dependencies in `docs/requirements.txt` and updated Read the Docs to Python 3.13.
- Updated project age badge (`4+ Years`), BibTeX citation key, `.zenodo.json` schema/affiliations, `CITATION.cff` release date, `AUTHORS`, `LICENCE`, `CONTRIBUTING.md`, and `robots.txt`.
- Optimized `docs/source/_static/favicon.ico` (432 KB → 7.9 KB).

## [2026-11-02]

### Added
- Sphinx + Read the Docs documentation setup (`docs/source/`, `.readthedocs.yaml`, `sphinx-build.yml`, `robots.txt`, instrument manuals).

### Changed
- Renamed repository references from `ITMS-Hardware` to `ITMS-Integrated-Transport-Measurement-System`.
- Scoped repository strictly to system overview and supplementary documentation (no CAD, schematics, or BOM).

## [2026-10-21]

### Added
- `research_impact.md` tracking page, `.zenodo.json`, and updated author affiliations and ordering.

## [2026-09-29]

### Changed
- Renamed system references from `ATMS` to `ITMS`.
