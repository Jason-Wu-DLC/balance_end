# BALANCE AI Health Analytics Platform PRD 与技术开发方案

## 1. 文档目标

本文档用于规划将现有 BALANCE Dashboard 升级为一个适合社招简历展示的企业级 AI 数据分析平台。文档同时覆盖产品 PRD、系统架构、前端方案、后端方案、Agent 方案、数据库方案、Redis 集群方案、RabbitMQ 方案、OSS 直传方案、部署方案、测试方案和简历包装重点。

项目目标不是简单把 Django + React 项目换成 Java + React 19，而是把原有健康数据看板升级为一个具备真实业务闭环的 AI 应用平台：

- 研究人员可以查看用户行为、课程进度、评论反馈和内容互动数据。
- AI Agent 可以基于真实数据回答业务问题、解释指标变化、生成报告。
- 管理员可以管理用户、角色、权限、模型配置、知识库和审计日志。
- 系统具备企业化工程能力：RESTful API、JWT + RBAC、缓存、消息队列、OSS 直传、Docker Compose 部署。

## 2. 项目定位

### 2.1 产品定位

BALANCE AI Health Analytics Platform 是一个面向健康平台研究团队和运营团队的企业级 AI 数据分析系统。它将传统 BI Dashboard、RAG 知识库、Agent 工具调用和自动报告生成结合起来，帮助用户从“看数据”升级到“理解数据并生成行动建议”。

### 2.2 简历定位

该项目建议在社招简历中主打 AI 应用开发方向，同时展示完整的全栈工程能力。

| 能力方向 | 简历价值 |
|---|---|
| AI 应用开发 | Agent、RAG、工具调用、豆包模型接入、多模型 Provider、流式输出 |
| 企业后端开发 | Spring Boot、JWT、RBAC、RESTful API、MySQL、Redis、RabbitMQ、OSS |
| 前端工程能力 | React 19、TypeScript、Ant Design Pro、权限路由、数据可视化 |
| 产品落地能力 | 从毕业项目 Dashboard 升级为可演示、可部署、可讲解的企业级 AI 数据平台 |

### 2.3 核心技术栈

| 层级 | 技术 |
|---|---|
| Frontend | React 19、TypeScript、Vite、Ant Design Pro、Ant Design v6、TanStack Query、Axios |
| Backend | Java 21、Spring Boot 3.5.x、Spring Security、MyBatis Plus、SpringDoc OpenAPI |
| Agent Service | TypeScript、Node.js 20+、Fastify 或 NestJS、Zod、SSE、OpenAI-compatible SDK |
| Database | MySQL |
| Cache / Vector | Redis、Redis Stack、Redis Vector |
| MQ | RabbitMQ |
| Object Storage | OSS，开发环境使用 MinIO |
| Deploy | Docker Compose |

## 3. 产品 PRD

### 3.1 产品背景

原项目是面向 BALANCE 健康平台的数据可视化 Dashboard，已经具备用户活跃、课程进度、评论反馈、内容互动等分析能力。

升级后的系统应保留原始数据分析价值，同时补齐企业项目常见能力：

- 权限体系。
- 标准 RESTful API。
- 文件直传 OSS。
- 异步任务处理。
- AI Agent 分析能力。
- 知识库问答。
- 自动报告。
- 审计和可观测性。

### 3.2 产品目标

MVP 第一版需要实现以下目标。

| 目标 | 说明 |
|---|---|
| 数据可视化 | 展示用户活跃、课程完成、评论反馈、内容互动等核心指标 |
| AI 分析助手 | 用户可以用自然语言询问平台数据问题 |
| Agent 工具调用 | Agent 可以调用后端工具查询真实业务指标 |
| RAG 知识库 | 支持上传文档并让 Agent 基于知识库回答 |
| 自动报告 | 支持生成周报、月报、研究摘要 |
| 企业后台 | 支持用户、角色、权限、审计、模型配置 |
| 工程化部署 | Docker Compose 一键启动核心服务 |

### 3.3 用户角色

| 角色 | 权限 |
|---|---|
| 管理员 | 用户管理、角色管理、权限配置、模型配置、知识库管理、审计日志、Agent 调用记录 |
| 研究员 | 查看分析看板、使用 Agent、上传知识文档、生成报告、查看自己的报告和会话 |
| 访客 | 查看部分只读数据，不可使用高级 Agent 工具，不可上传文档 |

