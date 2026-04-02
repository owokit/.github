# organization .github

这个仓库是组织级公共源仓库，集中存放可复用的技能和 GitHub 模板。

## 目录结构

- `ai-skills/`: 组织级 Codex skills 源文件
- `.github/ISSUE_TEMPLATE/`: GitHub issue 模板
- `.github/pull_request_template.md`: GitHub pull request 模板

## 使用约定

- `ai-skills/` 下的内容作为组织级 skills 的唯一源头。
- `.github/ISSUE_TEMPLATE/` 下的内容作为组织级 issue 模板的唯一源头。
- `.github/pull_request_template.md` 作为组织级 PR 模板的唯一源头。

## 同步原则

- 下游仓库优先通过 subtree 或同步脚本消费本仓库内容。
- 仓库内文件落位必须保持 GitHub 识别规则，不得平铺到根目录替代模板目录。
