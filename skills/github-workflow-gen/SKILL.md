---
name: github-workflow-gen
description: "一鍵在專案注入高規格 GitHub Actions CI/CD 流水線 (.github/workflows/ci.yml)，具備單元測試、快取/日誌追蹤檢查、規範與文件自檢、SHA256 驗證與自動 Release。Scaffold GitHub Actions CI/CD workflow with unit tests, cache/log checks, docs audit, and SHA-256 releases."
---

# GitHub Actions CI/CD Workflow Generator (`github-workflow-gen`)

Scaffolds a dual-track `.github/workflows/ci.yml` pipeline with automated testing, standards checks, and supply-chain verified releases.

## Usage

Resolve `PLUGIN_ROOT` dynamically:

```bash
PLUGIN_ROOT="$([ -d .agents/plugins/github-devops ] && echo .agents/plugins/github-devops || echo ~/.gemini/config/plugins/github-devops)"
WORKFLOW_GEN_SCRIPT="$PLUGIN_ROOT/skills/github-workflow-gen/scripts/workflow_gen.py"

python3 "$WORKFLOW_GEN_SCRIPT" [--target <project-dir>] [--force]
```

## Capabilities
1. **Dual-Track Quality Gates**: Runs `compileall`, checks `git ls-files` for tracked caches/logs, executes `tests/` unit tests, runs `scripts/validate.py`, and audits `README.md` / `docs/` / `AGENTS.md`.
2. **Automated Release Pipeline**:
   - Uses `fetch-depth: 0` and extracts non-merge commits between tags into `release_notes.md`.
   - Keeps `generate_release_notes: true` for PR/contributor summaries.
3. **Supply Chain Security**: Excludes caches/logs from release tarballs, computes `.sha256` checksums, and attaches `sha256sum -c` instructions.