### 3.4 核心功能模块

| 模块 | 功能 |
|---|---|
| 登录认证 | JWT 登录、退出、当前用户信息、权限菜单 |
| Dashboard | 核心指标、趋势图、异常提醒、AI 摘要 |
| 用户分析 | 用户活跃趋势、用户列表、单用户行为画像 |
| 课程分析 | 完成率、模块漏斗、低完成课程排行 |
| 评论分析 | 评论来源、时间热力图、关键词、主题摘要 |
| Agent 工作台 | 多轮对话、流式输出、工具调用轨迹、引用来源 |
| 报告中心 | 创建报告任务、查看报告结果、导出 Markdown/PDF |
| 知识库 | OSS 上传、文档处理、向量检索、状态管理 |
| 系统管理 | 用户、角色、权限、模型配置、审计日志 |

### 3.5 用户故事

| 编号 | 用户故事 | 验收标准 |
|---|---|---|
| US-001 | 研究员登录系统后查看平台核心指标 | Dashboard 显示活跃用户、笔记数、反馈数、课程完成率 |
| US-002 | 研究员询问“最近 30 天活跃下降原因” | Agent 调用数据工具并生成解释 |
| US-003 | 研究员上传项目说明文档 | 前端直传 OSS，后端确认后进入 RAG 处理队列 |
| US-004 | 研究员要求生成月报 | 系统创建异步报告任务，完成后可查看和导出 |
| US-005 | 管理员查看 Agent 调用记录 | 可看到用户、模型、工具调用、耗时、状态 |
| US-006 | 管理员配置角色权限 | 不同角色登录后看到不同菜单和接口权限 |
| US-007 | 研究员查看 Agent 回答来源 | Agent 回答展示知识库引用文档和片段 |
| US-008 | 文档处理失败 | 页面展示失败状态，管理员可查看错误并重新处理 |

## 4. 总体架构方案

### 4.1 三服务架构

| 服务 | 技术栈 | 职责 |
|---|---|---|
| Frontend | React 19 + TypeScript + Ant Design Pro | 企业后台、数据可视化、Agent 工作台、知识库上传 |
| Backend | Java 21 + Spring Boot 3.5.x | 认证授权、RESTful API、业务数据、权限审计、Agent 网关 |
| Agent Service | TypeScript + Node.js | Agent 编排、豆包接入、RAG、工具调用、流式输出 |

### 4.2 基础设施

| 组件 | 用途 |
|---|---|
| MySQL | 主业务库、用户权限、Agent 记录、报告、知识库元数据 |
| Redis | 缓存、限流、会话状态、Agent 状态、Redis Vector |
| RabbitMQ | 文档处理、报告生成、长任务、通知事件 |
| OSS | 前端直传文件存储 |
| MinIO | 本地开发模拟 OSS |
| Docker Compose | 本地和演示环境一键部署 |

### 4.3 服务调用关系

```text
-------------+        RESTful API        +----------------+
|  Frontend   | ------------------------> | Spring Backend |
| React 19    | <----- JSON / SSE ------- | Java 21        |
+-------------+                           +----------------+
       |                                           |
       | Direct Upload                             | Internal REST / SSE
       v                                           v
+-------------+                           +----------------+
| OSS / MinIO  |                           | Agent Service  |
| Object Store |                           | TypeScript     |
+-------------+                           +----------------+
                                                    |
                         +--------------------------+-------------------------+
                         v                          v                         v
                      MySQL                       Redis                    RabbitMQ
                  Metadata / Logs             Cache / Vector              Async Jobs
```

### 4.4 关键设计原则

- 前端不直接访问 Agent Service，所有业务入口统一经过 Spring Boot Backend。
- 前后端统一使用 RESTful API。
- Agent 流式输出使用 SSE，降低 WebSocket 状态管理复杂度。
- 文件上传使用前端直传 OSS，后端只负责签发凭证、确认上传、保存元数据、投递异步任务。
- MySQL 存结构化业务数据，Redis 负责缓存和向量检索，RabbitMQ 负责异步解耦。
- 旧 WordPress/Matomo 数据作为只读数据源，不直接修改。

## 5. 前端方案

