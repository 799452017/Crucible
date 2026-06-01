# Crucible — 软件供应链安全 Agent 平台执行计划

> 代号 **Crucible**（坩埚）— 代码在烈火中淬炼，漏洞被分离。
> 创建时间：2026-06-01
> 最后更新：2026-06-01

## 状态

| Phase | 内容 | 状态 | 备注 |
|-------|------|------|------|
| Phase -1 | 导航收敛与安全入口新增 | 📋 待开始 | |
| Phase 0 | 调研 POC（SAST 引擎验证、漏洞库 API 对接、schema 设计） | 📋 待开始 | |
| Phase 1 | MVP（SCA + SAST(JS/TS) + Secret + 仪表盘 + Agent 研判） | 📋 待开始 | |
| Phase 2 | 完整功能（SAST 扩展 + AI 分诊 + 修复闭环 + SBOM + 策略） | 📋 待开始 | |
| Phase 3 | 高级功能（IaC + Git 历史 + Go SAST + CI 集成） | 📋 待开始 | |

## 决策日志

- 2026-06-01: 产品定位确定为混合模式 — 保留 AI Agent 聊天核心 + MCP/Skills，安全扫描作为主功能，Bridge/Media 导航隐藏但代码保留
- 2026-06-01: SAST 引擎确定采用混合方案 — Semgrep 子进程 + 自研规则 + AI 研判
- 2026-06-01: 漏洞库通过用户现有 REST API 直接集成，不经过 MCP 包装
- 2026-06-01: 数据存储使用同一 SQLite（WAL 模式），不拆分数据库
- 2026-06-01: Semgrep 作为子进程 spawn（非 MCP server），匹配 CodePilot 现有 CLI 工具模式
- 2026-06-01: AI 分诊在扫描完成后批量执行，不在扫描过程中逐条调用

## 文档索引

- 产品需求：[research/prd.md](../research/prd.md)
- 技术设计：[handover/architecture.md](../handover/architecture.md)

---

## Phase -1: 导航收敛与安全入口新增

### 目标

在不删除现有模块代码的前提下，将主导航收敛，新增 Security 入口，为后续安全功能开发做好 UI 准备。

### 改动清单

| 文件 | 改动 |
|------|------|
| `src/components/layout/NavRail.tsx` | 新增 Security 导航项（Shield icon），Gallery/Bridge 导航项隐藏（注释或条件渲染，不删除代码） |
| `src/i18n/en.ts` | 新增 `nav.security` 英文键 |
| `src/i18n/zh.ts` | 新增 `nav.security` 中文键 |
| `src/app/security/page.tsx` | 创建占位页面（"安全工作台 — 即将上线"） |

### 不做的事

- 不删除 Bridge/Media 相关代码（保留向后兼容，后续独立决策）
- 不修改 `package.json` 依赖
- 不修改 `db.ts` 表结构
- 不修改 `claude-client.ts` MCP 注册

### 验收标准

- [ ] `npm run test` 通过（typecheck + 单元测试）
- [ ] `npm run dev` 启动正常，导航栏显示 Security 入口
- [ ] 点击 Security 导航可访问占位页面
- [ ] Gallery/Bridge 入口不可见但代码未删除
- [ ] 其他功能（聊天、设置等）无回归

---

## Phase 0: 调研 POC

### 目标

验证关键技术假设，产出可执行的技术方案。

### 任务清单

#### 0.1 SAST 引擎 POC

- [ ] 验证 Semgrep 在 Windows 上的安装和执行
- [ ] 测试 `semgrep scan --config auto --json --quiet` 输出格式
- [ ] 在一个 TS/JS 项目上运行，确认输出字段映射
- [ ] 测试 Semgrep 的 `--jobs` 并发参数效果
- [ ] 验证自定义 `.semgrep.yml` 规则加载
- [ ] 测量 1000+ 文件项目的扫描耗时

产出：`docs/research/semgrep-poc-report.md`

#### 0.2 漏洞库 API 对接

- [ ] 确认 API 端点、认证方式、请求/响应格式
- [ ] 测试批量查询接口（100 个包一批）
- [ ] 确认返回字段映射（CVE ID、严重性、影响版本、修复版本）
- [ ] 测试错误处理（超时、429、5xx）
- [ ] 设计 PURL/CPE 映射策略

产出：`docs/research/vuln-api-integration.md`

#### 0.3 Schema 设计确认

- [ ] 确认 8 张新表的字段定义（参见技术设计文档第 4 节）
- [ ] 确认与现有 db.ts 的集成方式
- [ ] 测试 `CREATE TABLE IF NOT EXISTS` 在已有数据库上的幂等性
- [ ] 设计索引策略

