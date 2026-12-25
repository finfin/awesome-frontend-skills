# Contributing

[English](#contributing) | [繁體中文](#貢獻指南)

Thanks for suggesting a skill! These rules apply to new submissions.

## Requirements

A submission must meet all of these:

1. It is a public, non-archived GitHub repo with a real `SKILL.md` and an OSI-approved open source license. Source-available licenses such as FSL and BSL do not count.
2. It is mainly for frontend development.
3. `npx skills add <owner/repo> --list` finds the skill, and its name matches the `name` in the `SKILL.md` frontmatter.
4. The repo has been public for at least 30 days, **and** has either 100+ stars or about 1,000+ weekly installs on [skills.sh](https://skills.sh).
5. It is not locked behind payment. If it needs an account, MCP server or external service, the description says so.

## Format

- One repo per PR, at most one row, added to both `README.md` and `README-zh-TW.md`.
- Describe what it does in one sentence, without marketing language.
- Use 🔺 Official only if the framework's or tool's own org owns the repo. Official repos must still meet requirement 4.
- Self-submissions are welcome. Disclose your affiliation in the PR.

Example row:

```markdown
| [owner/repo](https://github.com/owner/repo) | `skill-name` — Builds accessible React forms with schema validation | `npx skills add owner/repo --skill skill-name` |
```

## Review

- Meeting the rules does not guarantee inclusion.
- PRs below the bar are closed. You may resubmit once the repo meets it.
- Unmaintained entries may be removed.

---

# 貢獻指南

感謝你推薦技能！以下規則適用於新的投稿。

## 必要條件

投稿必須符合以下所有條件：

1. 是公開且未封存的 GitHub 儲存庫，內含真正的 `SKILL.md` 與 OSI 認可的開源授權。FSL、BSL 這類 source-available 授權不算。
2. 主要用於前端開發。
3. `npx skills add <owner/repo> --list` 找得到該技能，且名稱與 `SKILL.md` frontmatter 的 `name` 一致。
4. 儲存庫已公開至少 30 天，**而且**有 100 顆以上的星星，或在 [skills.sh](https://skills.sh) 上每週約 1,000 次以上的安裝。
5. 不需付費才能使用。若需要帳號、MCP 伺服器或外部服務，必須在說明中註明。

## 格式

- 每個 PR 只收一個儲存庫、最多一列，並同時加到 `README.md` 與 `README-zh-TW.md`。
- 用一句話說明用途，不使用行銷用語。
- 只有儲存庫屬於該框架或工具的官方組織時，才能標示 🔺 官方。官方儲存庫仍須符合必要條件第 4 點。
- 歡迎投稿自己的作品，請在 PR 中揭露你與該專案的關係。

範例：

```markdown
| [owner/repo](https://github.com/owner/repo) | `skill-name` — 建立具備 schema 驗證的無障礙 React 表單 | `npx skills add owner/repo --skill skill-name` |
```

## 審查

- 符合規則不代表一定會收錄。
- 未達標準的 PR 會關閉，達到標準後可以重新投稿。
- 不再維護的項目可能會被移除。
