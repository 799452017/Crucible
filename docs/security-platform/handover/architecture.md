# Crucible — 软件供应链安全 Agent 平台技术设计

> 代号 **Crucible**（坩埚）— 代码在烈火中淬炼，漏洞被分离。
> 创建时间：2026-06-01
> 最后更新：2026-06-01
> 适用项目：CodePilot
> 文档性质：技术架构设计，面向架构师和开发者
> 产品需求见 [research/prd.md](../research/prd.md)
> 研发执行计划见 [exec-plans/exec-plan.md](../exec-plans/exec-plan.md)

---

## 1. 架构总览

### 1.1 系统架构

```
用户输入（UI 或自然语言）
  |
  v
+---------------------------+
|   CodePilot Frontend      |
|   (Next.js App Router)    |
|   /security/* 页面         |
|   聊天界面 + Generative UI |
+---------------------------+
  |                    |
  v                    v
+----------+    +------------------+
| REST API |    | AI Agent Chat    |
| /api/scan|    | (Claude Agent    |
| /*       |    |  SDK + MCP)      |
+----------+    +------------------+
  |                    |
  v                    v
+---------------------------+      +-------------------+
|   Scan Executor           |      | Security MCP      |
|   (scan-executor.ts)      |      | Server            |
|   复用 job-executor 模式   |      | (security-mcp.ts) |
+---------------------------+      +-------------------+
  |         |         |                    |
  v         v         v                    v
+-------+ +-------+ +--------+     +-----------+
| SCA   | | SAST  | | Secret |     | AI Triage |
| Scan  | | Scan  | | Scan   |     | Engine    |
+-------+ +-------+ +--------+     +-----------+
  |         |         |                    |
  v         v         v                    v
+---------------------------+      +-------------------+
|   SQLite (WAL mode)       |      | Vuln API Client   |
|   scan_projects           |      | (OSV/CNVD/CVE     |
|   scan_jobs               |      |  REST API)        |
|   scan_findings           |      +-------------------+
|   scan_sbom_*             |
|   scan_ignore_rules       |
|   scan_policies           |
+---------------------------+
```

### 1.2 数据流

**扫描流程：**
```
用户触发扫描 (UI / Agent 调用 security_start_scan)
  -> POST /api/scan/jobs (创建 scan_job 行)
  -> scan-executor.ts 启动扫描
    -> SCA: manifest-parser 解析依赖 -> vuln-api-client 查询漏洞库 -> 写入 scan_findings
    -> SAST: semgrep-runner 子进程执行 -> 解析 JSON 输出 -> 写入 scan_findings
    -> Secret: secret-scanner 正则+熵检测 -> 写入 scan_findings
  -> 扫描完成，触发 ai-triage.ts 批量分诊
  -> SSE 推送进度到前端
  -> Agent 通过 security MCP 工具读取结果，回答用户问题
```

**修复流程：**
```
用户/AI 确认漏洞
  -> Agent 调用 security_generate_fix(finding_id)
  -> AI 读取 finding + 代码上下文 -> 生成修复建议
  -> 用户确认 -> Agent 使用文件编辑工具应用补丁
  -> 触发针对性复测 -> 更新 finding 状态
```

---

## 2. 与 CodePilot 现有模块的集成

| 架构组件 | CodePilot 现有模块 | 复用方式 |
|----------|-------------------|----------|
| 扫描编排器 | `src/lib/job-executor.ts` | 复用并发/重试/进度模式，新建 `scan-executor.ts` |
| Agent 集成 | Claude Agent SDK + MCP | 新建 `security-mcp.ts`，注册到 `claude-client.ts` |
| AI 分诊 | `text-generator.ts` 模式 | 轻量 LLM 调用，不需要流式 |
| 修复审批 | 独立 `FixReviewDialog` | Agent 生成补丁后展示 diff，用户在 UI 中确认/拒绝，记录到 `scan_fixes` 表 |
| 定时扫描 | `task-scheduler.ts` | 创建 ScheduledTask 触发扫描 |
| 扫描进度 | 独立 SSE 端点 | `/api/scan/jobs/[id]/progress` 推送扫描进度（不复用 `stream-session-manager`，后者是聊天 SSE 生命周期） |
| 错误分类 | `error-classifier.ts` | 分类扫描引擎错误（Semgrep 未安装、API 不可达等） |
| 健康诊断 | `provider-doctor.ts` 模式 | 探针检查：Semgrep 安装？API 可达？ |
| 安全图表 | Generative UI Widget | 聊天中内嵌漏洞分布图、趋势图 |
| 设置管理 | `ALLOWED_KEYS` 模式 | 安全设置项（API URL、Semgrep 路径等） |
| 数据持久化 | `src/lib/db.ts` CRUD 模式 | 所有新表复用同一模式 |
| 国际化 | `useTranslation` + `en.ts/zh.ts` | 安全模块 i18n 键 |

---