产出：schema SQL 脚本（用于 Phase 1 实现）

### 验收标准

- [ ] Semgrep 在 Windows 上可正常执行并输出 JSON
- [ ] 漏洞库 API 可正常调用并返回结构化数据
- [ ] Schema SQL 可在现有数据库上无错执行

---

## Phase 1: MVP — 核心扫描 + 仪表盘

### 目标

最短路径形成可用闭环：注册项目 -> 扫描 -> 查看结果 -> Agent 研判。

### 1.1 数据层

| 步骤 | 文件 | 改动 |
|------|------|------|
| 新增类型 | `src/types/index.ts` | 添加 ScanProject, ScanJob, ScanFinding, ScanFix 等类型定义 |
| 新增表 | `src/lib/db.ts` | 在 initDb() 中添加 8 张新表（scan_projects, scan_jobs, scan_findings, scan_fixes, scan_sbom_components, scan_sbom_dependencies, scan_ignore_rules, scan_policies） |
| 新增 CRUD | `src/lib/db.ts` | 每张表的 createX, getX, updateX, deleteX, listX 函数 |

CRUD 函数清单：

```
// scan_projects
createScanProject, getScanProject, listScanProjects, updateScanProject, deleteScanProject

// scan_jobs
createScanJob, getScanJob, listScanJobs, updateScanJob, deleteScanJob, getLatestJobForProject

// scan_findings
createScanFinding, getScanFinding, listScanFindings, updateScanFinding, bulkUpdateFindings,
getFindingsCountBySeverity, getFindingsCountByStatus

// scan_fixes
createScanFix, getScanFix, listScanFixesByFinding, updateScanFix

// scan_sbom_components
createScanSbomComponent, listScanSbomComponents, getScanSbomComponent

// scan_sbom_dependencies
createScanSbomDependency, listScanSbomDependencies

// scan_ignore_rules
createScanIgnoreRule, listScanIgnoreRules, deleteScanIgnoreRule, isFindingSuppressed

// scan_policies
createScanPolicy, listScanPolicies, updateScanPolicy, deleteScanPolicy
```

### 1.2 扫描引擎

| 文件 | 职责 | 依赖 |
|------|------|------|
| `src/lib/scan/scan-utils.ts` | 文件遍历、语言检测、severity 映射 | fs, path |
| `src/lib/scan/manifest-parser.ts` | 解析 lockfile/manifest，返回依赖列表 | fs, yaml(for pnpm) |
| `src/lib/scan/vuln-provider.ts` | VulnProvider 接口 + provider 注册 | — |
| `src/lib/scan/vuln-api-client.ts` | 漏洞库 HTTP 客户端（实现 VulnProvider） | fetch, settings, vuln-provider |
| `src/lib/scan/sca-scanner.ts` | SCA 扫描编排 | manifest-parser, vuln-api-client, db |
| `src/lib/scan/secret-scanner.ts` | 密钥检测（正则 + 熵） | fs, scan-utils |
| `src/lib/scan/semgrep-runner.ts` | Semgrep 子进程执行 + JSON 输出解析（JS/TS 最小 SAST） | child_process, scan-utils |
| `src/lib/scan/scan-executor.ts` | 主编排器（复用 job-executor 模式） | sca-scanner, secret-scanner, semgrep-runner, db |

依赖关系：
```
scan-executor.ts
  ├── sca-scanner.ts
  │     ├── manifest-parser.ts
  │     └── vuln-api-client.ts
  │           └── vuln-provider.ts (接口)
  ├── secret-scanner.ts
  │     └── scan-utils.ts
  ├── semgrep-runner.ts
  │     └── scan-utils.ts
  └── db.ts (CRUD)
```

### 1.3 安全 MCP 服务器

| 文件 | 职责 |
|------|------|
| `src/lib/scan/security-mcp.ts` | MCP 服务器，暴露 10 个安全工具 |

修改 `src/lib/claude-client.ts`：在 MCP 注册区域添加 security MCP server（keyword gate）。

### 1.4 API 路由

| 文件 | 方法 | 功能 |
|------|------|------|
| `src/app/api/scan/projects/route.ts` | GET/POST | 项目列表/创建 |
| `src/app/api/scan/projects/[id]/route.ts` | GET/PUT/DELETE | 项目 CRUD |
| `src/app/api/scan/jobs/route.ts` | GET/POST | 任务列表/创建+启动 |
| `src/app/api/scan/jobs/[id]/route.ts` | GET/DELETE | 任务详情/删除 |
| `src/app/api/scan/jobs/[id]/progress/route.ts` | GET | SSE 进度流 |
| `src/app/api/scan/findings/route.ts` | GET | 漏洞列表（过滤） |
| `src/app/api/scan/findings/[id]/route.ts` | GET/PATCH | 漏洞详情/更新状态 |
| `src/app/api/scan/findings/bulk/route.ts` | POST | 批量操作 |
| `src/app/api/scan/ignore-rules/route.ts` | GET/POST/DELETE | 忽略规则 CRUD |