### 5.1 技术栈

| 技术 | 选择 |
|---|---|
| Framework | React 19 |
| Language | TypeScript |
| Build Tool | Vite |
| UI Framework | Ant Design Pro |
| Component Library | Ant Design v6 |
| Charts | Ant Design Charts / Recharts |
| Request State | TanStack Query |
| Router | React Router |
| API Client | Axios |
| CSS | CSS Modules / Less / Ant Design Token |

### 5.2 前端目录建议

```text
frontend/
├── src/
│   ├── app/
│   ├── assets/
│   ├── components/
│   ├── config/
│   ├── hooks/
│   ├── layouts/
│   ├── pages/
│   │   ├── dashboard/
│   │   ├── analytics/
│   │   ├── agent/
│   │   ├── reports/
│   │   ├── knowledge/
│   │   └── system/
│   ├── routes/
│   ├── services/
│   ├── stores/
│   ├── styles/
│   ├── types/
│   └── utils/
├── vite.config.ts
└── package.json
```

### 5.3 页面结构

| 页面 | 路由 | 说明 |
|---|---|---|
| 登录页 | `/login` | JWT 登录 |
| 首页 | `/dashboard` | 核心指标和 AI 摘要 |
| 用户分析 | `/analytics/users` | 用户活跃和用户画像 |
| 课程分析 | `/analytics/courses` | 课程完成率和模块分析 |
| 评论分析 | `/analytics/comments` | 评论趋势和主题摘要 |
| Agent 工作台 | `/agent/workspace` | AI 对话、工具调用、引用来源 |
| 报告中心 | `/reports` | 报告任务和结果 |
| 知识库 | `/knowledge` | 文档上传和处理状态 |
| 系统管理 | `/system` | 用户、角色、权限、模型配置 |

### 5.4 UI 设计方向

视觉方向：专业、可信、健康数据分析、企业后台。

设计关键词：清晰层级、低噪音、高信息密度、医疗健康色彩、研究分析风格。

| Token | 值 | 用途 |
|---|---|---|
| Primary | `#256D85` | 主按钮、重点图表 |
| Success | `#2A9D8F` | 完成率、健康状态 |
| Warning | `#E9A23B` | 异常提醒 |
| Danger | `#D64545` | 错误、风险 |
| Background | `#F5F8FA` | 页面背景 |
| Card | `#FFFFFF` | 卡片背景 |
| Text Primary | `#1F2A33` | 主文本 |
| Text Secondary | `#64748B` | 次级文本 |

### 5.5 前端状态规范

| 状态 | UI 表现 |
|---|---|
| Loading | 骨架屏或 Spin |
| Empty | 空状态插画和行动按钮 |
| Error | Alert + 重试按钮 |
| Permission Denied | 权限不足提示 |
| Uploading | 上传进度条 |
| Processing | 文档处理中标签 |
| Streaming | Agent 消息逐字输出 |

### 5.6 前端直传 OSS 流程

| 步骤 | 动作 |
|---|---|
| 1 | 用户在知识库页面选择文件 |
| 2 | 前端调用 `POST /api/uploads/oss/policies` 获取上传凭证 |
| 3 | 前端直接上传文件到 OSS 或 MinIO |
| 4 | 上传成功后调用 `POST /api/uploads/oss/confirmations` |
| 5 | 后端保存文件元数据 |
| 6 | 后端投递 `knowledge.ingest.queue` |
| 7 | 前端轮询文档状态或使用 SSE 获取处理进度 |

上传限制：

| 项 | 规则 |
|---|---|
| 文件类型 | PDF、Markdown、TXT、CSV、DOCX |
| 文件大小 | MVP 单文件最大 50MB |
| Key 规则 | `knowledge/{tenantId}/{userId}/{yyyyMMdd}/{uuid}.{ext}` |
| 安全策略 | 凭证短有效期，后端校验用户权限和文件类型 |

## 6. 后端方案

### 6.1 技术栈

| 技术 | 选择 |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 3.5.x |
| Security | Spring Security |
| Auth | JWT + RBAC |
| ORM | MyBatis Plus |
| API Doc | SpringDoc OpenAPI |
| Validation | Jakarta Validation |
| Mapping | MapStruct |
| Cache | Redis |
| MQ | RabbitMQ |
| Database | MySQL |

