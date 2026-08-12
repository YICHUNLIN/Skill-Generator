---
name: project-kickoff
description: 新案件/新專案的標準啟動流程 — 初始化 git、建立 .gitignore 與必備文件(README、CHANGELOG、CLAUDE.md)、完成首次 commit。凡是使用者說「開新專案」「新案件」「建一個專案」「初始化專案」「幫我 setup」或在空目錄開始任何開發工作時,務必先讀取本 skill,並依序執行其中步驟;本 skill 會搭配 git-workflow 與 project-docs 兩個 skill 一起使用。
---

# 新案件啟動流程(Project Kickoff)

在任何新專案寫第一行程式之前,先完成這份流程。目的:讓每個案件從第一天就有一致的版控、文件與結構,之後接手的人(或 AI)不用猜規則。

## 步驟 0:載入配套規則

先讀取以下兩個 skill,後續步驟會用到其中的規範:

- **git-workflow**:分支、commit、版本號規則
- **project-docs**:README、CHANGELOG、CLAUDE.md 的標準結構
- **spec-first**:規格先行流程 — 專案啟動完成後的每一項開發工作,都要先寫 spec 經討論確認才實作

## 步驟 1:確認專案基本資訊

開工前先確認(使用者已提供的就不要重複問):

1. 專案名稱與一句話目的
2. 技術棧(語言、框架、執行環境版本)
3. 交付形式(網站、API、CLI 工具、函式庫⋯)

資訊不足時用合理預設值先建立,並在回報時說明所做的假設。

## 步驟 2:初始化版控

```bash
git init
```

依技術棧建立 `.gitignore`(必含項目見 git-workflow skill 的「.gitignore 基本要求」)。

## 步驟 3:建立必備文件

依 project-docs skill 的標準結構建立:

- `README.md` — 用已知的專案資訊填入,未定的段落留簡短佔位說明
- `CHANGELOG.md` — 建立 `[Unreleased]` 區段
- `CLAUDE.md` — 寫入專案目的、技術棧、開發指令

## 步驟 4:建立專案骨架

依技術棧建立最小可執行的目錄結構與進入點(例:`src/`、`tests/`、套件設定檔)。原則:

- 只建立這個專案「現在就需要」的結構,不要預先搭空目錄
- 套件管理檔(package.json、pyproject.toml⋯)版本從 `0.1.0` 開始

## 步驟 5:首次 commit

確認 `git status` 沒有不該進版控的檔案後:

```bash
git add -A
git commit -m "chore: 初始化專案架構"
```

## 步驟 6:回報

完成後向使用者回報:

1. 建立了哪些檔案與結構
2. 做了哪些假設(技術棧、版本、命名)
3. 建議的下一步 — 並提醒:接下來的第一項開發工作,依 spec-first 流程先寫 spec 討論

## 檢查清單

全部完成才算啟動完畢:

- [ ] git repo 已初始化,`.gitignore` 已就位
- [ ] README.md、CHANGELOG.md、CLAUDE.md 已依標準結構建立
- [ ] 專案骨架可執行(或至少結構完整)
- [ ] 首次 commit 完成,訊息符合 Conventional Commits
- [ ] 已向使用者回報假設與下一步