## 3. 关键设计决策

### 3.1 Semgrep 集成方式：子进程

**决策**：通过 `child_process.spawn` 执行 Semgrep CLI，不作为 MCP server 运行。

**理由**：
- Semgrep 是 Python CLI 工具，`--json` 输出格式稳定，无需常驻进程
- 子进程模式匹配 CodePilot 现有 CLI 工具调用模式（参考 `platform.ts` 的 `findClaudeBinary`）
- 避免维护 Python MCP wrapper 的额外复杂度
- Semgrep 自身有缓存机制，无需外部持久化规则缓存

**执行命令**：
```bash
semgrep scan --config auto --json --quiet --jobs=N <target_dir>
```

**输出解析**：取 JSON 中的 `results` 数组，每项映射为 `scan_findings` 行：
- `check_id` -> `rule_id`
- `path` -> `file_path`
- `start.line` / `end.line` -> `line_start` / `line_end`
- `extra.message` -> `description`
- `extra.severity` -> `severity`（ERROR->high, WARNING->medium, INFO->info）
- `extra.metadata.cwe` -> `cwe_id`
- `extra.metadata.owasp` -> 存入 `metadata` JSON

### 3.2 漏洞 API 集成：直接 HTTP

**决策**：`vuln-api-client.ts` 直接调用用户 REST API，不经过 MCP 包装。

**理由**：
- 用户已有 REST API 服务，直接调用减少间接层
- SCA 扫描器需要批量查询（数百个依赖），MCP 工具调用在此场景下过于笨重
- AI Agent 仍可通过 `security_query_vuln` MCP 工具按需查询单个漏洞

**接口设计**：采用 `VulnProvider` 接口抽象，Phase 0 中定义接口并实现第一个 provider，后续可扩展多数据源。

```typescript
interface VulnProvider {
  name: string
  queryPackages(packages: PackageRef[]): Promise<VulnResult[]>
  querySingle(purl: string): Promise<VulnResult | null>
  healthCheck(): Promise<boolean>
}
```

具体 wire format（端点路径、请求/响应 JSON 结构）在 Phase 0 POC 中与用户 API 对齐后固化到实现中，不在架构文档中硬编码。

### 3.3 AI 分诊：扫描后批量

**决策**：扫描完成后再批量调用 LLM 分诊，不在扫描过程中逐条调用。

**理由**：
- 扫描过程中调 LLM 会严重拖慢扫描速度
- 批量处理可以按文件分组，减少重复上下文传入
- 用户先看到扫描结果（秒级），AI 分诊分数随后填充（分钟级），体验更好

### 3.4 数据存储：同一 SQLite

**决策**：扫描数据与 CodePilot 现有数据共用同一个 SQLite 数据库。

**理由**：
- 保持 CodePilot 现有的 `db.ts` 单体模式
- SQLite WAL 模式下读写并发无问题
- 桌面应用场景下数据量（数千条 findings）完全在 SQLite 能力范围内
- 统一备份/迁移生命周期

### 3.5 安全仪表盘：独立页面 + 聊天内嵌

**决策**：`/security` 系列页面提供完整体验，Agent 可在聊天中通过 Generative UI 内嵌安全图表。

**理由**：
- 独立页面适合项目管理、扫描配置、漏洞浏览等复杂交互
- 聊天内嵌适合快速查看概览、讨论特定漏洞
- 复用现有 Widget 系统（`widget-guidelines.ts`），AI 可渲染 `show-widget` 代码围栏

---

## 4. 数据库设计

### 4.1 新增表

在 `src/lib/db.ts` 的 `initDb()` 中添加，使用 `CREATE TABLE IF NOT EXISTS` 保证幂等。

#### scan_projects — 注册的扫描项目

```sql
CREATE TABLE IF NOT EXISTS scan_projects (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  path TEXT NOT NULL UNIQUE,
  description TEXT NOT NULL DEFAULT '',
  languages TEXT NOT NULL DEFAULT '[]',       -- JSON: ["javascript","python"]
  last_scan_at TEXT,
  risk_score REAL NOT NULL DEFAULT 0.0,       -- 0-100 综合风险评分
  scan_schedule TEXT,                          -- cron 表达式，NULL = 手动
  created_at TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at TEXT NOT NULL DEFAULT (datetime('now'))
);
CREATE INDEX IF NOT EXISTS idx_scan_projects_path ON scan_projects(path);
```

#### scan_jobs — 扫描任务

