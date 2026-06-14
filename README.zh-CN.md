# ai-prod-check

语言： [English](./README.md) | 中文

> 这是一个决策仓库，不是活跃产品构建；它用于吸收、拒绝想法，或将想法路由回已经发布的 Safe Agent Operations 工具。

AI 应用生产就绪检查，但暂缓为独立产品，仅沉淀规则和文章。

## 状态

`v0.1.0` - deferred decision 和 candidate-routing repository。

## 目的

保留有价值的 readiness 想法，但不创建浅层泛 checklist 产品。

## 第一生产化表面

Decision log 和 candidate rule backlog：后续流入 `mcp-audit`、`agent-pr-evidence`、`agent-failure-packet` 或文章。

v0.1.0 明确不做 standalone CLI。

## 必要证据

- rule candidates
- article candidates
- defer/merge decisions
- evidence requirements

## 决策

除非出现重复用户证据，证明需要一个狭窄、证据驱动的 checker，否则 `ai-prod-check` 不应成为独立产品。当前候选项通过 [Defer Decision](./docs/defer-decision.md)、[Candidate Backlog](./docs/candidate-backlog.md) 和 [Review Runbook](./docs/review-runbook.md) 分流。

新想法应分类为 `absorb`、`article`、`watch` 或 `reject`。

## 非目标

- not a standalone checklist product now
- not a broad AI platform scanner
- not a shallow scorecard

## OPT 运行模型

本项目通过 [ops/opt-overlay.md](./ops/opt-overlay.md) 引用共享 One Person Team 工作流。项目自己的约束放在 [ops/constraints](./ops/constraints)，可演进 skill 放在 [ops/skills](./ops/skills)。

## 暂缺输入

需要用户或真实世界数据补充的内容记录在 `../x-one-skipped-inputs.md`，不阻塞基础建设。

## 文档

- [产品基础](./docs/product-foundation.md)
- [Defer Decision](./docs/defer-decision.md)
- [Governance Contract](./docs/governance-contract.md)
- [Candidate Backlog](./docs/candidate-backlog.md)
- [Review Runbook](./docs/review-runbook.md)
- [OPT Overlay](./ops/opt-overlay.md)
- [生产约束](./ops/constraints/production.md)
- [主入口约束](./ops/constraints/main-entry.md)
- [Skill 演进](./ops/skills/evolution.md)
