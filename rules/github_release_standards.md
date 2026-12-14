---
trigger: model_decision
description: "當建立 GitHub 遠端倉庫、設定 GitHub Actions CI/CD 流水線、發布 Release 或執行 Git 推送/標籤部署與 .gitignore 檢查時觸發：GitHub repository init, CI/CD pipelines, supply-chain SHA-256 releases, git push/tag guards, and three-tier docs."
---

# GitHub Open-Source Release & DevOps Standards

Enforce these engineering standards whenever initializing GitHub repositories, configuring GitHub Actions CI/CD workflows, creating releases, or pushing changes:

---

### 1. Dual-Track Validation Pipeline

- **Unit Tests Before Standards Validation**:
  CI/CD pipelines MUST run `tests/` (verifying tool modules and parsers) before executing business validators such as `scripts/validate.py`. Abort immediately if unit tests fail.
- **Separation of Concerns**:
  Keep white-box unit tests (`unittest.TestCase`) under `tests/` and operational or validation scripts under `scripts/`.

---

### 2. Supply Chain Integrity (SHA-256 Verification)

- **Mandatory `.sha256` Sidecar Files**:
  Every release archive (`*.tar.gz`, `*.zip`) MUST ship with a matching `<filename>.sha256` file on the same GitHub Release page.
- **POSIX / GNU `sha256sum -c` Compatibility**:
  Each checksum file MUST follow `<64-hex-digest>  <basename>` (exactly **two spaces** between digest and basename, with no directory prefix) so users and scripts can verify via:
  ```bash
  sha256sum -c <filename>.sha256
  ```
- **Release Page Proof**:
  Include the verification command block in the release notes to complete the trust chain.

---

### 3. Dual-Layer Changelog Protocol

- **GitHub Auto-Notes Blind Spot**:
  `generate_release_notes: true` only aggregates merged PRs and produces empty comparison links when commits are pushed directly to `main`.
- **Commit Extraction Fallback**:
  Extract non-merge commits between tags via `git log --no-merges` into `release_notes.md` while keeping `generate_release_notes: true` for PR/contributor attribution.

---

### 4. Git Safety, `.gitignore` Baseline & Artifact Guard

- **No Force Push**:
  NEVER run `git push --force`, `-f`, or `--force-with-lease`. Resolve history divergence via normal commits or merges.
- **Mandatory Default `.gitignore` Baseline**:
  Every repository `.gitignore` MUST exclude:
  - **Secrets & credentials**: `.env`, `.env.*`, `*hosts.yml`, `*hosts.yaml`, `.netrc`, `netrc`, `.loginInfo/`, `*.cookie`, `cookies.txt`, `*.pem`, `*.key`, `*.p12`, `*.pfx`, `id_rsa*`
  - **Python caches, logs & local AI files**: `__pycache__/`, `*.py[cod]`, `*$py.class`, `.pytest_cache/`, `*.log`, `.agents/logs/`, `CLAUDE.local.md`, `venv/`, `.venv/`
- **Zero Tracked Caches, Logs & Secrets**:
  NEVER commit or push secrets (`ghp_*`, `gho_*`, private keys) or compiled caches/logs (`git ls-files` MUST return zero `__pycache__/`, `*.py[cod]`, `*$py.class`, `.pytest_cache/`, `*.log`, or `.agents/logs/` files before any `git push` or `v*` tag release).

---

### 5. Dual-Layer Dynamic Path Resolution (Zero Hardcode)

- All plugin skills and commands MUST resolve `PLUGIN_ROOT` dynamically without personal absolute paths:
  ```bash
  PLUGIN_ROOT="$([ -d .agents/plugins/github-devops ] && echo .agents/plugins/github-devops || echo ~/.gemini/config/plugins/github-devops)"
  ```
- Portable docs and CI scripts invoke `python3`; Antigravity lifecycle hooks or active virtualenvs handle interpreter routing.

---

### 6. Standard README Frontmatter & Structure

Before delivering a new or refactored repository or Antigravity plugin, ensure `README.md` (scaffolding available via `github-readme-gen`) includes:
1. **Badges**: CI status, Release/License, and Platform.
2. **Architecture Tree & Component Matrix**: Map `plugin.json`, `rules/`, `skills/`, `agents/`, `hooks/`, and `tests/`.
3. **Zero-Hardcode Usage & Installation**: Include `PLUGIN_ROOT` examples, `install.sh` (`--global` / `--workspace` / `--symlink`), and dependency steps.
4. **Testing & Supply-Chain Verification**: Document unit tests, validators, and `sha256sum -c`.

---

### 7. Version Sync & Human-in-the-Loop Release Gate

1. **Version Sync Reminder**:
   - After an initial repo push or whenever `plugin.json` (or project manifest) `version` changes, check if tag `v<version>` already exists.
   - If missing, proactively ask the user whether to create and push `v<version>`—never bump `version` on `main` silently without flagging the missing release tag.
2. **Release Confirmation Gate**:
   - Pushing `v*` tags triggers CI packaging and publishes a public/official GitHub Release.
   - **NEVER run `git push origin v*` without explicit user approval.** Before asking, report the target repo, proposed tag, and commit summary from `release_helper.py notes`.

---

### 8. Cross-Tool Three-Tier Documentation Standard

Maintain strict separation across OpenAI Codex (`AGENTS.md`), Claude Code (`CLAUDE.md`), and Google Antigravity (`.agents/AGENTS.md` / `GEMINI.md`):

1. **AI Agent Instructions (`AGENTS.md` / `CLAUDE.md` / `GEMINI.md`)**:
   - Place the single source of truth at repo root `AGENTS.md` (uppercase; never `Agents.md`). Optional Claude Code bridge: single-line `@AGENTS.md` in `CLAUDE.md`. Antigravity workspace overrides go in `.agents/rules/AGENTS.md` or `.agents/AGENTS.md`.
   - Focus strictly on build, edit, and test commands. **NO YAML frontmatter (`---`)**, size **<= 24,000 bytes** (keep concise `< 200` lines).
   - Keep personal `CLAUDE.local.md` in `.gitignore`.
2. **Human Technical Docs (`docs/*.md`)**:
   - Store ADRs, protocol specs, and runbooks outside always-on agent context.
3. **Project Overview (`README.md`)**:
   - Link to `docs/` and `AGENTS.md`; validate with `doc_audit.py --target . --strict` before delivery.
