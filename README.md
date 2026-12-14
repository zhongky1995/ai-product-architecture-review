# AI 产品架构评审

一个用于 Codex 的独立技能。设计 AI 产品、替换模型或迁移 Agent 运行环境时，用同一项用户任务检查能力范围、决策权、成本和失败恢复。可用于方案评审，也可以结合现有实现和运行证据定位问题。

## 使用示例

> 使用 $ai-product-architecture-review 评估一次引擎迁移。用户只有几份零散资料，希望助手起草行动计划。对比迁移前后用户需要提供什么、AI 能主动完成什么、何时需要用户决定。如果任务中断，如何继续并避免重复操作？

有通用能力承诺的产品，还可以选一个预设模板之外的请求，检查限制来自交互、模型、工具还是实际授权。评审时按风险取舍，沿用已有验证材料。详见[技能说明](SKILL.md)。

## 安装

在目标目录尚不存在时，可以用以下命令安装到 macOS 或 Linux 的默认 Codex 技能目录。

```sh
git clone https://github.com/zhongky1995/ai-product-architecture-review.git ~/.codex/skills/ai-product-architecture-review
```

也可以下载 ZIP 后将解压目录命名为 `ai-product-architecture-review`，确认目录内直接包含 `SKILL.md` 和 `agents/openai.yaml`。打开新会话即可使用。已有本地修改时，请先比较差异。

## 仓库检查

GitHub Actions 在推送到 `main` 或提交合并请求时检查技能元数据、调用名、本地链接和常见敏感信息。CI 检查的是发布内容，具体产品行为需要结合实际任务验证。

本地可在已安装 PyYAML 的 Python 3.12 环境中运行 `python .github/check_skills.py`。检查读取 Git 跟踪的文件，使用技能无需安装此依赖。
