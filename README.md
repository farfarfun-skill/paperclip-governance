# FarFarFun Paperclip Governance

面向 Codex 的 Paperclip 平台专属治理 Skill 集合：执行隔离与任务协调心跳。

## Skills

| Skill | 能力 |
| --- | --- |
| [`isolate-paperclip-work`](skills/isolate-paperclip-work/SKILL.md) | 隔离 Paperclip 上下文，保护服务本身不被修改或停止，将核心门禁和 Agent 新权限申请形成可审计的董事会审批卡 |
| [`paperclip-task-coordinator`](skills/paperclip-task-coordinator/SKILL.md) | 按任务和 Agent 维度生成未完成工作报表，校正状态与依赖，并拉起下一批可执行任务 |

这两个 skill 常与 [`farfarfun-skill/project-manager`](https://github.com/farfarfun-skill/project-manager) 仓库中的 `project-manager`（跨角色交付/阶段门禁）和 `project-structure-governance`（仓库结构治理）配合使用；在 Paperclip 场景里通常需要同时安装这两个仓库。

## Requirements

- Codex
- Python 3.12
- Git

## Install

```bash
git clone https://github.com/farfarfun-skill/paperclip-governance.git
cd paperclip-governance

mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
for skill in skills/*; do
  ln -s "$(pwd)/$skill" "${CODEX_HOME:-$HOME/.codex}/skills/$(basename "$skill")"
done
```

链接命令在同名 Skill 已存在时会失败，不会覆盖现有安装。更新仓库后，符号链接会继续指向最新工作树。

## Quick Start

在 Codex 中直接说明要使用的 Skill：

```text
Use $isolate-paperclip-work before changing files for this Paperclip assignment.
Use $paperclip-task-coordinator to report unfinished work by task and agent, then wake executable tasks.
```

Paperclip 内部 Agent 应先使用 `isolate-paperclip-work` 建立执行边界，再按需使用 `farfarfun-skill/project-manager` 仓库的 `project-structure-governance` 检查仓库结构、`project-manager` 检查当前生命周期阶段的产物质量。

## Validation

```bash
(cd skills/isolate-paperclip-work && python3 -m unittest discover -s tests -v)
(cd skills/paperclip-task-coordinator && python3 -m unittest discover -s tests -v)
```

完整项目背景见 [`docs/project/project-overview.md`](docs/project/project-overview.md)。
