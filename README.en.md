[Русский](./README.md) | **English**

# antigravity-ast-grep

[![Google Antigravity](https://img.shields.io/badge/Google%20Antigravity-Skill%20%26%20Plugin-4285F4?style=flat-square)](https://github.com/Tamat21/antigravity-ast-grep)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](./LICENSE)
[![CI](https://github.com/Tamat21/antigravity-ast-grep/actions/workflows/ci.yml/badge.svg)](https://github.com/Tamat21/antigravity-ast-grep/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Tamat21/antigravity-ast-grep?style=flat-square)](https://github.com/Tamat21/antigravity-ast-grep/releases/latest)
[![CLI](https://img.shields.io/badge/ast--grep%20CLI-%3E%3D%200.51-0ea5e9?style=flat-square)](https://ast-grep.github.io/)
[![Token Savings](https://img.shields.io/badge/7d%20Logs--8--15M%20cache%20%7C%2016--30m-1A7F37?style=flat-square)](#real-world-token--time-savings)

**`antigravity-ast-grep` is a token-saving skill and plugin for Google Antigravity.** It unifies all three Tree-sitter `ast-grep` workflows (`outline`, `run`, and `scan`) into a single local CLI skill with zero permanent MCP schema overhead and Windows PowerShell quoting rules.

## Real-World Token & Time Savings

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/savings-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/savings-light.svg">
  <img alt="antigravity-ast-grep 7-day token and time savings chart for Google Antigravity" src="./assets/savings-dark.svg" width="100%">
</picture>

Estimated against 7 days of real Antigravity session logs (`74` main sessions, `2,780` turns, `335` code reads with `139` re-reads, and `200` code edits across `.rs`, `.ts`, `.tsx`, `.py`, `.cpp`, `.h`, `.cu`, `.cs`). High-impact savings concentrated in `17` coding sessions involving unfamiliar directory reconnaissance and multi-file edits.

| Workflow | Typical Token Savings | Speedup |
| :--- | :--- | :--- |
| Unfamiliar directory mapping (`outline --items exports` before full reads) | `−70–85%` input tokens | `3–5×` faster (`−20–45s`) |
| Structural code search (`run` / `scan` without comment/string noise) | `−75–90%` search tokens | `3–4×` faster (`−15–35s`) |
| Batch API refactors (`--rewrite` on 20–50 files vs manual diffs) | `−85–95%` (especially output) | `6–12×` faster (`−1–3.5m`) |
| Large C/C++/CUDA/C#/Kotlin/Swift/PHP files (`outline --view expanded`) | `−65–80%` input tokens | `3–4×` faster (`−15–35s`) |
| **7-day real-session total (`17` target sessions out of `74`)** | **`~8–15M` cache, `~1.6–2.8M` fresh input, `~120–220k` output** | **`~16–30 min` (`−35–60` turns)** |

The single unified skill description costs `341` chars (`~0.2M` cache tokens/week) versus `~1.5–2.5k` tokens per turn for a permanently attached MCP server.

## What Is Included

- **Staged reading (`ast-grep outline`)**: map directory exports, imports, and class/struct members with exact line numbers before targeted `read_file(StartLine, EndLine)`.
- **Structural search & batch codemods (`ast-grep run`)**: match syntax trees without comment/string false positives; preview `--rewrite` diffs first, then apply deterministically with `--update-all`.
- **On-demand YAML rules (`ast-grep scan`)**: relational (`has`, `inside`, `precedes`, `follows` with `stopBy: end`) and composite (`all`, `any`, `not`) rules backed by progressive-disclosure `references/rule_reference.md`.
- **Windows PowerShell safe**: enforces single-quoted `'...'` patterns and block-style YAML inside `@' ... '@` Here-Strings.

## Prerequisites & Installation

Install local `ast-grep` CLI `>= 0.51` (required for `outline`):

```powershell
npm install -g @ast-grep/cli
# or: winget install ast-grep.ast-grep
# or: cargo install ast-grep
ast-grep --version
```

### Option 1: Global Plugin (Rule + Skill)

Loads both the compact `rules/AGENTS.md` routing rule and the `ast-grep` skill across all workspaces.

**Windows (PowerShell):**

```powershell
$pluginsDir = Join-Path $HOME ".gemini\config\plugins"
New-Item -ItemType Directory -Force -Path $pluginsDir | Out-Null
git clone https://github.com/Tamat21/antigravity-ast-grep.git (Join-Path $pluginsDir "ast-grep")
```

**macOS / Linux:**

```bash
mkdir -p ~/.gemini/config/plugins
git clone https://github.com/Tamat21/antigravity-ast-grep.git ~/.gemini/config/plugins/ast-grep
```

### Option 2: Skill Only (On-Demand, Lowest Prompt Footprint)

Copy `skills/ast-grep` to `~/.gemini/config/skills/ast-grep` (global) or `.agents/skills/ast-grep` (workspace) if you want on-demand skill activation without an always-on rule.

## Google Antigravity Token-Saving Suite

| Repository | Focus | Verified Impact |
| :--- | :--- | :--- |
| [antigravity-codemode](https://github.com/Tamat21/antigravity-codemode) | QuickJS WASM REPL + lazy MCP gateway | `−24.9%` turns, `−12.6%` quota, `~2.7–4.1h` saved / 10 days |
| [antigravity-lean-coding](https://github.com/Tamat21/antigravity-lean-coding) | Minimal complete diffs + zero re-reads | `−18.6%` cost, `−20.5%` time, `−32.7%` code/test volume |
| [antigravity-read-guard-lite](https://github.com/Tamat21/antigravity-read-guard-lite) | Silent `PreToolUse` `read_file` cap + context rules | `−5–8%` quota & `~1–1.5h` auto (`−10–15%` with `/compact`) |
| [antigravity-ast-grep](https://github.com/Tamat21/antigravity-ast-grep) | Tree-sitter `outline`, AST search & batch codemods (no MCP) | `−35–60` turns, `~8–15M` cache & `~16–30m` / 7 days |
| [antigravity-lean-review](https://github.com/Tamat21/antigravity-lean-review) | On-demand diff review, repo audit (bugs outside diff) & `shortcut:` ledger | `100%` bugs outside diff (vs `78%`), `~5–15m/wk`, zero always-on rule cost |
| [antigravity-cache-shield](https://github.com/Tamat21/antigravity-cache-shield) | Prompt Cache shield (Plan Mode, images `>=150K`, TTL) | `−5.4–7.6%` quota auto (up to `−10.1%` w/ TTL notices) |
| [antigravity-token-audit](https://github.com/Tamat21/antigravity-token-audit) | On-demand session profiler, MCP diet & before/after CLI | Read-only 2s audit, `0` always-on rules, `0` hooks |

For the strongest combined savings, install the full suite: `antigravity-codemode` collapses multi-step loops, `antigravity-lean-coding` cuts redundant reads and rework, `antigravity-read-guard-lite` stops large files from bloating context, `antigravity-ast-grep` replaces full-directory reads and manual cross-file diffs with a local Tree-sitter CLI, and `antigravity-lean-review` runs on-demand quality reviews and repo audits.

## Attribution & License

Adapted from [ast-grep/agent-skill](https://github.com/ast-grep/agent-skill) (MIT © Herrington Darkholme) and [Chasen-Liao/Chasen-Skills](https://github.com/Chasen-Liao/Chasen-Skills) (MIT), consolidated into a single Google Antigravity plugin and skill.

[MIT](./LICENSE)