### 6.2 后端模块

| 模块 | 职责 |
|---|---|
| Auth | 登录、登出、JWT、当前用户 |
| RBAC | 用户、角色、权限、菜单 |
| Dashboard | 核心指标聚合 |
| Analytics | 用户、课程、评论、内容分析 |
| Agent Gateway | 调用 Agent 服务、记录运行日志 |
| Knowledge | 知识库文档、OSS 元数据、处理状态 |
| Report | 报告任务、报告结果 |
| Upload | OSS 签名、上传确认 |
| Audit | 操作审计 |
| System | 模型配置、系统参数 |

### 6.3 后端目录建议

```text
backend/
├── src/main/java/com/balance/
│   ├── BalanceApplication.java
│   ├── common/
│   ├── config/
│   ├── security/
│   ├── auth/
│   ├── rbac/
│   ├── dashboard/
│   ├── analytics/
│   ├── agent/
│   ├── knowledge/
│   ├── report/
│   ├── upload/
│   ├── audit/
│   └── system/
└── src/main/resources/
```

每个业务模块内部保持：

```text
controller/
service/
repository/
entity/
dto/
mapper/
```

### 6.4 RESTful API 规范

| 规则 | 说明 |
|---|---|
| 路径 | 使用名词复数 |
| Method | 使用 HTTP Method 表达动作 |
| 响应 | 统一 `{ code, message, data, traceId }` |
| 分页 | 统一 `{ records, page, pageSize, total }` |
| 鉴权 | 除登录和公开接口外全部需要 JWT |
| 审计 | 敏感操作写入 audit log |

核心 API：

| Method | Path | 说明 |
|---|---|---|
| POST | `/api/auth/login` | 登录 |
| POST | `/api/auth/logout` | 登出 |
| GET | `/api/auth/me` | 当前用户 |
| GET | `/api/users` | 用户列表 |
| POST | `/api/users` | 创建用户 |
| GET | `/api/roles` | 角色列表 |
| GET | `/api/menus/current` | 当前用户菜单 |
| GET | `/api/dashboard/summary` | 总览指标 |
| GET | `/api/analytics/user-activity` | 用户活跃趋势 |
| GET | `/api/analytics/course-completion` | 课程完成情况 |
| GET | `/api/analytics/comments` | 评论分析 |
| POST | `/api/uploads/oss/policies` | 获取 OSS 上传凭证 |
| POST | `/api/uploads/oss/confirmations` | 确认上传完成 |
| GET | `/api/knowledge/documents` | 文档列表 |
| POST | `/api/knowledge/documents/{id}/reindex` | 重新向量化 |
| POST | `/api/agents/sessions` | 创建 Agent 会话 |
| POST | `/api/agents/sessions/{id}/messages` | 发送消息 |
| GET | `/api/agents/sessions/{id}/stream` | SSE 流式输出 |
| GET | `/api/agents/runs` | Agent 运行记录 |
| POST | `/api/reports` | 创建报告 |
| GET | `/api/reports/{id}` | 查看报告 |

### 6.5 统一响应格式

```json
{
  "code": "SUCCESS",
  "message": "OK",
  "data": {},
  "traceId": "018f8d9d9a0f7c31"
}
```

分页响应：

```json
{
  "code": "SUCCESS",
  "message": "OK",
  "data": {
    "records": [],
    "page": 1,
    "pageSize": 20,
    "total": 0
  },
  "traceId": "018f8d9d9a0f7c31"
}
```

## 7. Agent 服务方案

### 7.1 技术栈

| 技术 | 选择 |
|---|---|
| Language | TypeScript |
| Runtime | Node.js 20+ |
| Framework | Fastify 或 NestJS |
| Schema | Zod |
| Streaming | SSE |
| LLM API | OpenAI-compatible SDK |
| Model | 豆包优先 |
| Vector Store | Redis Vector |
| Queue Consumer | RabbitMQ |

### 7.2 Agent 核心能力

| 能力 | 说明 |
|---|---|
| 多轮会话 | 保存上下文和历史消息 |
| 工具调用 | 根据问题选择数据查询工具 |
| RAG | 检索知识库并生成带引用回答 |
| 流式输出 | SSE 返回模型增量内容 |
| 运行轨迹 | 记录 prompt、工具、耗时、状态 |
| 多模型扩展 | Provider 抽象，支持国产模型扩展 |

