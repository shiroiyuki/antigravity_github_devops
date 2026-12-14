---
name: github-readme-gen
description: "自動掃描專案或 Antigravity Plugin 結構（plugin.json、rules、skills、agents、hooks、tests、CI），生成高規格標準 README.md（含 Badges、架構樹、動態調用範例、安裝、測試與 SHA256 校驗指引）。Scan project or plugin metadata and generate standardized README.md."
---

# GitHub Standard README Generator (`github-readme-gen`)

Scans project or Antigravity plugin metadata and generates a standardized, zero-hardcode `README.md`.

## Usage

Resolve `PLUGIN_ROOT` dynamically:

```bash
PLUGIN_ROOT="$([ -d .agents/plugins/github-devops ] && echo .agents/plugins/github-devops || echo ~/.gemini/config/plugins/github-devops)"
README_GEN_SCRIPT="$PLUGIN_ROOT/skills/github-readme-gen/scripts/readme_gen.py"

python3 "$README_GEN_SCRIPT" --target <project-dir> [-o <output-path>] [--force] [--dry-run]
```

## Capabilities
1. **Metadata Discovery**: Parses `plugin.json`, `git remote origin`, `rules/*.md`, `skills/*/SKILL.md`, `agents/*/agent.md`, and `hooks.json`.
2. **Standard Open-Source Layout**: Generates Badges (CI / Release / License / Platform), architecture tree, component tables, dual-layer `PLUGIN_ROOT` examples, installation commands, test/validation steps, and `sha256sum -c` verification.
3. **Overwrite Protection**: Preserves existing `README.md` unless `--force` is passed.
