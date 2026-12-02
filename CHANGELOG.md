# Changelog

## [1.0.0] - 2026-12-02

### Added
- Unified Antigravity `ast-grep` plugin (`plugin.json`), compact always-on routing rule (`rules/AGENTS.md`), skill (`skills/ast-grep/SKILL.md`), and progressive-disclosure YAML rule reference (`skills/ast-grep/references/rule_reference.md`).
- Combines `ast-grep outline` (staged directory/file mapping with exact line numbers), `ast-grep run` (structural search and dry-run -> `--update-all` batch codemods), and `ast-grep scan` (relational/composite YAML rules) into a single CLI skill with zero permanent MCP schema overhead.
- Windows PowerShell (`pwsh`) quoting rules (`'...'` patterns and `@' ... '@` block-style YAML Here-Strings).
- Dual-theme dark/light SVG savings charts (`assets/savings-dark.svg`, `assets/savings-light.svg`) based on 7-day real-session log analysis (`74` sessions, `2 780` turns).
- Bilingual documentation (`README.md`, `README.en.md`) and GitHub Actions CI smoke tests.