### 7.3 模型供应商抽象

```ts
interface LLMProvider {
  name: string;
  chat(input: ChatInput): Promise<ChatResult>;
  stream(input: ChatInput): AsyncIterable<ChatChunk>;
  embeddings?(input: EmbeddingInput): Promise<EmbeddingResult>;
}
```

第一版 Provider：

| Provider | 状态 |
|---|---|
| DoubaoProvider | MVP 实现 |
| QwenProvider | 预留 |
| ZhipuProvider | 预留 |
| DeepSeekProvider | 预留 |

### 7.4 Agent 工具

| 工具名 | 说明 |
|---|---|
| `get_dashboard_summary` | 获取核心指标 |
| `get_user_activity_trend` | 获取用户活跃趋势 |
| `get_course_completion` | 获取课程完成情况 |
| `get_comment_insights` | 获取评论洞察 |
| `search_knowledge_base` | 检索知识库 |
| `generate_report` | 生成报告草稿 |

### 7.5 Agent 服务内部 API

| Method | Path | 说明 |
|---|---|---|
| POST | `/internal/agent/runs` | 创建 Agent 运行 |
| GET | `/internal/agent/runs/{id}/stream` | 获取流式输出 |
| POST | `/internal/knowledge/ingest` | 处理知识库文档 |
| POST | `/internal/reports/generate` | 生成报告 |

Agent Service 不直接暴露给前端。前端只访问 Spring Boot Backend。

## 8. 数据库方案

### 8.1 MySQL 核心表

主库用于存储企业后台、Agent 和知识库数据。

| 表名 | 说明 |
|---|---|
| `sys_user` | 用户 |
| `sys_role` | 角色 |
| `sys_permission` | 权限 |
| `sys_menu` | 菜单 |
| `sys_user_role` | 用户角色关联 |
| `sys_role_permission` | 角色权限关联 |
| `audit_log` | 审计日志 |
| `model_config` | 模型配置 |
| `agent_session` | Agent 会话 |
| `agent_message` | Agent 消息 |
| `agent_run` | Agent 运行记录 |
| `agent_tool_call` | 工具调用记录 |
| `knowledge_document` | 知识库文档 |
| `knowledge_chunk` | 文档切片 |
| `oss_file` | OSS 文件元数据 |
| `report_task` | 报告任务 |
| `report_result` | 报告结果 |
| `system_config` | 系统配置 |

### 8.2 关键表字段建议

`knowledge_document`：

| 字段 | 说明 |
|---|---|
| `id` | 主键 |
| `title` | 文档标题 |
| `file_id` | 关联 OSS 文件 |
| `status` | UPLOADED、PROCESSING、READY、FAILED |
| `chunk_count` | 切片数量 |
| `created_by` | 上传人 |
| `created_at` | 创建时间 |

`agent_run`：

| 字段 | 说明 |
|---|---|
| `id` | 主键 |
| `session_id` | 会话 ID |
| `user_id` | 用户 ID |
| `provider` | 模型供应商 |
| `model_name` | 模型名称 |
| `status` | RUNNING、SUCCESS、FAILED |
| `prompt_tokens` | 输入 token |
| `completion_tokens` | 输出 token |
| `latency_ms` | 耗时 |
| `error_message` | 错误信息 |
| `created_at` | 创建时间 |

`report_task`：

| 字段 | 说明 |
|---|---|
| `id` | 主键 |
| `title` | 报告标题 |
| `type` | WEEKLY、MONTHLY、CUSTOM |
| `status` | PENDING、RUNNING、SUCCESS、FAILED |
| `params_json` | 报告参数 |
| `created_by` | 创建人 |
| `created_at` | 创建时间 |

### 8.3 旧数据源方案

旧 WordPress/Matomo 数据作为只读数据源。

| 原则 | 说明 |
|---|---|
| 不直接修改旧库 | 避免破坏历史数据 |
| Java 重新建模 | 用只读 Entity 映射旧表 |
| Analytics Service 聚合 | 统一封装分析查询 |
| 可逐步 ETL | 后续可建设分析宽表 |

## 9. Redis 与 Redis 集群方案

### 9.1 Redis 用途

