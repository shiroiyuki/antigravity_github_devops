---
name: github-release-manager
description: "版本發布全流程管理：安全建立與推送 Git Tag、檢查已追蹤快取/日誌、動態提取 Commit 生成 Release Notes、計算 SHA256 指紋與產生 `sha256sum -c` 校驗檔。Manage releases: commit-based release notes, SHA-256 checksums, and guarded git tag creation."
---

# GitHub Release Manager (`github-release-manager`)

End-to-end release automation toolkit for open-source repositories and Antigravity plugins.

## Usage

Resolve `PLUGIN_ROOT` dynamically:

```bash
PLUGIN_ROOT="$([ -d .agents/plugins/github-devops ] && echo .agents/plugins/github-devops || echo ~/.gemini/config/plugins/github-devops)"
RELEASE_HELPER="$PLUGIN_ROOT/skills/github-release-manager/scripts/release_helper.py"

# 1. Generate release notes from non-merge commits
python3 "$RELEASE_HELPER" notes [--from-ref <tag>] [--to-ref HEAD] [--cwd <dir>] [-o release_notes.md]

# 2. Generate POSIX sha256sum -c compatible checksum file
python3 "$RELEASE_HELPER" hash path/to/archive.tar.gz [-o path/to/archive.tar.gz.sha256]

# 3. Create (and optionally push) release tag after clean-tree & tracked-artifact checks
python3 "$RELEASE_HELPER" tag v1.0.0 [-m "Release v1.0.0"] [--cwd <dir>] [--allow-dirty] [--push]
```

## Capabilities
1. **Non-Empty Release Notes**: Extracts non-merge commits between tags so direct-to-`main` workflows never produce empty release notes.
2. **Supply Chain Integrity**: Writes `<64-hex>  <basename>` (two-space format) into `.sha256` sidecars compatible with `sha256sum -c`.
3. **Pre-Tag Guardrails & HITL Gate**: Blocks tagging when the working tree is dirty (unless `--allow-dirty`) or when `git ls-files` contains tracked caches/logs (`__pycache__/`, `*.py[cod]`, `.pytest_cache/`, `*.log`, `.agents/logs/`). NEVER run `--push` on `v*` tags without explicit user approval.
