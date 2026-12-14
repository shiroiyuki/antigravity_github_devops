---
name: github-repo-init
description: "自動從本機配置提取 GitHub Token，透過 REST API 直連建立遠端倉庫、綁定 origin、建立或補齊安全 .gitignore 並同步可見度快取。Create GitHub repos via REST API, bind origin, sync baseline .gitignore rules, and update visibility cache."
---

# GitHub Repo Init & Remote Binding (`github-repo-init`)

Zero-`gh`-CLI GitHub repository initialization, `.gitignore` synchronization, and visibility cache management.

## Usage

Resolve `PLUGIN_ROOT` dynamically:

```bash
PLUGIN_ROOT="$([ -d .agents/plugins/github-devops ] && echo .agents/plugins/github-devops || echo ~/.gemini/config/plugins/github-devops)"
REPO_CTL_SCRIPT="$PLUGIN_ROOT/skills/github-repo-init/scripts/repo_ctl.py"

# Create remote repo, init local git + default .gitignore, and bind origin
python3 "$REPO_CTL_SCRIPT" --name <repo-name> [--dir .] [--private] [--desc "Project description"] [--dry-run]

# Offline: create or append missing baseline .gitignore rules (secrets, caches, logs)
python3 "$REPO_CTL_SCRIPT" --sync-gitignore [--dir .] [--dry-run]

# Sync owner repo visibility cache for devops_guard.py
python3 "$REPO_CTL_SCRIPT" --sync-cache [--dry-run]
```

## Capabilities
1. **Zero External CLI Dependency**: Reads `GITHUB_TOKEN` env var or `~/.config/gh/hosts.yml` (respecting `GH_CONFIG_DIR` / `XDG_CONFIG_HOME`) directly.
2. **Baseline `.gitignore` & `--sync-gitignore`**: Automatically creates (or safely appends missing rules to) `.gitignore` covering secrets, Python caches (`__pycache__/`, `*.py[cod]`, `*$py.class`, `.pytest_cache/`), `*.log`, `.agents/logs/`, `CLAUDE.local.md`, and virtualenvs.
3. **Safe Remote Binding & Visibility Cache**: Runs `git init -b main`, binds `origin`, handles existing remote repos without overwriting, and maintains the local Public/Private cache for `devops_guard.py`.