```sql
CREATE TABLE IF NOT EXISTS scan_jobs (
  id TEXT PRIMARY KEY,
  project_id TEXT NOT NULL,
  scan_type TEXT NOT NULL CHECK(scan_type IN ('sca','sast','secret','iac','full')),
  status TEXT NOT NULL DEFAULT 'pending'
    CHECK(status IN ('pending','running','paused','completed','failed','cancelled')),
  config TEXT NOT NULL DEFAULT '{}',           -- JSON: 扫描器特定配置
  total_items INTEGER NOT NULL DEFAULT 0,
  completed_items INTEGER NOT NULL DEFAULT 0,
  failed_items INTEGER NOT NULL DEFAULT 0,
  critical_count INTEGER NOT NULL DEFAULT 0,
  high_count INTEGER NOT NULL DEFAULT 0,
  medium_count INTEGER NOT NULL DEFAULT 0,
  low_count INTEGER NOT NULL DEFAULT 0,
  info_count INTEGER NOT NULL DEFAULT 0,
  duration_ms INTEGER,
  error TEXT,
  policy_violated INTEGER NOT NULL DEFAULT 0, -- 1 = 策略门禁未通过
  semgrep_version TEXT,                        -- Semgrep 版本号
  rules_version TEXT,                          -- 规则集版本
  created_at TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at TEXT NOT NULL DEFAULT (datetime('now')),
  completed_at TEXT,
  FOREIGN KEY (project_id) REFERENCES scan_projects(id) ON DELETE CASCADE
);
CREATE INDEX IF NOT EXISTS idx_scan_jobs_project ON scan_jobs(project_id);
CREATE INDEX IF NOT EXISTS idx_scan_jobs_status ON scan_jobs(status);
```

#### scan_findings — 漏洞发现

```sql
CREATE TABLE IF NOT EXISTS scan_findings (
  id TEXT PRIMARY KEY,
  job_id TEXT NOT NULL,
  project_id TEXT NOT NULL,
  scan_type TEXT NOT NULL,
  severity TEXT NOT NULL CHECK(severity IN ('critical','high','medium','low','info')),
  confidence REAL NOT NULL DEFAULT 0.5,        -- 0-1 置信度
  title TEXT NOT NULL,
  description TEXT NOT NULL DEFAULT '',
  file_path TEXT NOT NULL DEFAULT '',
  line_start INTEGER,
  line_end INTEGER,
  column_start INTEGER,
  column_end INTEGER,
  code_snippet TEXT NOT NULL DEFAULT '',
  rule_id TEXT NOT NULL DEFAULT '',
  rule_name TEXT NOT NULL DEFAULT '',
  cwe_id TEXT NOT NULL DEFAULT '',
  cve_id TEXT NOT NULL DEFAULT '',
  owasp_category TEXT NOT NULL DEFAULT '',     -- OWASP Top 10 分类
  -- SCA: 漏洞依赖信息
  package_name TEXT NOT NULL DEFAULT '',
  package_version TEXT NOT NULL DEFAULT '',
  fixed_version TEXT NOT NULL DEFAULT '',
  ecosystem TEXT NOT NULL DEFAULT '',
  purl TEXT NOT NULL DEFAULT '',               -- Package URL
  -- 漏洞库引用
  vuln_db_source TEXT NOT NULL DEFAULT '',     -- osv/cnvd/cve
  vuln_db_id TEXT NOT NULL DEFAULT '',         -- GHSA-xxx, CVE-2024-xxx
  vuln_db_url TEXT NOT NULL DEFAULT '',
  -- AI 分析
  ai_triage_score REAL,                        -- 0-100 可利用性评分
  ai_triage_reason TEXT NOT NULL DEFAULT '',
  ai_fix_suggestion TEXT NOT NULL DEFAULT '',
  -- 状态管理
  status TEXT NOT NULL DEFAULT 'open'
    CHECK(status IN ('open','confirmed','false_positive','accepted_risk','fixed','ignored')),
  suppressed_by TEXT,                           -- 关联 scan_ignore_rules.id
  ignored_reason TEXT NOT NULL DEFAULT '',
  metadata TEXT NOT NULL DEFAULT '{}',          -- JSON: scanner-specific extra data
  created_at TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at TEXT NOT NULL DEFAULT (datetime('now')),
  FOREIGN KEY (job_id) REFERENCES scan_jobs(id) ON DELETE CASCADE,
  FOREIGN KEY (project_id) REFERENCES scan_projects(id) ON DELETE CASCADE
);
CREATE INDEX IF NOT EXISTS idx_findings_job ON scan_findings(job_id);
CREATE INDEX IF NOT EXISTS idx_findings_project ON scan_findings(project_id);
CREATE INDEX IF NOT EXISTS idx_findings_severity ON scan_findings(severity);
CREATE INDEX IF NOT EXISTS idx_findings_status ON scan_findings(status);
CREATE INDEX IF NOT EXISTS idx_findings_cve ON scan_findings(cve_id);
CREATE INDEX IF NOT EXISTS idx_findings_cwe ON scan_findings(cwe_id);
CREATE INDEX IF NOT EXISTS idx_findings_package ON scan_findings(package_name, ecosystem);
CREATE INDEX IF NOT EXISTS idx_findings_file ON scan_findings(file_path);
```

#### scan_fixes — 修复记录

