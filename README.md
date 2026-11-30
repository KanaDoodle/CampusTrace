# CampusTrace

CampusTrace 是一个面向校招求职的**岗位分析与面试准备 Agent** 系统（Go 后端 + Python / LangGraph），覆盖招聘信息导入与检索、同公司岗位对比、批量岗位深度分析，以及结合个人简历与历史复盘的面试准备流程。

**中文** | [English](README_EN.md) · [核心工程设计](#核心工程设计) · [系统架构](#系统架构) · [快速启动](#快速启动) · [文档导航](#文档导航)

```text
招聘导入 → 岗位检索与对比 → 限投计划与材料留档
                                    ↓
下一次面试准备 ← 复盘知识检索 ← 面试通知与复盘归档
```

<img src="docs/images/job-radar.jpg" width="720" alt="CampusTrace 岗位雷达界面">

---

## 核心工程设计

| 模块 | 设计与实现 | 详细文档 |
| --- | --- | --- |
| **Agent 编排与混合检索** | Python / LangGraph 负责面试准备状态图编排与 SQLite WAL 检查点持久化，支持中途补充与中断续跑；Go 侧统一承接 **BM25 + 向量混合检索（RRF 融合与可选 Rerank）**、模型调用、原文引用校验与人工确认落库，实现编排与业务数据解耦。 | [Go + LangGraph 架构](docs/preparation-langgraph.md) |
| **大模型限流与并发控制** | 采用 **Redis ZSet + Lua** 滑动窗口限流（使用 Redis 服务端 `TIME` 避免时钟偏差）与 `SETNX` + Lua 分布式租约锁防止重复触发；配合 MySQL 事务锁与任务表限制跨实例并发及每日额度，对已发出但超时未返回的请求标记为 `UNKNOWN` 待核对、不自动重试，避免重复计费。 | [系统架构](docs/architecture.md) |
| **异步任务与服务拆分** | 采用 MySQL 事务 Outbox 配合 **Kafka 10 主题分通道消费**隔离抓取与分析等慢任务，结果落库后再手动提交位点，并通过独立岗位事件总线扇出至通知与搜索服务；岗位分析拆分为独立服务，由 [KanaRPC](https://github.com/KanaDoodle/KanaRPC) 与 etcd 接入。 | [可靠任务调度](docs/task-scheduling.md) · [KanaRPC 接入设计](docs/kanarpc-migration.md) |
| **独立搜索与降级保护** | 独立部署 OpenSearch 搜索服务，通过 Kafka 异步同步岗位索引；查询链路实现读熔断（不阻断写索引）、超时预算预留与后台异步探活，命中结果回 MySQL 二次校验权限与版本；异常时降级为限并发 MySQL 查询，并复用缓冲区降低扫描内存开销。 | [Search 故障隔离与调优](docs/search-resilience.md) |
| **投递计划与材料留档** | MySQL 事务内复核同公司限投名额并原子冻结 JD、简历与分析快照，凭幂等回执防止重复提交，后续修改简历不影响历史投递与复盘依据。 | [申请闭环](docs/application-journey.md) |

---

## 系统架构

```mermaid
flowchart LR
    UI["浏览器"] --> API["Core API (Go)"]
    API --> SQL[("MySQL 业务数据 / Outbox")]
    API --> Redis[("Redis 限流 / 分布式锁 / 会话")]
    API <-->|"能力令牌回调"| Prep["Preparation Agent (Python / LangGraph)"]
    Prep --> CP[("SQLite WAL Checkpointer")]
    SQL --> Tasks[("Kafka 任务主题")]
    Tasks --> Worker["Core Worker (Go)"]
    Worker --> SQL
    Worker -->|"KanaRPC (KNR2)"| Analysis["Analysis Service (Go)"]
    Analysis -. "租约注册" .-> Etcd[("etcd")]
    API -->|"HTTP + 读熔断"| Search["Search Service (Go)"]
    Search --> OS[("OpenSearch")]
    Worker -. "岗位事件" .-> Events[("Kafka 岗位事件主题")]
    Events -. "独立消费组" .-> Search
    Events -. "独立消费组" .-> Notify["Notify (Go)"]
    Notify --> SQL
```

- **Core API / Worker（Go + MySQL + Redis + Kafka）**：承载业务数据、认证会话、Redis Lua 限流与租约锁、混合检索、事务 Outbox 与异步任务消费。
- **Preparation（Python / LangGraph）**：运行于内部网络，负责面试准备与项目答辩状态图编排及检查点持久化，不持有模型密钥或数据库写权限。
- **Analysis（独立 Go 服务）**：通过 [KanaRPC](https://github.com/KanaDoodle/KanaRPC) 与 etcd 提供结构化岗位分析，支持有界并发、远端取消与优雅停机。
- **Search / Notify（独立 Go 服务）**：共享 Kafka 岗位事件总线、各自维护独立消费组；Search 仅维护 OpenSearch 派生索引，故障时 Core 有界降级至 MySQL。
- **观测栈（按需启用）**：OpenTelemetry + Prometheus + Grafana + Tempo。

---

## 快速启动

环境要求 **Go 1.27.3+、Git、Docker 与 Compose**。

### 1. 一键启动完整服务

```sh
git clone https://github.com/KanaDoodle/CampusTrace.git
cd CampusTrace
./campustrace start --open
```

访问 `http://127.0.0.1:8080/`，常用运维命令：

```sh
./campustrace status
./campustrace doctor
./campustrace logs api --tail 100
./campustrace backup
./campustrace stop          # 停止应用，保留依赖与数据卷
./campustrace stop --all    # 同时停止基础设施容器
```

### 2. 五分钟隔离演示（无需模型密钥）

内置合成岗位数据与临时 MySQL/Redis/Kafka，不污染个人 `.env` 或本地数据卷：

```sh
sh scripts/journey-local.sh demo
# 另开终端执行端到端 HTTP 冒烟验证：
python3 scripts/smoke-journey.py
```

演示地址 `http://127.0.0.1:23380`（演示账号 `demo@campustrace.invalid` / `Synthetic2026!`）。也可以直接运行 `sh scripts/journey-local.sh smoke` 完成一次性自动验收。

---

## 构建与测试

```sh
export GOWORK=off
go build ./...
go vet ./...
go test -count=1 ./...
go test -race -count=1 ./internal/...
node --test web/*.test.cjs
make verify-boundary
make performance-test
```

按需启动扩展栈与集成验证：

| 命令 | 说明 |
| --- | --- |
| `make search-stack` | 启用独立 Search 与 OpenSearch 索引服务 |
| `make observability` | 启用 Prometheus / Grafana / Tempo 观测栈 |
| `make resilience-test` | 隔离环境运行 HTTP / SQL / OpenSearch 故障注入测试 |
| `make kafka-test` | 隔离环境运行 Kafka 消费、重放与恢复测试 |
| `make task-queue-test` | 运行 MySQL Outbox + Kafka 任务队列并发与恢复测试 |

---

## 文档导航

| 文档 | 内容 |
| --- | --- |
| [系统架构](docs/architecture.md) | 6 服务分工、Redis/MySQL/Kafka 职责边界、混合检索与模型并发控制 |
| [可靠任务调度](docs/task-scheduling.md) | MySQL Outbox、Kafka 分通道消费、租约重试与死信重放 |
| [Search 故障隔离与调优](docs/search-resilience.md) | 三层预算、查询熔断、后台探活与 MySQL 降级扫描优化 |
| [KanaRPC 接入设计](docs/kanarpc-migration.md) | Worker → Analysis 迁移细节、etcd 服务发现与调用凭据语义 |
| [Go + LangGraph 架构](docs/preparation-langgraph.md) | 双进程职责划分、能力令牌、检查点恢复与 UNKNOWN 态保护 |
| [申请闭环](docs/application-journey.md) | 选岗比较、限投留档、面试准备与复盘联动 |
| [运维与观测](docs/operations.md) / [备份恢复](docs/recovery.md) | Compose 组合部署、观测面板与数据库恢复步骤 |

---

## 隐私与许可

- 原始简历、模型 API 密钥和本地数据库备份默认被 `.gitignore` 排除，请勿提交到公开仓库。
- 项目采用 [AGPL-3.0](LICENSE) 许可协议。
