# 项目说明

> 固定路径：`docs/project/project-overview.md`

## 基本信息

- 项目名称：FarFarFun Paperclip Governance
- 项目简介：面向 Codex 的 Paperclip 平台专属治理 Skill 集合
- 项目负责人：FarFarFun
- 代码仓库：https://github.com/farfarfun-skill/paperclip-governance

## 应用清单

<!-- project-structure:applications:start -->
| 应用 | 路径 | 技术 Profile | Owner | 用途 |
| --- | --- | --- | --- | --- |
| 无（单应用仓库） | - | - | - | - |
<!-- project-structure:applications:end -->

## 项目目标

- 隔离 Paperclip 内部 Agent 的执行边界，保护服务本身不被修改或停止。
- 将核心门禁和 Agent 新权限申请转化为可审计的董事会审批卡。
- 按任务和 Agent 维度生成未完成工作报表，校正状态与依赖，并拉起具备合法执行路径的任务。

## 项目范围

### 范围内

- Paperclip 执行隔离、上下文范围管控。
- Paperclip 任务协调心跳：未完成工作报表、依赖校正、任务唤醒。

### 范围外

- 通用项目生命周期治理（见 `farfarfun-skill/project-manager` 仓库）。
- 服务发布、Bash 生命周期脚本、多仓库子模块编排规范（见 `farfarfun-skill/service-governance` 仓库）。
- 代替产品、技术、测试或发布负责人作最终业务决策。

## 重要约定

- `skills/` 是本仓库的核心交付区域，每个直接子目录对应一个独立 Skill。
- Skill 指令保持精简；详细规则、模板和确定性工具分别放在 `references/`、`assets/` 和 `scripts/`。
- 所有变更必须通过单元测试、仓库结构自检和 Skill 元数据校验。

## 技术与运行环境

- 主要技术栈：Markdown、Python 3.12、YAML、GitHub Actions
- 开发环境：支持 Python 3.12 和 Git 的本地环境
- 测试环境：Python `unittest`
- 生产环境：由 Codex 从已安装的 Skill 目录读取并执行

## 相关文档

- 项目入口：`README.md`
- 项目结构索引：`.project-structure.json`
- Agent 工作隔离：`skills/isolate-paperclip-work/SKILL.md`
- 任务协调心跳：`skills/paperclip-task-coordinator/SKILL.md`

## 更新记录

| 日期 | 修改人 | 变更摘要 |
| --- | --- | --- |
| 2026-09-16 | FarFarFun | 从 `farfarfun--project-manager` 拆分为独立仓库，保留原始提交历史 |