```sql
CREATE TABLE IF NOT EXISTS scan_fixes (
  id TEXT PRIMARY KEY,
  finding_id TEXT NOT NULL,
  fix_type TEXT NOT NULL CHECK(fix_type IN ('ai_generated','manual','auto_update')),
  diff TEXT NOT NULL DEFAULT '',
  status TEXT NOT NULL DEFAULT 'proposed'
    CHECK(status IN ('proposed','approved','applied','rejected','reverted')),
  applied_at TEXT,
  created_at TEXT NOT NULL DEFAULT (datetime('now')),
  FOREIGN KEY (finding_id) REFERENCES scan_findings(id) ON DELETE CASCADE
);
CREATE INDEX IF NOT EXISTS idx_fixes_finding ON scan_fixes(finding_id);
```

#### scan_sbom_components — SBOM 组件

```sql
CREATE TABLE IF NOT EXISTS scan_sbom_components (
  id TEXT PRIMARY KEY,
  project_id TEXT NOT NULL,
  job_id TEXT NOT NULL,
  name TEXT NOT NULL,
  version TEXT NOT NULL DEFAULT '',
  ecosystem TEXT NOT NULL DEFAULT '',
  supplier TEXT NOT NULL DEFAULT '',
  license_id TEXT NOT NULL DEFAULT '',         -- SPDX license ID
  license_name TEXT NOT NULL DEFAULT '',
  purl TEXT NOT NULL DEFAULT '',
  direct INTEGER NOT NULL DEFAULT 0,           -- 1=直接依赖, 0=间接依赖
  component_type TEXT NOT NULL DEFAULT 'library'
    CHECK(component_type IN ('library','application','framework','operating-system','device','file')),
  metadata TEXT NOT NULL DEFAULT '{}',
  created_at TEXT NOT NULL DEFAULT (datetime('now')),
  FOREIGN KEY (project_id) REFERENCES scan_projects(id) ON DELETE CASCADE,
  FOREIGN KEY (job_id) REFERENCES scan_jobs(id) ON DELETE CASCADE
);
CREATE INDEX IF NOT EXISTS idx_sbom_project ON scan_sbom_components(project_id);
CREATE INDEX IF NOT EXISTS idx_sbom_purl ON scan_sbom_components(purl);
```

#### scan_sbom_dependencies — SBOM 依赖关系

```sql
CREATE TABLE IF NOT EXISTS scan_sbom_dependencies (
  id TEXT PRIMARY KEY,
  job_id TEXT NOT NULL,
  parent_purl TEXT NOT NULL,
  child_purl TEXT NOT NULL,
  scope TEXT NOT NULL DEFAULT 'runtime'
    CHECK(scope IN ('runtime','development','optional')),
  FOREIGN KEY (job_id) REFERENCES scan_jobs(id) ON DELETE CASCADE
);
CREATE INDEX IF NOT EXISTS idx_sbom_deps_job ON scan_sbom_dependencies(job_id);
CREATE INDEX IF NOT EXISTS idx_sbom_deps_parent ON scan_sbom_dependencies(parent_purl);
CREATE INDEX IF NOT EXISTS idx_sbom_deps_child ON scan_sbom_dependencies(child_purl);
```

#### scan_ignore_rules — 忽略/抑制规则

```sql
CREATE TABLE IF NOT EXISTS scan_ignore_rules (
  id TEXT PRIMARY KEY,
  project_id TEXT,                             -- NULL = 全局规则
  rule_type TEXT NOT NULL
    CHECK(rule_type IN ('cve','cwe','rule_id','file_path','package')),
  pattern TEXT NOT NULL,                       -- CVE ID / CWE ID / rule ID / glob / package name
  reason TEXT NOT NULL DEFAULT '',
  expires_at TEXT,                             -- NULL = 永久
  created_at TEXT NOT NULL DEFAULT (datetime('now')),
  FOREIGN KEY (project_id) REFERENCES scan_projects(id) ON DELETE CASCADE
);
CREATE INDEX IF NOT EXISTS idx_ignore_project ON scan_ignore_rules(project_id);
```

#### scan_policies — 安全门禁策略

```sql
CREATE TABLE IF NOT EXISTS scan_policies (
  id TEXT PRIMARY KEY,
  project_id TEXT,                             -- NULL = 全局策略
  name TEXT NOT NULL,
  rules TEXT NOT NULL DEFAULT '{}',
  /* JSON 结构:
  {
    "block_on_critical": true,
    "block_on_high_count": 5,
    "max_open_findings": 50,
    "required_scan_types": ["sca", "sast"],
    "auto_ignore_low": false
  }
  */
  enabled INTEGER NOT NULL DEFAULT 1,
  created_at TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at TEXT NOT NULL DEFAULT (datetime('now')),
  FOREIGN KEY (project_id) REFERENCES scan_projects(id) ON DELETE CASCADE
);
```

### 4.2 迁移策略

