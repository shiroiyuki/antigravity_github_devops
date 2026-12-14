# GitHub DevOps & Release Automation Toolkit (`github-devops`)

[![Validate Standards & Unit Tests](https://github.com/shiroiyuki/antigravity_github_devops/actions/workflows/ci.yml/badge.svg)](https://github.com/shiroiyuki/antigravity_github_devops/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

專為 **Google Antigravity (AGY)** 開發者與開源專案打造的五位一體（Plugin + Hook + Rule + Agent + Skill）完整 GitHub DevOps 自動化工具套件。

提供零外部 CLI 依賴的 REST API 建倉、高規格雙軌 CI/CD 注入、開源供應鏈 SHA-256 防偽驗證、Release Notes Commit 自動聚合、PreToolUse Force-Push 攔截與 Pre-Push 本地單元測試守門。

---

## 核心架構與五位一體能力

```
antigravity_github_devops/
├── plugin.json                 # 外掛套件清單 (Metadata & Display)
├── assets/logo.svg             # 外掛圖示資產
├── docs/
│   └── development.md          # 人類與 AI 開發維護指引（避免根目錄 AGENTS.md 與外掛載入衝突）
├── hooks.json                  # PreToolUse 守護鉤子宣告 (Matcher: run_command)
├── hooks/
│   └── devops_guard.py         # 底層安全與文件守門 (Force-push, 機密, AGENTS/Doc 規範, Pre-push 測試)
├── rules/
│   └── github_release_standards.md # 發布規範、三層文件分工與供應鏈安全準則 (Trigger: model_decision)
├── agents/
│   └── devops-engineer/
│       └── agent.md            # DevOps 專業工位人設 (Model: flash, Subagent)
├── skills/
│   ├── github-repo-init/       # 零 CLI 依賴 REST API 建倉技能
│   ├── github-workflow-gen/    # 標準雙軌 CI/CD（含文件與 AI 指引檢查）生成器技能
│   ├── github-readme-gen/      # 標準 README 門面與專案架構文件生成器技能
│   ├── github-docs-guard/      # 跨工具 AGENTS.md / CLAUDE.md / docs / README 三層稽核與生成技能
│   └── github-release-manager/ # 版本發布管理與 SHA-256 校驗技能
├── install.sh                  # 一鍵全域 / 工作區 / 軟連結安裝腳本
└── run_tests.py                # 統一多模組單元測試驅動器
```

---

## 功能特性 (Key Features)

### 1. 零 CLI 依賴建倉與 `.gitignore` 基線同步 (`github-repo-init`)
- 直接解析本機 `~/.config/gh/hosts.yml` 或環境變數 `GITHUB_TOKEN`，直連 GitHub REST API 建立倉庫。
- 自動初始化本地倉庫（`git init -b main`）、建立完整預設 `.gitignore`（涵蓋機密憑證、Python 快取 `__pycache__/`, `*.py[cod]`, `*$py.class`, `.pytest_cache/`、`*.log`、`.agents/logs/`、`CLAUDE.local.md`）並綁定 `origin`。
- 支援離線執行 `--sync-gitignore`，安全替既有倉庫補齊缺少的預設保護規則而不覆蓋自訂內容。

### 2. 雙軌測試與開源 Release 流水線 (`github-workflow-gen`)
- 嚴格落實「單元測試（Unit Tests）前置，再執行業務規範（Validate Standards）」的防禦哲學，並內建 `Verify No Tracked Caches or Logs`（`git ls-files`）快取／日誌防線。
- 自動打包發布資產（排除 `__pycache__`、`*.pyc`、`.pytest_cache`、`.agents/logs`），動態生成相容 `sha256sum -c` 的 `.tar.gz.sha256` 數位指紋檔案。
- 動態提取雙標籤間 Commit 清單，徹底解決無 PR 時 Release 說明空洞的 GitHub 官方缺陷。

### 3. 標準 README 門面與跨工具文件守護 (`github-readme-gen` / `github-docs-guard`)
- `github-readme-gen` 自動掃描 `plugin.json`、`git remote origin`、`rules/`、`skills/`、`agents/`、`docs/`、`AGENTS.md` / `CLAUDE.md` 與測試入口生成標準 `README.md`。
- `github-docs-guard` 依據 OpenAI `AGENTS.md` 開放標準、Claude Code `CLAUDE.md` 與 Antigravity 規範，稽核 `AGENTS.md`（禁 Frontmatter、`<= 24KB`、大寫檔名）、`docs/` 斷鏈與 `README.md` 佔位符，並可一鍵生成根目錄 `AGENTS.md`（含 `@AGENTS.md` Claude 橋接）。

### 4. 發布全流程管理 (`github-release-manager`)
- 提供 `notes`、`hash`、`tag` 三合一發布輔助 CLI。
- 建立 Tag 前嚴格預檢 Working Tree 狀態與 `git ls-files`（確認無殘留追蹤之快取或日誌檔），防範 Dirty 或污染狀態誤發 Tag。

### 5. 底層硬性安全與文件守門 (`PreToolUse Hook`)
- **Force Push 零容忍**：硬性阻斷 `git push --force` / `-f` / `--force-with-lease`，守護遠端協作歷史。
- **機密外洩防護**：提交（`git commit`）與推送（`git push`）前主動掃描暫存區，攔截 `.env`、私鑰、GitHub Token 洩漏及 `.gitignore` 保護弱化。
- **快取與日誌硬阻斷**：`git commit`（暫存區新增／修改）與 `git push`（待推範圍＋`HEAD` 已追蹤清單）偵測到 `__pycache__/`、`*.py[cod]`、`*$py.class`、`.pytest_cache/`、`*.log`、`.agents/logs/` 立即 `deny`，同時放行 `git rm --cached` 清理提交。
- **AI 指引與文件同步守門**：攔截提示 `Agents.md` 錯誤大小寫、誤加 Frontmatter、`CLAUDE.local.md` 誤提交，並於結構性推送未更新文件時提醒確認。
- **Pre-Push 單元測試守門**：在推送（`git push`）前自動執行本地單元測試，測試未全綠前阻斷推送。

---

## 零 Hardcode 動態路徑解析協議

本外掛全面遵循 Antigravity 雙層動態路徑解析標準（優先載入工作區本地安裝，若無則回退全域外掛），嚴禁硬編碼任何個人本機路徑：

```bash
PLUGIN_ROOT="$([ -d .agents/plugins/github-devops ] && echo .agents/plugins/github-devops || echo ~/.gemini/config/plugins/github-devops)"

# 調用建倉技能或離線補齊 .gitignore 基線
python3 "$PLUGIN_ROOT/skills/github-repo-init/scripts/repo_ctl.py" --name <repo-name>
python3 "$PLUGIN_ROOT/skills/github-repo-init/scripts/repo_ctl.py" --sync-gitignore --dir .

# 注入雙軌 CI/CD 流水線
python3 "$PLUGIN_ROOT/skills/github-workflow-gen/scripts/workflow_gen.py"

# 自動生成標準 README.md
python3 "$PLUGIN_ROOT/skills/github-readme-gen/scripts/readme_gen.py" --target .

# 稽核或初始化跨工具 AGENTS.md / docs / README
python3 "$PLUGIN_ROOT/skills/github-docs-guard/scripts/doc_audit.py" --target . --strict

# 版本發布管理
python3 "$PLUGIN_ROOT/skills/github-release-manager/scripts/release_helper.py" tag v1.0.0 --push
```

---

## 單元測試驗證 (Unit Tests)

開發指引與規範細節請參閱 [docs/development.md](docs/development.md)。本外掛具備完整的白箱單元測試覆蓋：

```bash
python3 run_tests.py
```

測試涵蓋：
- Force Push 與正規表達式單詞邊界攔截。
- 暫存區敏感檔案名稱與 Token 正則掃描。
- Pre-Push 本地單元測試成功放行與失敗阻斷。
- GitHub Token 提取與本地 Git Remote 綁定機制。
- CI 流水線模板結構與關鍵步驟完整性。
- SHA-256 計算、標準雙空格校驗檔生成與 Git Tag 生命週期管理。

---

## 安裝指南 (Installation)

```bash
# 全域安裝（預設複製至 ~/.gemini/config/plugins/github-devops）
./install.sh --global

# 開發模式軟連結安裝
./install.sh --global --symlink

# 僅安裝至當前專案工作區（.agents/plugins/github-devops）
./install.sh --workspace
```

---

## License

本專案採用 [MIT License](LICENSE) 開源授權。
