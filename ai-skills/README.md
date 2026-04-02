# 组织级 skills 源

这里存放组织级 Codex skills 的唯一源文件。

## 当前内容

- `organization-github-cli`
- `organization-github-issue-workflow`
- `organization-mainline-worktree`
- `organization-check-pr`
- `organization-docs-mcp-router`
- `organization-bilingual-programming`

## 目录约定

- 每个 skill 独立一个目录。
- skill 目录内保留 `SKILL.md`、`references/`、`agents/`、`scripts/` 等配套文件。
- 组织级源文件通过下游仓库的同步脚本或 subtree 引用消费。

## 说明

- 这个目录只是组织级 skills 的源头，不是生成后的安装产物。
- 需要下游仓库时，优先保持与这里一致的目录结构和命名。