- 所有新表使用 `CREATE TABLE IF NOT EXISTS`，纯增量添加
- 不修改任何现有表结构
- 旧 Bridge/Media 表保留在 `initDb()` 中（向后兼容），对应 CRUD 函数可逐步废弃
- `safeAddColumn` 用于未来给新表添加字段

---

## 5. 类型定义

在 `src/types/index.ts` 中新增：

```typescript
// ---- Security / Scan ----

export type ScanType = 'sca' | 'sast' | 'secret' | 'iac' | 'full';
export type ScanJobStatus = 'pending' | 'running' | 'paused' | 'completed' | 'failed' | 'cancelled';
export type FindingSeverity = 'critical' | 'high' | 'medium' | 'low' | 'info';
export type FindingStatus = 'open' | 'confirmed' | 'false_positive' | 'accepted_risk' | 'fixed' | 'ignored';
export type FixStatus = 'proposed' | 'approved' | 'applied' | 'rejected' | 'reverted';
export type FixType = 'ai_generated' | 'manual' | 'auto_update';
export type IgnoreRuleType = 'cve' | 'cwe' | 'rule_id' | 'file_path' | 'package';

export interface ScanProject {
  id: string;
  name: string;
  path: string;
  description: string;
  languages: string;  // JSON array
  last_scan_at: string | null;
  risk_score: number;
  scan_schedule: string | null;
  created_at: string;
  updated_at: string;
}

export interface ScanJob {
  id: string;
  project_id: string;
  scan_type: ScanType;
  status: ScanJobStatus;
  config: string;  // JSON
  total_items: number;
  completed_items: number;
  failed_items: number;
  critical_count: number;
  high_count: number;
  medium_count: number;
  low_count: number;
  info_count: number;
  duration_ms: number | null;
  error: string | null;
  policy_violated: number;
  semgrep_version: string | null;
  rules_version: string | null;
  created_at: string;
  updated_at: string;
  completed_at: string | null;
}

export interface ScanFinding {
  id: string;
  job_id: string;
  project_id: string;
  scan_type: string;
  severity: FindingSeverity;
  confidence: number;
  title: string;
  description: string;
  file_path: string;
  line_start: number | null;
  line_end: number | null;
  column_start: number | null;
  column_end: number | null;
  code_snippet: string;
  rule_id: string;
  rule_name: string;
  cwe_id: string;
  cve_id: string;
  owasp_category: string;
  package_name: string;
  package_version: string;
  fixed_version: string;
  ecosystem: string;
  purl: string;
  vuln_db_source: string;
  vuln_db_id: string;
  vuln_db_url: string;
  ai_triage_score: number | null;
  ai_triage_reason: string;
  ai_fix_suggestion: string;
  status: FindingStatus;
  suppressed_by: string | null;
  ignored_reason: string;
  metadata: string;
  created_at: string;
  updated_at: string;
}

export interface ScanFix {
  id: string;
  finding_id: string;
  fix_type: FixType;
  diff: string;
  status: FixStatus;
  applied_at: string | null;
  created_at: string;
}

export interface ScanSbomComponent {
  id: string;
  project_id: string;
  job_id: string;
  name: string;
  version: string;
  ecosystem: string;
  supplier: string;
  license_id: string;
  license_name: string;
  purl: string;
  direct: number;
  component_type: string;
  metadata: string;
  created_at: string;
}

export interface ScanSbomDependency {
  id: string;
  job_id: string;
  parent_purl: string;
  child_purl: string;
  scope: string;
}

export interface ScanIgnoreRule {
  id: string;
  project_id: string | null;
  rule_type: IgnoreRuleType;
  pattern: string;
  reason: string;
  expires_at: string | null;
  created_at: string;
}

export interface ScanPolicy {
  id: string;
  project_id: string | null;
  name: string;
  rules: string;  // JSON
  enabled: number;
  created_at: string;
  updated_at: string;
}

// Vulnerability provider types
export interface PackageRef {
  name: string;
  version: string;
  ecosystem: string;
  purl?: string;
}

export interface VulnResult {
  vuln_id: string;           // CVE-2024-xxx, GHSA-xxx
  source: string;            // osv, cnvd, cve
  severity: FindingSeverity;
  title: string;
  description: string;
  affected_versions: string;
  fixed_version: string;
  cwe_id: string;
  references: string[];      // JSON array of URLs
}

export interface VulnProvider {
  name: string;
  queryPackages(packages: PackageRef[]): Promise<VulnResult[]>;
  querySingle(purl: string): Promise<VulnResult | null>;
  healthCheck(): Promise<boolean>;
}

// API request/response types
export interface CreateScanProjectRequest {
  name: string;
  path: string;
  description?: string;
}

export interface CreateScanJobRequest {
  project_id: string;
  scan_type: ScanType;
  config?: Record<string, unknown>;
}

export interface ScanFindingsQuery {
  project_id?: string;
  job_id?: string;
  severity?: FindingSeverity;
  status?: FindingStatus;
  scan_type?: ScanType;
  search?: string;
  limit?: number;
  offset?: number;
}

export interface UpdateFindingRequest {
  status: FindingStatus;
  reason?: string;
}

export interface ScanProgressEvent {
  type: 'started' | 'progress' | 'completed' | 'failed' | 'cancelled';
  job_id: string;
  scan_type: ScanType;
  total: number;
  completed: number;
  failed: number;
  current_file?: string;
  message?: string;
  timestamp: string;
}
```