### 1.5 UI 页面

| 文件 | 功能 |
|------|------|
| `src/app/security/page.tsx` | 仪表盘 |
| `src/app/security/projects/page.tsx` | 项目列表 |
| `src/app/security/projects/[id]/page.tsx` | 项目详情 |
| `src/app/security/scans/page.tsx` | 扫描历史 |
| `src/app/security/scans/[id]/page.tsx` | 扫描详情（SSE 进度） |
| `src/app/security/vulnerabilities/page.tsx` | 漏洞浏览器 |
| `src/app/security/vulnerabilities/[id]/page.tsx` | 漏洞详情 |

### 1.6 UI 组件

| 文件 | 功能 |
|------|------|
| `src/components/security/DashboardStats.tsx` | 概览卡片 |
| `src/components/security/VulnTrendChart.tsx` | 趋势图（recharts） |
| `src/components/security/ScanProgressCard.tsx` | 扫描进度 |
| `src/components/security/ProjectCard.tsx` | 项目卡片 |
| `src/components/security/FindingTable.tsx` | 漏洞列表 |
| `src/components/security/FindingDetail.tsx` | 漏洞详情 |
| `src/components/security/SeverityBadge.tsx` | 严重性标签 |
| `src/components/security/ScanConfigForm.tsx` | 扫描配置 |
| `src/components/security/IgnoreRuleDialog.tsx` | 忽略规则对话框 |

### 1.7 Hooks

| 文件 | 功能 |
|------|------|
| `src/hooks/useScanProjects.ts` | 项目 CRUD |
| `src/hooks/useScanJobs.ts` | 扫描任务管理 |
| `src/hooks/useFindings.ts` | 漏洞列表 |
| `src/hooks/useScanProgress.ts` | SSE 进度订阅 |

### 1.8 设置 & i18n & 导航

| 文件 | 改动 |
|------|------|
| `src/app/api/settings/app/route.ts` | ALLOWED_KEYS 新增 5 个 scan_* 键 |
| `src/i18n/en.ts` | 新增 security.* 系列英文键 |
| `src/i18n/zh.ts` | 新增 security.* 系列中文键 |
| `src/components/layout/NavRail.tsx` | 新增 Security 导航项（Shield icon） |

### 验收标准

- [ ] 注册项目后可触发 SCA 扫描，仪表盘展示 findings
- [ ] SAST 扫描通过 Semgrep 子进程执行，支持 JS/TS，结果出现在 findings 中
- [ ] Secret 扫描可发现硬编码密钥
- [ ] 漏洞列表支持按 severity/status/scan_type 过滤
- [ ] 漏洞详情页展示文件位置、代码片段、CVE 编号
- [ ] Agent 在聊天中可通过 MCP 工具回答安全问题
- [ ] 扫描进度通过 SSE 实时推送
- [ ] 支持标记误报、接受风险等状态流转
- [ ] 忽略规则可创建并生效
- [ ] i18n 中英文全覆盖
- [ ] `npm run test` 通过

---

## Phase 2: 完整功能 — SAST 扩展 + AI 分析 + SBOM

### 目标

扩展 SAST 语言覆盖，引入 AI 智能分诊和修复闭环，SBOM 导出，策略引擎。

### 2.1 SAST 语言扩展

Phase 1 已实现 `semgrep-runner.ts`（JS/TS），Phase 2 扩展至 Python/Java：
- 添加 Python/Java 的 `.semgrep.yml` 自定义规则
- 验证 Python/Java 项目的 Semgrep 扫描输出映射
- 更新 `scan_semgrep_rules_path` 设置支持自定义规则目录

修改 `src/app/api/settings/app/route.ts`：ALLOWED_KEYS 新增 `scan_semgrep_path`, `scan_semgrep_rules_path`。

### 2.2 AI 分诊引擎

| 文件 | 职责 |
|------|------|
| `src/lib/scan/ai-triage.ts` | 扫描完成后批量分诊：评估可利用性、去重、写入 ai_triage_score |

集成到 `scan-executor.ts`：扫描完成回调中，如 `scan_auto_triage` 为 true，触发分诊。

### 2.3 AI 修复生成与修复闭环