| 场景 | Key 示例 |
|---|---|
| 登录状态辅助 | `auth:token:{jti}` |
| 用户权限缓存 | `auth:permissions:{userId}` |
| Dashboard 缓存 | `dashboard:summary:{dateRange}` |
| 限流 | `rate_limit:user:{userId}` |
| Agent 状态 | `agent:run:{runId}` |
| SSE 状态 | `agent:stream:{runId}` |
| RAG 向量 | `rag:vector:{documentId}` |
| 上传临时状态 | `upload:policy:{uploadId}` |

### 9.2 Redis Vector

RAG 第一版使用 Redis Stack 的 RediSearch + Vector Similarity。

向量数据建议字段：

| 字段 | 说明 |
|---|---|
| `chunk_id` | 切片 ID |
| `document_id` | 文档 ID |
| `content` | 切片文本 |
| `embedding` | 向量 |
| `metadata` | 文件名、页码、上传人 |
| `created_at` | 创建时间 |

检索策略：

| 策略 | 说明 |
|---|---|
| TopK | 默认返回前 5 个切片 |
| 权限过滤 | 只检索当前用户有权限访问的文档 |
| 来源引用 | 回答中展示文档名和切片位置 |
| 阈值过滤 | 相似度低于阈值时提示无可靠来源 |

### 9.3 Redis 集群方案

开发环境：

| 配置 | 说明 |
|---|---|
| Redis Stack 单节点 | 支持缓存和向量检索 |
| Docker Compose 启动 | 简单可复现 |

轻生产/演示环境：

| 配置 | 说明 |
|---|---|
| Redis Sentinel | 主从高可用 |
| 读写分离 | 主写从读 |
| 持久化 | AOF + RDB |

企业扩展环境：

| 配置 | 说明 |
|---|---|
| Redis Cluster | 分片扩展 |
| 多主多从 | 提升容量和可用性 |
| 独立向量索引 | RAG 数据可拆分独立 Redis Stack |

MVP 默认使用 Redis Stack 单节点，文档中保留 Sentinel 和 Cluster 扩展方案。

## 10. RabbitMQ 方案

### 10.1 使用场景

| 场景 | 说明 |
|---|---|
| 知识库处理 | 上传后异步切分、embedding、入向量库 |
| 报告生成 | 月报/周报异步生成 |
| 长 Agent 任务 | 长时间分析任务异步执行 |
| 通知事件 | 报告完成、文档处理失败等通知 |

### 10.2 队列设计

| Queue | 说明 |
|---|---|
| `knowledge.ingest.queue` | 文档解析和向量化 |
| `report.generate.queue` | 报告生成 |
| `agent.longrun.queue` | 长 Agent 任务 |
| `notification.queue` | 通知事件 |
| `dead-letter.queue` | 死信队列 |

### 10.3 可靠性策略

| 策略 | 说明 |
|---|---|
| 手动 ACK | 任务成功后确认 |
| 重试次数 | 默认 3 次 |
| 死信队列 | 超过重试进入 DLQ |
| 状态落库 | 任务状态写 MySQL |
| 幂等处理 | 使用 taskId 避免重复消费 |

## 11. OSS 方案

### 11.1 上传策略

前端直传 OSS，不经过后端转发文件。

| 优势 | 说明 |
|---|---|
| 减轻后端压力 | 大文件不占用业务服务带宽 |
| 更接近企业实践 | 云存储直传是常见方案 |
| 安全可控 | 后端签发短期凭证 |
| 易扩展 | 可替换阿里云 OSS、火山 TOS、MinIO |

### 11.2 本地开发

本地开发使用 MinIO 模拟 OSS。

| 服务 | 说明 |
|---|---|
| MinIO | S3-compatible 对象存储 |
| Bucket | `balance-dev` |
| Console | 用于查看上传文件 |
| Backend | 使用同一套 OSS 抽象接口 |

### 11.3 文件生命周期

| 状态 | 说明 |
|---|---|
| `PENDING_UPLOAD` | 已申请凭证，未确认上传 |
| `UPLOADED` | OSS 上传完成 |
| `PROCESSING` | 正在解析和向量化 |
| `READY` | 可被 Agent 检索 |
| `FAILED` | 处理失败 |

## 12. 部署方案

### 12.1 Docker Compose 服务

