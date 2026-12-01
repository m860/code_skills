# 仓库

本仓库管理 agent 技能，全部放在 `skills/`，供 Cursor、OpenCode、Codex 等工具使用。

# 技能

- 目录名和 `name` 使用 `code-{名称}`，一律以 `code-` 开头。
- 本仓库技能必须通用：描述与正文不得绑定任何具体项目、产品或业务场景，必须足够抽象；不得写特定开发语言、框架、命令或工程目录。仓库已有约定就跟随；没有约定先问。
- 共性写在通用技能里。专用技能先读通用技能，只写自己的流程，不重复共性。

# 提交

细则见 `skills/code-git`；网络失败见 `skills/code-network`。摘要：

- 禁止自动提交。
- 只提交当前会话改动的文件。
- 提交信息遵循 Conventional Commits（Commitizen）。
- 推送或访问远程因网络失败时，按 `code-network` 用一次性 `http_proxy` / `https_proxy` 重试（不改 git 配置）。