---

## 6. 扫描引擎设计

### 6.1 scan-executor.ts — 扫描编排器

复用 `src/lib/job-executor.ts` 的核心模式：

```
globalThis.__scanExecutor__ 单例
  |
  +-- RunningScan Map<jobId, RunningScan>
  |     - abortController
  |     - progressListeners Set<Function>
  |     - config
  |     - status
  |
  +-- startScan(jobId) -> 根据 scan_type 分发到对应 scanner
  +-- pauseScan(jobId) -> abortController.abort() + 更新 DB 状态
  +-- cancelScan(jobId) -> abortController.abort() + 更新 DB 状态
  +-- addScanProgressListener(jobId, listener) -> 返回 cleanup 函数
  +-- emitProgress(jobId, event) -> 通知所有 listener
```

与 `job-executor.ts` 的区别：
- 扫描项不是预创建的 DB 行，而是在执行过程中动态发现（文件列表、依赖列表）
- 通过 `total_items`/`completed_items` 计数器跟踪进度
- 支持 `full` 类型（依次运行 SCA + SAST + Secret + IaC）

### 6.2 SCA Scanner — sca-scanner.ts

```
输入: project path
流程:
  1. manifest-parser.ts 扫描目录，找到所有 lockfile/manifest
  2. 解析每个文件，提取 (name, version, ecosystem) 三元组
  3. 去重后批量调用 vuln-api-client.ts 查询漏洞库
  4. 对每个匹配的漏洞，写入 scan_findings 行
  5. 同时写入 scan_sbom_components 和 scan_sbom_dependencies
输出: findings 数量
```

### 6.3 manifest-parser.ts — 依赖清单解析

支持的文件格式：

| 文件 | 生态 | 解析方式 |
|------|------|----------|
| `package-lock.json` | npm | JSON 解析 `packages` 字段 |
| `yarn.lock` | npm | 自定义解析器（key-value 块） |
| `pnpm-lock.yaml` | npm | YAML 解析 `packages` 字段 |
| `package.json` | npm | `dependencies` + `devDependencies`（仅直接依赖） |
| `pom.xml` | maven | XML 解析 `<dependencies>` |
| `build.gradle` / `build.gradle.kts` | gradle | 正则匹配 `implementation`/`api` 等 |
| `go.sum` | golang | 行解析 `module version` |
| `go.mod` | golang | 解析 `require` 块 |
| `requirements.txt` | pypi | 行解析 `package==version` |
| `Pipfile.lock` | pypi | JSON 解析 `default` + `develop` |
| `Cargo.lock` | crates | TOML 解析 `[[package]]` |
| `Gemfile.lock` | rubygems | 解析 `GEM` 块中的 specs |
| `composer.lock` | composer | JSON 解析 `packages` |

### 6.4 vuln-api-client.ts — 漏洞 API 客户端

```
接口:
  queryVulnerabilities(packages: PackageRef[]): Promise<VulnMatch[]>
  querySingleVuln(vulnId: string): Promise<VulnDetail | null>
  checkHealth(): Promise<boolean>

配置来源: settings 表
  - scan_vuln_api_url: API 端点
  - scan_vuln_api_key: 认证密钥

错误处理: 复用 error-classifier.ts 模式
  - network_error: 连接超时/拒绝
  - auth_error: 401/403
  - rate_limit: 429
  - server_error: 5xx

批量策略: 每批最多 100 个包，避免请求过大
缓存: 内存 LRU 缓存（最近 1000 个包的查询结果，TTL 1 小时）
```

### 6.5 secret-scanner.ts — 密钥检测

**正则模式库**（内置）：

| 类别 | 模式示例 |
|------|----------|
| AWS Access Key | `AKIA[0-9A-Z]{16}` |
| AWS Secret Key | `(?i)aws.*['\"][0-9a-zA-Z/+]{40}['\"]` |
| GitHub Token | `gh[ps]_[A-Za-z0-9_]{36,}` |
| Generic API Key | `(?i)(api[_-]?key\|apikey).{0,20}['\"][0-9a-zA-Z]{32,}['\"]` |
| Private Key | `-----BEGIN (RSA \|EC \|DSA )?PRIVATE KEY-----` |
| JWT | `eyJ[A-Za-z0-9-_]+\.eyJ[A-Za-z0-9-_]+\.[A-Za-z0-9-_.+/=]+` |
| Database URL | `(?i)(mysql\|postgres\|mongodb\|redis):\/\/[^\s]+` |
| Generic Secret | `(?i)(password\|passwd\|secret\|token).{0,20}['\"][^\s'\"]{8,}['\"]` |