| 服务 | 端口 | 说明 |
|---|---|---|
| frontend | 3000 | React 前端 |
| backend | 8080 | Spring Boot API |
| agent-service | 8090 | TypeScript Agent |
| mysql | 3306 | 主数据库 |
| redis-stack | 6379 / 8001 | 缓存和向量库 |
| rabbitmq | 5672 / 15672 | 消息队列 |
| minio | 9000 / 9001 | 本地 OSS |

### 12.2 环境变量模板

`.env.example` 应包含：

```env
MYSQL_HOST=mysql
MYSQL_PORT=3306
MYSQL_DATABASE=balance_ai
MYSQL_USER=balance
MYSQL_PASSWORD=change-me

REDIS_HOST=redis-stack
REDIS_PORT=6379

RABBITMQ_HOST=rabbitmq
RABBITMQ_PORT=5672
RABBITMQ_USER=balance
RABBITMQ_PASSWORD=change-me

JWT_SECRET=change-me
JWT_EXPIRES_MINUTES=120

OSS_ENDPOINT=http://minio:9000
OSS_BUCKET=balance-dev
OSS_ACCESS_KEY=change-me
OSS_SECRET_KEY=change-me

DOUBAO_API_KEY=change-me
DOUBAO_BASE_URL=https://ark.cn-beijing.volces.com/api/v3
DOUBAO_MODEL=doubao-seed-1-6
```

## 13. 开发阶段计划

### Phase 1：项目骨架

| 内容 | 说明 |
|---|---|
| Monorepo 结构 | backend、frontend、agent-service、deploy、docs |
| Docker Compose | MySQL、Redis、RabbitMQ、MinIO |
| 环境变量模板 | `.env.example` |
| README | 本地启动说明 |

### Phase 2：后端基础

| 内容 | 说明 |
|---|---|
| Spring Boot 项目 | Java 21 + Boot 3.5 |
| JWT 登录 | 登录、退出、当前用户 |
| RBAC | 用户、角色、权限、菜单 |
| RESTful API | 统一响应、异常、分页 |
| OpenAPI | Swagger 文档 |

### Phase 3：数据分析 API

| 内容 | 说明 |
|---|---|
| Dashboard API | 核心指标 |
| Analytics API | 用户、课程、评论分析 |
| 旧库适配 | WordPress/Matomo 只读查询 |
| 缓存 | Redis 缓存热点指标 |

### Phase 4：前端企业后台

| 内容 | 说明 |
|---|---|
| React 19 项目 | Vite + TypeScript |
| Ant Design Pro | Layout、菜单、权限 |
| Dashboard 页面 | 指标卡和图表 |
| Analytics 页面 | 用户、课程、评论 |
| API Client | TanStack Query + Axios |

### Phase 5：OSS 与知识库

| 内容 | 说明 |
|---|---|
| OSS 签名接口 | 上传凭证 |
| 前端直传 | MinIO/OSS |
| 知识库表 | 文档和切片元数据 |
| RabbitMQ 消费者 | 文档处理任务 |
| Redis Vector | RAG 向量存储 |

### Phase 6：Agent 平台

| 内容 | 说明 |
|---|---|
| TypeScript Agent 服务 | Fastify/NestJS |
| 豆包接入 | OpenAI-compatible |
| 工具调用 | 数据查询工具 |
| RAG 检索 | 知识库问答 |
| SSE | 流式输出 |
| Run Trace | 调用记录和调试信息 |

### Phase 7：报告中心与工程化

| 内容 | 说明 |
|---|---|
| 报告任务 | 异步生成 |
| 报告导出 | Markdown/PDF |
| 审计日志 | 操作记录 |
| 测试 | 后端、前端、Agent |
| CI/CD | lint、test、build |
| 简历文档 | 项目亮点和架构图 |

## 14. 测试方案

### 14.1 后端测试

| 测试 | 场景 |
|---|---|
| Auth Test | 登录成功、失败、JWT 过期 |
| RBAC Test | 不同角色访问不同接口 |
| Upload Test | OSS 签名、确认、非法文件拒绝 |
| Analytics Test | 指标查询结果格式正确 |
| MQ Test | 文档处理任务重试和死信 |
| Cache Test | Redis 命中和过期 |

### 14.2 前端测试