集成到 `security-mcp.ts` 的 `security_generate_fix` 工具中：
- 读取 finding + 上下文代码（前后 20 行）
- 调用 LLM 生成修复建议和 unified diff
- 写入 `scan_fixes` 表（status = proposed）

| 组件 | 功能 |
|------|------|
| `src/components/security/FixReviewDialog.tsx` | 修复审查对话框：展示 diff，确认/拒绝按钮，应用后触发复测 |

修复状态机：`proposed -> approved -> applied -> (复测通过) -> finding status 更新为 fixed`
                        `-> rejected` / `-> reverted`

### 2.4 SBOM 导出

| 文件 | 职责 |
|------|------|
| `src/lib/scan/sbom-generator.ts` | 从 DB 读取组件和依赖，生成 CycloneDX 1.5 JSON |

| 路由 | 方法 | 功能 |
|------|------|------|
| `src/app/api/scan/sbom/[projectId]/route.ts` | GET | SBOM 组件列表 |
| `src/app/api/scan/sbom/[projectId]/export/route.ts` | GET | SBOM 导出（?format=cyclonedx） |

| 页面 | 功能 |
|------|------|
| `src/app/security/sbom/[projectId]/page.tsx` | SBOM 查看器 |

| 组件 | 功能 |
|------|------|
| `src/components/security/SbomTree.tsx` | 依赖树可视化 |

### 2.5 策略引擎

| 路由 | 方法 | 功能 |
|------|------|------|
| `src/app/api/scan/policies/route.ts` | GET/POST | 策略列表/创建 |
| `src/app/api/scan/policies/[id]/route.ts` | PUT/DELETE | 策略更新/删除 |

集成到 `scan-executor.ts`：扫描完成后检查策略门禁。

| 页面 | 功能 |
|------|------|
| `src/app/security/policies/page.tsx` | 策略管理 |

### 2.6 定时扫描

在 `scan_projects` 表的 `scan_schedule` 字段存储 cron 表达式。
项目创建/更新时，调用 `task-scheduler.ts` 注册/更新 ScheduledTask。

API：`src/app/api/scan/projects/[id]/schedule/route.ts` — PUT 设置定时。

### 验收标准

- [ ] SAST 扫描通过 Semgrep 子进程执行，扩展支持 Python/Java
- [ ] AI 分诊在扫描完成后自动运行，给出 0-100 分评分
- [ ] Agent 可为确认漏洞生成修复代码片段，通过 FixReviewDialog 审查后应用
- [ ] 修复流程：生成 -> 审查 -> 应用 -> 复测 -> 状态更新
- [ ] SBOM 可导出为 CycloneDX JSON
- [ ] 安全门禁策略可配置，扫描后自动检查
- [ ] 定时扫描可配置并自动触发

---

## Phase 3: 高级功能 — IaC + Git 历史 + Go SAST + CI 集成

### 目标

覆盖 IaC 安全、Git 历史泄露检测、Go 语言 SAST 和 CI/CD 集成。

### 3.1 IaC 扫描器

| 文件 | 职责 |
|------|------|
| `src/lib/scan/iac-scanner.ts` | Dockerfile / K8s / Terraform 安全检查 |

检查规则：
- Dockerfile: root 用户运行、latest 标签、缺少 HEALTHCHECK、ENV 中的 Secret
- K8s: privileged 容器、缺少 resource limits、hostNetwork、hostPID
- Terraform: 公开 S3 bucket、开放安全组、未加密存储

### 3.2 Git 历史密钥扫描

| 文件 | 职责 |
|------|------|
| `src/lib/scan/git-secret-scanner.ts` | 扫描 git log 中的历史密钥泄露 |

可选集成 `trufflehog` 或 `gitleaks` 作为外部进程（同 Semgrep 子进程模式）。

### 3.3 Go 语言 SAST 扩展

扩展 `semgrep-runner.ts` 支持 Go 语言扫描：
- 添加 Go 的 `.semgrep.yml` 自定义规则
- 验证 Go 项目的 Semgrep 扫描输出映射
- Go 可选：如项目无 Go 代码可跳过

### 3.4 CI/CD Webhook

| 路由 | 方法 | 功能 |
|------|------|------|
| `src/app/api/scan/webhook/route.ts` | POST | 接收 GitHub Actions / GitLab CI webhook，触发扫描，返回 pass/fail |

### 验收标准

- [ ] IaC 扫描可发现 Dockerfile 和 K8s 配置问题
- [ ] Git 历史扫描可发现历史提交中的密钥泄露
- [ ] Go SAST 扫描可选启用
- [ ] CI webhook 可触发扫描并返回策略检查结果