**熵检测**：对高熵字符串（Shannon 熵 > 4.5）且长度 >= 20 的字符串进行标记。

**排除机制**：
- 跳过 `node_modules/`、`.git/`、`dist/`、`build/` 等目录
- 跳过 lockfile 中的 integrity hash
- 支持 `.secretsignore` 文件排除特定路径

### 6.6 semgrep-runner.ts — SAST 引擎

```
接口:
  checkInstallation(): Promise<{ installed: boolean; version: string | null; path: string | null }>
  runScan(targetDir: string, config?: ScanConfig): Promise<SemgrepResult[]>
  listRules(): Promise<RuleInfo[]>

执行:
  spawn('semgrep', ['scan', '--config', 'auto', '--json', '--quiet', '--jobs', concurrency, targetDir])
  timeout: 10 分钟（大项目）
  cwd: targetDir

输出解析:
  JSON.results[] -> ScanFinding 映射

自定义规则:
  1. 项目根目录 .semgrep.yml
  2. settings 中 scan_semgrep_rules_path 配置
  3. --config 参数合并
```

---

## 7. 安全 MCP 服务器

### 7.1 注册方式

在 `src/lib/claude-client.ts` 的 `streamClaudeSdk()` 函数中，与现有内置 MCP 服务器一起注册：

```typescript
// 在 keyword gate 区域添加
if (isSecurityRelated(prompt) || isRegisteredScanProject(cwd)) {
  mcpServers.push(createSecurityMcpServer());
}
```

### 7.2 工具列表

| 工具名 | 参数 | 返回 | 说明 |
|--------|------|------|------|
| `security_list_projects` | - | ScanProject[] | 列出所有注册项目 |
| `security_get_project` | `id` | ScanProject + 最近扫描摘要 | 项目详情 |
| `security_start_scan` | `project_id, scan_type?, config?` | ScanJob | 触发扫描 |
| `security_list_findings` | `project_id?, severity?, status?, scan_type?, search?, limit?, offset?` | ScanFinding[] | 过滤查询 |
| `security_get_finding` | `id` | ScanFinding + 代码上下文 | 漏洞详情 |
| `security_update_finding` | `id, status, reason?` | void | 更新状态 |
| `security_get_sbom` | `project_id` | ScanSbomComponent[] | SBOM 列表 |
| `security_query_vuln` | `package_name, version, ecosystem` | VulnMatch[] | 直接查漏洞库 |
| `security_get_scan_progress` | `job_id` | ScanProgressEvent | 扫描进度 |
| `security_generate_fix` | `finding_id` | 修复建议 | AI 生成补丁 |

### 7.3 System Prompt 片段

```
你是安全分析 Agent。你可以通过 security_* 工具访问项目的扫描结果、漏洞信息和 SBOM 数据。

研判原则：
- 区分事实（扫描器输出）和推断（你的分析）
- 给出置信度（高/中/低）和理由
- 误报判断需说明原因（如：输入不可控、有 sanitizer、代码路径不可达）
- 修复建议需给出最小补丁，不要过度重构
- Secret 类发现不要在聊天中回显实际密钥值
```

---

## 8. API 路由设计

所有路由在 `src/app/api/scan/` 下：

| 路由 | 方法 | 功能 | 请求体/参数 |
|------|------|------|------------|
| `/api/scan/projects` | GET | 项目列表 | ?search= |
| `/api/scan/projects` | POST | 创建项目 | `{ name, path, description? }` |
| `/api/scan/projects/[id]` | GET | 项目详情 | - |
| `/api/scan/projects/[id]` | PUT | 更新项目 | `{ name?, description?, scan_schedule? }` |
| `/api/scan/projects/[id]` | DELETE | 删除项目 | - |
| `/api/scan/jobs` | GET | 任务列表 | ?project_id=&status=&scan_type= |
| `/api/scan/jobs` | POST | 创建+启动扫描 | `{ project_id, scan_type, config? }` |
| `/api/scan/jobs/[id]` | GET | 任务详情 | - |
| `/api/scan/jobs/[id]` | DELETE | 删除任务 | - |
| `/api/scan/jobs/[id]/progress` | GET | SSE 进度流 | - |
| `/api/scan/findings` | GET | 漏洞列表 | ?project_id=&job_id=&severity=&status=&scan_type=&search=&limit=&offset= |
| `/api/scan/findings/[id]` | GET | 漏洞详情 | - |
| `/api/scan/findings/[id]` | PATCH | 更新状态 | `{ status, reason? }` |
| `/api/scan/findings/bulk` | POST | 批量操作 | `{ ids[], action, reason? }` |
| `/api/scan/sbom/[projectId]` | GET | SBOM 列表 | ?direct= (0/1) |
| `/api/scan/sbom/[projectId]/export` | GET | SBOM 导出 | ?format=cyclonedx\|spdx |
| `/api/scan/ignore-rules` | GET | 忽略规则列表 | ?project_id= |
| `/api/scan/ignore-rules` | POST | 创建规则 | `{ project_id?, rule_type, pattern, reason, expires_at? }` |
| `/api/scan/ignore-rules/[id]` | DELETE | 删除规则 | - |
| `/api/scan/policies` | GET | 策略列表 | ?project_id= |
| `/api/scan/policies` | POST | 创建策略 | `{ project_id?, name, rules }` |
| `/api/scan/policies/[id]` | PUT | 更新策略 | `{ name?, rules?, enabled? }` |
| `/api/scan/policies/[id]` | DELETE | 删除策略 | - |

