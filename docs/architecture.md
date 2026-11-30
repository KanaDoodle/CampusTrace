# 系统架构与核心设计

本文档说明 CampusTrace 的服务划分、存储职责、异步链路、混合检索与大模型并发控制设计。各专题细节见对应专项文档。

---

## 一、服务划分

系统由 6 个常驻进程组成（见 `compose.app.yml` 与 `compose.search.yml`）：

| 服务 | 入口 | 职责 |
| --- | --- | --- |
| **Core API** | `cmd/api`（`:8080`） | HTTP API 与前端静态资源、用户认证会话、岗位对比与匹配、混合检索、Agent 回调接口（`/internal/preparation/step`）与全局大模型准入控制。 |
| **Core Worker** | `cmd/worker`（`:18081`） | 扫描 MySQL Outbox 投递至 Kafka、消费 10 路任务主题执行抓取/分析、运行定时雷达调度，通过 KanaRPC 调用 `analysis`。 |
| **Analysis** | `cmd/analysis`（`:19091`） | 独立岗位信息抽取与分析 RPC 服务，基于 KanaRPC（KNR2）与 etcd 注册发现，支持规则抽取或限流后的大模型抽取。 |
| **Preparation** | `services/preparation`（`:18110`） | Python FastAPI + LangGraph 编排服务，维护面试准备与项目答辩状态图及 SQLite WAL 检查点，不持有模型密钥或数据库写权限。 |
| **Search** | `cmd/search`（`:18083`） | 无状态全文搜索微服务，仅维护 OpenSearch 派生索引，消费 Kafka `campustrace.jobs.v1`，不直连 Core MySQL。 |
| **Notify** | `cmd/notify`（`:18084`） | 独立 Kafka 消费者，消费 `campustrace.jobs.v1` 生成幂等的用户岗位变更通知，与 Worker 和 Search 故障隔离。 |

---

## 二、存储与中间件边界

- **MySQL 8.4（业务单一事实源）**：保存用户、岗位原文与结构化观察、不可变投递快照（`ApplicationContext`）、三类事务 Outbox、Kafka 任务日志与执行租约（`kafka_tasks`）、全局大模型并发与计费账本（`model_resource_pools` / `model_resource_tickets` / `model_call_ledger`）、以及知识库分块与向量（`knowledge_vectors`）。
- **Redis 7.4（热路径协调与临时状态）**：
  - **滑动窗口限流**（`internal/pipeline/queue.go`）：ZSet + Lua 脚本，使用 Redis 服务端 `TIME` 避免多机时钟偏差，覆盖大模型调用、Embedding、Agent 与抓取源。
  - **账号级分布式租约锁**（`internal/transport/matching*.go`）：`SETNX` + TTL 防止同账号多标签页并发触发重复的付费批量分析，退出时通过 Lua 核对 token 原子释放。
  - **会话与短期状态**：SHA-256 哈希化的浏览器登录会话（`internal/auth/session.go`）、Lua CAS 维护的 Agent 短期记忆及 24 小时分析结果缓存。
- **Kafka 4.4 KRaft（异步任务与事件扇出）**：
  - **任务平面**（`campustrace.tasks.<lane>.v1`）：10 路分通道隔离抓取与分析等耗时任务，先写 MySQL 业务结果再手动提交位点，毒丸消息进入 `.dlq.v1`。
  - **事件平面**（`campustrace.jobs.v1`）：由 MySQL 顾问锁协调单发布者将岗位变更写入 Kafka，供 `search` 与 `notify` 独立消费组并行消费。
- **OpenSearch 3.9（可选派生索引）**：承载中文分词与全文检索，支持外部版本号防乱序覆盖与 CAS 在线双代别名切换；服务不可用时不影响 Core 主流程。
- **etcd 3.6**：用于 `analysis` 实例注册与 `worker` 侧服务发现。

---

## 三、核心数据与工程链路

