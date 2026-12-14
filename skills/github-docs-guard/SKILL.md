---
name: github-docs-guard
description: "稽核與生成跨工具三層專案文件：AGENTS.md（相容 OpenAI Codex / Antigravity 開放標準，可選 CLAUDE.md @AGENTS.md 橋接）、docs/ 人類技術文件與 README.md 總覽；檢查斷鏈、佔位符、大小寫與 24KB 預算。Audit and scaffold cross-tool AGENTS.md, CLAUDE.md, docs/, and README.md."
---

# Cross-Tool Docs & Agent Instructions Guard (`github-docs-guard`)

Audits and scaffolds three-tier repository documentation aligned with **OpenAI `AGENTS.md`**, **Anthropic `CLAUDE.md`**, and **Google Antigravity `AGENTS.md` / `GEMINI.md`**:

1. **AI Agent Instructions (`AGENTS.md` / `CLAUDE.md` / `GEMINI.md`)**: Build, edit, and test rules for AI agents (no YAML frontmatter, `<= 24,000 bytes`, concise `< 200` lines).
2. **Human Technical Docs (`docs/*.md`)**: Architecture, protocols, and runbooks outside always-on agent context.
3. **Project Overview (`README.md`)**: Project intro, installation, and validation overview.

## Usage

Resolve `PLUGIN_ROOT` dynamically:

```bash
PLUGIN_ROOT="$([ -d .agents/plugins/github-devops ] && echo .agents/plugins/github-devops || echo ~/.gemini/config/plugins/github-devops)"
DOC_AUDIT_SCRIPT="$PLUGIN_ROOT/skills/github-docs-guard/scripts/doc_audit.py"

# 1. Audit docs and agent instructions (--strict exits non-zero on errors)
python3 "$DOC_AUDIT_SCRIPT" --target <project-dir> [--strict] [--json]

# 2. Scaffold AGENTS.md (optionally with CLAUDE.md @AGENTS.md bridge and docs/)
python3 "$DOC_AUDIT_SCRIPT" --target <project-dir> --init-agents [--agents-path AGENTS.md] [--claude-bridge] [--init-docs] [--force]
```