---

## 9. UI 组件设计

### 9.1 页面结构

```
src/app/security/
  page.tsx                    — 仪表盘（默认页）
  projects/page.tsx           — 项目列表
  projects/[id]/page.tsx      — 项目详情
  scans/page.tsx              — 扫描历史
  scans/[id]/page.tsx         — 扫描详情（实时进度）
  vulnerabilities/page.tsx    — 漏洞浏览器
  vulnerabilities/[id]/page.tsx — 漏洞详情
  settings/page.tsx           — 扫描配置
```

### 9.2 核心组件

| 组件 | 路径 | 功能 |
|------|------|------|
| `DashboardStats` | `src/components/security/DashboardStats.tsx` | 概览卡片：总漏洞数、按 severity 分布、风险评分 |
| `VulnTrendChart` | `src/components/security/VulnTrendChart.tsx` | 折线图：漏洞数量随时间变化（复用 recharts） |
| `ScanProgressCard` | `src/components/security/ScanProgressCard.tsx` | 扫描进度卡片（SSE 实时更新） |
| `ProjectCard` | `src/components/security/ProjectCard.tsx` | 项目摘要卡片 |
| `FindingTable` | `src/components/security/FindingTable.tsx` | 可过滤/排序的漏洞列表 |
| `FindingDetail` | `src/components/security/FindingDetail.tsx` | 漏洞详情：代码片段、AI 分析、修复建议 |
| `SeverityBadge` | `src/components/security/SeverityBadge.tsx` | 严重性标签（颜色编码） |
| `ScanConfigForm` | `src/components/security/ScanConfigForm.tsx` | 扫描配置表单 |
| `IgnoreRuleDialog` | `src/components/security/IgnoreRuleDialog.tsx` | 创建忽略规则对话框 |

### 9.3 导航变更

`src/components/layout/NavRail.tsx` 更新：

```typescript
const navItems = [
  { href: "/chat", label: "nav.chats", icon: ChatCircle },
  { href: "/security", label: "nav.security", icon: Shield },
  { href: "/skills", label: "nav.skills", icon: Lightning },
  { href: "/mcp", label: "nav.mcp", icon: Plug },
  { href: "/cli-tools", label: "nav.cliTools", icon: Terminal },
  { href: "/settings", label: "nav.settings", icon: Gear },
] as const;
```

新增 Security 导航项（Shield icon）；Gallery/Bridge 是否隐藏另行决策。

---

## 10. 设置集成

`src/app/api/settings/app/route.ts` 的 `ALLOWED_KEYS` 新增：

```typescript
'scan_vuln_api_url',        // 漏洞库 API 端点
'scan_vuln_api_key',        // 漏洞库 API 认证（自动 mask）
'scan_semgrep_path',        // Semgrep 可执行文件路径（默认从 PATH 查找）
'scan_default_concurrency', // 扫描并发数（默认 4）
'scan_auto_triage',         // 扫描完成后自动 AI 分诊（默认 true）
'scan_semgrep_rules_path',  // 自定义 Semgrep 规则路径
```

---

## 11. 国际化

`src/i18n/en.ts` + `zh.ts` 新增 `security.*` 系列键，覆盖：

- 导航标签
- 页面标题
- 严重性等级（critical/high/medium/low/info）
- 扫描状态（pending/running/completed/failed/cancelled）
- 发现状态（open/confirmed/false_positive/accepted_risk/fixed/ignored）
- 扫描类型（sca/sast/secret/iac/full）
- 操作按钮
- 错误消息
- 空状态提示

---

## 12. 依赖变更

### 新增依赖

无需新增 npm 依赖。Semgrep 作为 Python CLI 工具通过子进程调用，SBOM 导出手动构建 JSON。

### 可移除依赖

| 包 | 原因 |
|----|------|
| `discord.js` | 移除 IM Bridge |
| `@larksuiteoapi/node-sdk` | 移除飞书集成 |
| `pngjs` | 如仅用于图片处理 |
| `qrcode` | 如仅用于 Bridge QR 登录 |

需逐一确认是否被其他模块引用后再移除。
