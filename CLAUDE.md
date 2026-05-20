# CLAUDE.md

本文件为 Claude Code（claude.ai/code）在此仓库中工作时提供指导。

## 构建与运行

```bash
# 构建
mvn clean install

# 运行（需要本地已启动 Milvus）
mvn spring-boot:run

# 一键启动：启动 Docker（Milvus）→ 编译 → 上传文档到向量库
make init

# Docker 管理
make up        # 启动 Milvus 容器
make down      # 停止 Milvus 容器
make status    # 查看容器状态
```

应用运行在 **9900 端口**。需要设置环境变量 `DASHSCOPE_API_KEY`。

## 架构


基于 Spring Boot 3.2 / Java 17，集成了 Spring AI Alibaba（DashScope）和 Milvus 向量数据库，包含两大 AI 核心模块。

### RAG 模块（检索增强生成）

文档入库流程：文件上传 → `DocumentChunkService` 分片（可配置分片大小和重叠字符数）→ `VectorEmbeddingService` 调用 DashScope `text-embedding-v4` API 生成向量 → 存入 Milvus 的 `biz` 集合。

查询流程：`VectorSearchService` 执行 L2 相似度检索 → `RagService` 构建上下文提示词 → DashScope 大模型生成答案，支持流式输出和多轮对话。

### AIOps 模块（智能运维）

基于 Spring AI Alibaba Agent 框架的多 Agent 协作架构：

- **SupervisorAgent**（`ai_ops_supervisor`）负责调度 Planner 和 Executor 的协作循环
- **Planner Agent**（`planner_agent`）拆解告警、制定排查计划，输出决策（PLAN|EXECUTE|FINISH）。当 decision=FINISH 时，输出完整的 Markdown 格式《告警分析报告》
- **Executor Agent**（`executor_agent`）执行 Planner 输出的第一步，收集工具调用结果，返回结构化反馈（包含 status、evidence、nextHint）
- `AiOpsService` 负责组装上述 Agent 并从 `planner_plan` 状态键中提取最终报告

Planner 输出的报告模板包含：活跃告警清单 → 告警根因分析 → 处理方案执行 → 结论（整体评估、关键发现、后续建议、风险评估）。要求严禁编造数据，同一工具连续 3 次失败需停止并如实反馈。

### Agent 工具集（通过 `@Tool` 注解注册）

- `DateTimeTools` — 获取当前时间
- `InternalDocsTools` — 对 Milvus 中的内部文档知识库执行 RAG 检索
- `QueryMetricsTools` — 查询 Prometheus 活跃告警。支持真实 API 调用（`prometheus.mock-enabled=false`）和 Mock 模式（返回与 `aiops-docs/` 文档对应的模拟告警）
- `QueryLogsTools` — CLS 日志查询，支持 Mock 模式（`cls.mock-enabled=true` 时注册该 Bean）。生产环境下日志查询通过 MCP 客户端接入腾讯云 CLS

### 核心服务

- `ChatService` — `DashScopeChatModel` 和 `ReactAgent` 的工厂类。负责构建包含对话历史的系统提示词、管理工具注册（仅在 Mock 模式下包含 `QueryLogsTools`，生产模式下日志工具由 MCP 提供）、执行 ReactAgent 对话
- `RagService` — 带对话历史的流式 RAG 服务，直接使用 DashScope `Generation` API（不经过 Spring AI ChatModel），支持 thinking 模型
- `VectorEmbeddingService` — 封装 DashScope Text Embedding API，支持单条和批量向量生成
- `VectorSearchService` — Milvus 相似向量搜索
- `VectorIndexService` — 文件索引服务：读取文件 → 分片 → 向量化 → 存入 Milvus，支持目录批量索引和单文件索引，索引前自动删除旧数据

### API 接口

| 接口 | 说明 |
|------|------|
| `POST /api/chat` | 非流式对话，支持 ReactAgent 自动工具调用 |
| `POST /api/chat_stream` | SSE 流式对话，支持 ReactAgent 自动工具调用 |
| `POST /api/ai_ops` | SSE 流式 AIOps 告警分析（触发 SupervisorAgent 多 Agent 流程） |
| `POST /api/chat/clear` | 清空会话历史 |
| `GET /api/chat/session/{sessionId}` | 获取会话信息 |
| `POST /api/upload` | 上传文件并自动向量化（由 `FileUploadController` 处理） |
| `GET /milvus/health` | Milvus 健康检查 |

### 会话管理

`ChatController` 内部使用 `ConcurrentHashMap<String, SessionInfo>` 管理会话，保留最近 6 对消息（用户+AI），通过 `ReentrantLock` 保证线程安全，返回历史消息时使用防御性拷贝避免并发修改。

### 配置说明

- `application.yml` — 服务端口（9900）、Milvus 连接（localhost:19530）、DashScope API Key、Prometheus、CLS Mock 开关
- `prometheus.mock-enabled` / `cls.mock-enabled` — 控制是否使用 Mock 数据，无需真实基础设施即可测试
- MCP 客户端已配置腾讯云 CLS SSE 端点（生产环境日志查询），配置在 `spring.mcp.client.sse.connections.tencent-cls` 下

## 关键 Maven 依赖

| 依赖 | 用途 |
|------|------|
| `spring-ai-alibaba-starter-dashscope` | DashScope 聊天模型 |
| `spring-ai-alibaba-agent-framework` | ReactAgent、SupervisorAgent 等多 Agent 框架 |
| `milvus-sdk-java` 2.6.10 | Milvus 向量数据库客户端 |
| `dashscope-sdk-java` 2.17.0 | DashScope Embedding API（直接调用，不经过 Spring AI） |
| `spring-ai-starter-mcp-client-webflux` | MCP 客户端，用于接入腾讯云日志服务 |

## Mock 模式与生产模式

两个配置开关控制 Mock 行为：

- `prometheus.mock-enabled=true` → `QueryMetricsTools` 返回硬编码的模拟告警（与 `aiops-docs/` 中的文档对应：HighCPUUsage、HighMemoryUsage、HighDiskUsage、ServiceUnavailable、SlowResponse）
- `cls.mock-enabled=true` → 注册 `QueryLogsTools` Bean，根据日志主题和查询条件返回场景相关的模拟日志数据（system-metrics、application-logs、database-slow-query、system-events 四类）

当 `cls.mock-enabled=false`（生产模式）时，`QueryLogsTools` 不会被注册（`@Autowired(required = false)`），日志查询通过 MCP 客户端接入腾讯云 CLS。
