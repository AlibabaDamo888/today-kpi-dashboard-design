# today-kpi-dashboard-design

```yaml
skill: kpi-dashboard-design
repo: https://github.com/AlibabaDamo888/today-kpi-dashboard-design
for: Today (todayai.cn) local skill
category: data
what: "设计 KPI 看板：选指标（MRR、流失、LTV/CAC 等）、定层级与刷新频率、选图表、设告警阈值与排障路径。"
use_when:
  - "要做管理层指标看板"
  - "做运维/服务健康大屏"
  - "不知道盯哪些指标"
not_for:
  - "一次性数据分析"
  - "数据管道搭建"
triggers:
  - "设计一个 KPI 看板"
  - "管理层看板放哪些指标"
  - "SaaS 该看什么指标"
  - "看板怎么排"
skill_path: ~/.today/skills/user/kpi-dashboard-design/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-kpi-dashboard-design.git ~/.today/skills/user/kpi-dashboard-design
commands:
  - "读 references/upstream-skill.md 的完整流程（wshobson/agents）"
input: "业务类型、读者与可用数据"
output: "看板方案（指标表、布局、图型、告警）"
runtime: "纯提示词"
upstream: https://github.com/wshobson/agents
upstream_stars: "44205"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [wshobson/agents](https://github.com/wshobson/agents)（2026-12-28：44205 ★ · MIT · 最近更新 2026-12-28）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-kpi-dashboard-design.git ~/.today/skills/user/kpi-dashboard-design
```

「给我们 SaaS 设计一个给 CEO 看的看板」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/details.md
references/upstream-skill.md
```

## 致谢

- 上游：[wshobson/agents](https://github.com/wshobson/agents)

## 许可证

MIT，见 `LICENSE`。
