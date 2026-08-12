# Skill-Generator

集中管理開發用的 Claude Code skills。skill 本體放在本 repo 做版本控管,透過符號連結(symlink)安裝到 `~/.claude/skills/`,讓所有專案共用同一份規則。

## 收錄的 skills

| Skill | 用途 |
|-------|------|
| [git-workflow](skills/git-workflow/SKILL.md) | 版本控制規則:分支命名、Conventional Commits、SemVer、.gitignore、合併規範 |
| [project-docs](skills/project-docs/SKILL.md) | 文件規則:README、CHANGELOG、CLAUDE.md、ADR 的標準結構 |
| [project-kickoff](skills/project-kickoff/SKILL.md) | 新案件啟動流程:初始化版控、建立必備文件、首次 commit |
| [spec-first](skills/spec-first/SKILL.md) | 規格先行流程:新工作先寫 spec、經討論確認後才實作 |

## 安裝方式

```bash
mkdir -p ~/.claude/skills
for s in skills/*/; do ln -sfn "$(pwd)/$s" ~/.claude/skills/"$(basename "$s")"; done
```

安裝後,任何目錄下的 Claude Code session 都能讀取這些 skill。開新專案時說「開新專案」即會觸發 project-kickoff 流程。

## 維護方式

- 修改規則:直接編輯本 repo 內的 SKILL.md,commit 後所有專案立即生效(symlink 指向同一份檔案)
- 新增 skill:在 `skills/` 下建立 `<skill-name>/SKILL.md`,再執行一次上面的安裝指令
- 移除 skill:刪除 `~/.claude/skills/` 下對應的 symlink
