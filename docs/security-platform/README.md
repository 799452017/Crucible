# Crucible — 软件供应链安全 Agent 平台

> 代号 **Crucible**（坩埚）— 代码在烈火中淬炼，漏洞被分离。

CodePilot 改造为软件供应链安全 Agent 平台（代号 Crucible）的全套文档。

**AI 须知：修改或新增文件后更新下方索引；检索本目录前先读此文件。**

## 文档结构

```
docs/security-platform/
  README.md                 — 本文件（索引）
  research/
    prd.md                  — 产品需求文档（PRD）
  handover/
    architecture.md         — 技术设计文档（架构、数据模型、集成方案）
  exec-plans/
    exec-plan.md            — 研发执行计划（分阶段任务清单）
```

## 索引

| 文件 | 面向 | 内容 |
|------|------|------|
| [research/prd.md](research/prd.md) | 产品决策者 | 产品定位、用户场景、功能清单（P0/P1/P2）、验收标准、风险、竞品对比 |
| [handover/architecture.md](handover/architecture.md) | 架构师/开发者 | 系统架构、数据流、CodePilot 集成映射、设计决策、SQLite schema、类型定义、MCP 工具、API 路由、UI 组件 |
| [exec-plans/exec-plan.md](exec-plans/exec-plan.md) | 开发者 | Phase -1 ~ Phase 3 文件级任务清单、每 Phase 验收标准、决策日志 |
