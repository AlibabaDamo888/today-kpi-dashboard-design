---
name: kpi-dashboard-design
description: "设计 KPI 看板：选指标（MRR、流失、LTV/CAC 等）、定层级与刷新频率、选图表、设告警阈值与排障路径。用户说「设计一个 KPI 看板」时用。"
metadata:
  version: "today.1"
  today:
    category: data
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# kpi-dashboard-design（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：要做管理层指标看板
- **用**：做运维/服务健康大屏
- **用**：不知道盯哪些指标
- **不用**：一次性数据分析
- **不用**：数据管道搭建

## 怎么做

1. 定看板读者与用途（决策？监控？排障？）。
2. 选指标：北极星 + 3–5 个驱动指标；给每个定义公式、口径、目标。
3. 排层级：总览 → 拆解 → 明细；定刷新频率。
4. 选图型与告警阈值；写排障路径（指标异常时先看哪）。

## 规则

- 每个指标必须有公式和口径，不写「活跃用户」这种模糊词。
- 一屏不超过 7–9 个主要指标。