### 1. 原文、证据与判断分层保存
系统严格区分抓取原文、结构化观察证据与面向特定用户的匹配判断：
- 抓取来源（`internal/source/`）内置 40 余种校招官网与常见 ATS 解析器，统一通过 `PublicClient()` 做 DNS 公网 IP 校验与固定 IP 拨号，防范 SSRF 与 DNS Rebinding；
- 投递确认时在 MySQL 事务内复核同公司限投名额并冻结 JD、简历与分析快照，保证后续修改简历不会篡改历史投递依据（详见 [application-journey.md](application-journey.md)）。

### 2. Agent 编排与混合检索
- **LangGraph + Go 双进程边界**（详见 [preparation-langgraph.md](preparation-langgraph.md)）：LangGraph 维护 9 节点状态图、SQLite WAL 检查点及 `interrupt()` 人机中断恢复；每步执行通过一次性能力令牌回调 Go，由 Go 执行租约校验、递增序号幂等去重、原文子串引用检查和最终确认落库。
- **BM25 + 向量混合检索**（`internal/rag/`）：结合 Go 实现的 BM25（英文词元 + 中文 bigram）与外部 Embedding API 语义检索（向量存于 MySQL `knowledge_vectors`），使用 **RRF（k=60）** 融合并支持可选 Rerank；内建带语料版本校验的 `QueryCache` 与外发前 PII 脱敏，未配置向量模型时自动降级回 BM25。
- **通用 Q&A Agent 与安全写入**（`internal/agent/runtime.go`）：工具调用受步数与预算约束，所有写工具仅生成待确认提案，经用户显式确认与幂等回执后才落库。

### 3. 大模型限流与并发控制
- **Redis 入口限流与去重**：全局与分用户滑动窗口限流拦住突发流量，分布式租约锁防止重复提交批量分析。
- **MySQL 跨实例并发与 `UNKNOWN` 账本**（`internal/modelcontrol/`、`internal/persistence/model_control.go`）：通过池级 `FOR UPDATE` 行锁实现跨 API 实例的并发上限、按用户公平排队与每日额度扣减，后台心跳续期票据租约；若上游调用超时或进程崩溃，票据转入隔离态、账本标记为 `UNKNOWN`，拒绝自动重试并等待人工核对，防止重复计费。

### 4. 异步任务、KanaRPC 与搜索降级
- **异步任务**：MySQL Outbox 结合 `FOR UPDATE SKIP LOCKED` 按用户轮转出队，交由 Kafka 10 主题独立消费组执行（详见 [task-scheduling.md](task-scheduling.md)）。
- **KanaRPC 接入**：`worker → analysis` 走独立的 KanaRPC + etcd 链路，区分发包前本地拒载（可重试）与已派发超时（不自动重放）（详见 [kanarpc-migration.md](kanarpc-migration.md)）。
- **搜索容错**：查询链路维护三层预算（含 150 ms 降级预留）、带 `epoch` 的读熔断（不阻断写索引）与后台异步半开探活；命中结果回 MySQL `RepeatableRead` 事务复核权限与内容哈希，异常时降级为限并发 MySQL 查询并复用请求内缓冲区降低内存分配（详见 [search-resilience.md](search-resilience.md)）。

---

## 四、运维、验证与边界

- **观测与运维**：支持通过 OpenTelemetry 透传 W3C `traceparent`（覆盖 HTTP、Kafka、KanaRPC 与 Search），并提供 Prometheus / Grafana / Tempo 观测栈及数据库备份恢复流程（详见 [operations.md](operations.md)、[recovery.md](recovery.md)）。
- **常用校验命令**：
  - `GOWORK=off go test -race -count=1 ./internal/...`：核心 Go 包并发与竞态回归；
  - `node --test web/*.test.cjs`：前端逻辑与页面交互测试；
  - `make verify-boundary`：验证 Search 独立模块边界与发布依赖约束；
  - `python3 scripts/build-project-defense-evidence.py --check`：核验项目答辩证据包摘要一致性。
- **明确边界**：面向个人及小规模校招使用场景设计（单用户检索语料上限 10,000 块，未引入独立向量数据库），不追求多租户高并发 SaaS 规模，也不承诺跨 MySQL / Kafka / OpenSearch 的全局分布式事务 exactly-once。