| 测试 | 场景 |
|---|---|
| Route Test | 未登录跳转登录 |
| Permission Test | 菜单权限正确 |
| Upload Test | 上传进度和失败提示 |
| Agent Test | 流式回答展示 |
| Empty State Test | 无数据状态 |
| Error State Test | API 失败重试 |

### 14.3 Agent 测试

| 测试 | 场景 |
|---|---|
| Provider Mock | 豆包调用 mock |
| Tool Call Test | 工具参数校验 |
| RAG Test | 检索返回来源 |
| Stream Test | SSE 输出不断流 |
| Error Test | 模型失败和重试 |
| Trace Test | 运行记录完整 |

## 15. 简历包装重点

简历项目描述建议：

```text
BALANCE AI Health Analytics Platform
基于 Spring Boot、React 19、TypeScript Agent、豆包大模型、Redis Vector 和 RabbitMQ 构建的企业级 AI 健康数据分析平台。项目支持用户行为分析、课程完成分析、评论洞察、RAG 知识库、Agent 工具调用、自动报告生成、OSS 直传、JWT + RBAC 权限控制和 Docker Compose 一键部署。
```

可写亮点：

| 亮点 | 面试价值 |
|---|---|
| TypeScript Agent 服务 | 体现 AI 应用开发能力 |
| 豆包 + 多模型 Provider | 体现国产模型接入经验 |
| RAG + Redis Vector | 体现知识库问答能力 |
| Tool Calling | 体现 Agent 与业务系统结合 |
| Spring Boot 企业后端 | 体现后端工程能力 |
| React 19 + Ant Design Pro | 体现现代前端能力 |
| OSS 直传 | 体现真实企业文件上传方案 |
| RabbitMQ 异步任务 | 体现分布式任务处理能力 |
| JWT + RBAC | 体现权限系统设计能力 |
| Docker Compose | 体现部署工程化能力 |

## 16. 风险与取舍

| 风险 | 说明 | 应对 |
|---|---|---|
| 一次性重写范围较大 | Java 后端、React 19、Agent 服务同时建设 | 按 Phase 分阶段交付，每阶段可独立演示 |
| Agent 调用成本和稳定性 | 模型 API 可能失败或限流 | 增加 Provider mock、重试、降级提示、调用日志 |
| RAG 质量不稳定 | 文档切片和检索策略会影响回答质量 | MVP 先做 TopK + 来源引用，后续优化 rerank |
| Redis Vector 能力边界 | Redis 适合 MVP，超大规模向量检索可能不足 | 文档中保留 Milvus 扩展路径 |
| OSS 安全 | 直传凭证泄露可能导致非法上传 | 短有效期、限定 Key 前缀、文件类型和大小校验 |
| 前端复杂度 | Ant Design Pro + Agent 工作台页面较多 | 优先完成 Dashboard、Agent、Knowledge、Report 四个核心闭环 |

## 17. MVP 验收清单

- 用户可以登录，并根据角色看到不同菜单。
- Dashboard 能展示核心指标和趋势图。
- Agent 可以基于用户问题调用至少 3 个数据工具。
- Agent 可以检索知识库并返回引用来源。
- 知识库支持前端直传 OSS/MinIO，并异步处理文档。
- 报告中心可以创建异步报告任务并查看结果。
- 管理员可以配置模型、查看 Agent 调用记录和审计日志。
- Docker Compose 可以启动前端、后端、Agent、MySQL、Redis、RabbitMQ、MinIO。
- README 能让面试官在 10 分钟内理解项目亮点和本地启动方式。

## 18. Assumptions

- 当前阶段只创建文档，不修改现有源码。
- 后端采用一次性重写为 Spring Boot，不继续扩展 Django。
- 前端采用 React 19 + Ant Design Pro + Ant Design v6。
- Agent 服务采用 TypeScript，不使用 Java AI Agent。
- 前后端统一 RESTful API。
- Agent 流式输出使用 SSE。
- 文件上传采用前端直传 OSS，本地开发使用 MinIO。
- MySQL 作为主数据库。
- Redis 同时承担缓存、限流、Agent 状态和 Redis Vector。
- RabbitMQ 承担异步文档处理、报告生成和长任务。
- 第一版使用 Docker Compose，不上 Kubernetes。
