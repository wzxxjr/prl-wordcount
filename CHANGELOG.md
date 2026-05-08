# Changelog

All notable changes to this project will be documented in this file.

## 1.0.0 (2026-05-08)

### Added
- Automated 5-stage PRL word count analysis pipeline
- texcount integration with per-section subcount parsing
- Displayed equation row counter supporting equation, align, eqnarray, aligned, gathered, split environments
- Figure dimension reader from PNG/JPEG binary headers (no Pillow dependency)
- APS PRL formula application: 16 words/eq-row (1-col), (150/aspect)+20 (1-col fig), (300/aspect)+40 (2-col fig)
- Self-contained HTML report generation with stat cards, tables, bar charts, print styles
- Main body / appendix auto-split at `\appendix`
- Automatic exclusion of abstract, references, acknowledgments per PRL rules
- CLI with argparse: `-o/--output`, `--open`, `--json`, `--limit`, `--version`
- `pyproject.toml` with `prl-wordcount` console entry point
- Claude Code skill definition (`SKILL.md`) with trigger phrases
- Minimal sample LaTeX document for testing
