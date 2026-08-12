---
name: git-workflow
description: 開發專案的版本控制規則 — 分支命名、Conventional Commits 提交訊息、SemVer 版本標籤、.gitignore 與合併規範。凡是要建立 commit、開分支、下 tag、初始化 git repo、發布版本,或使用者提到「版控」「commit」「分支」「branch」「版本號」「發版」「merge」時,務必先讀取本 skill 並遵循其中規則,不要用預設習慣自行發揮。
---

# 版本控制規則(Git Workflow)

所有專案的 git 操作一律遵循本規則。目的:讓任何人(或任何 AI session)打開 repo 的歷史紀錄,都能快速理解每個變更的意圖與範圍。

## 前置檢查:確保 repo 已初始化

在任何專案目錄開始開發工作時,先確認該目錄是否已在版控之下(`git rev-parse --git-dir` 或檢查 `.git` 是否存在)。**若尚未初始化,直接自動執行 `git init` 並依下方規則建立 `.gitignore`,不需先徵詢使用者** — 沒有版控的開發工作是不被接受的狀態。初始化後在回報中告知使用者即可。

## 分支策略

- `main`:永遠保持可運作狀態。不直接在 main 上開發,不 force push。
- 開發分支從 main 分出,命名格式為 `<type>/<簡短描述>`,描述用小寫英文與連字號:
  - `feature/user-login` — 新功能
  - `fix/timezone-offset` — 錯誤修正
  - `hotfix/payment-crash` — 上線環境緊急修正
  - `refactor/split-api-module` — 重構
  - `docs/api-reference` — 純文件變更
- 分支存活時間越短越好;一個分支只做一件事,做完就合併並刪除。

## Commit 訊息規範(Conventional Commits)

格式:

```
<type>(<scope>): <主旨>

<內文:說明「為什麼」改,而不是「改了什麼」>
```

- **type** 固定使用:`feat`、`fix`、`docs`、`style`、`refactor`、`perf`、`test`、`build`、`ci`、`chore`
- **scope** 選填,標示影響範圍(模組名、子系統名)
- **主旨**:50 字以內,祈使句,結尾不加句號。中英文皆可,但同一個 repo 保持一致
- **內文**:程式碼本身已經說明「改了什麼」,commit 內文要補的是程式碼看不出來的資訊 — 動機、取捨、副作用
- 破壞相容性的變更,在 type 後加 `!`(例:`feat!: ...`),並在內文以 `BREAKING CHANGE:` 開頭說明

**範例:**

```
feat(auth): 加入 JWT 登入驗證

原本的 session 機制無法支援多台伺服器水平擴展,
改用 JWT 讓驗證狀態不落地。
```

```
fix(report): 修正月報表跨時區日期偏移一天的問題
```

一個 commit 只包含一個邏輯變更。「順手」改到的無關內容,拆成另一個 commit。

## 版本號與 Tag(SemVer)

- 版本格式 `MAJOR.MINOR.PATCH`(例 `1.4.2`),tag 加 `v` 前綴:`v1.4.2`
  - **MAJOR**:破壞相容性的變更
  - **MINOR**:向下相容的新功能
  - **PATCH**:向下相容的錯誤修正
- 發版時機:功能合併回 main 並確認可運作後,在 main 上下 tag,同時更新 CHANGELOG.md(格式見 project-docs skill)
- `1.0.0` 之前(`0.x.y`)視為開發中,API 可隨時變動

## .gitignore 基本要求

每個專案初始化時就要有 .gitignore,至少涵蓋:

- 依賴目錄:`node_modules/`、`venv/`、`.venv/`、`vendor/`
- 建置產物:`dist/`、`build/`、`*.pyc`、`__pycache__/`
- 環境與秘密:`.env`、`.env.*`、`*.local`、憑證與金鑰檔
- 編輯器與系統:`.DS_Store`、`.idea/`、`.vscode/`(除非團隊共享設定)
- 大型二進位檔不進 git;真有需要用 Git LFS

## 合併與審查

- 合併回 main 前,先確認:程式可執行、測試通過、文件已同步更新
- 合併方式優先用 squash merge,讓 main 的歷史保持一條線、一個 commit 對應一個完整變更
- 合併訊息沿用 Conventional Commits 格式

## 絕對禁止

這幾件事造成的損害難以復原,任何情況下都不做:

- 把密碼、API key、token、個資 commit 進 repo(進了歷史就等於外洩,必須立刻輪替金鑰)
- 對 main 或任何共享分支 force push
- 用 `git add .` 盲目加入未檢視過的檔案 — commit 前一律先 `git status` 與 `git diff` 確認內容
