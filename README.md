# CampusTrace

CampusTrace 是一个面向校招求职的**岗位分析与面试准备 Agent** 系统（Go 后端 + Python / LangGraph），覆盖**招聘信息导入、岗位对比与限投留档、可靠异步分析与检索、以及基于本次申请留档的面试准备与复盘**。

**中文** | [English](README_EN.md) · [核心工程设计](#核心工程设计) · [系统架构](#系统架构) · [快速启动](#快速启动) · [文档导航](#文档导航)

```text
招聘导入 → 岗位检索与对比 → 限投计划与材料冻结留档
                                    ↓
下一次面试准备 ← 复盘学习资料 ← 面试通知与复盘归档
```

<img src="docs/images/job-radar.jpg" width="720" alt="CampusTrace 岗位雷达界面">

---

## 核心工程设计

| 工程问题 | 设计与实现 | 详细文档 |
| --- | --- | --- |
| **并发确认投递计划并防材料篡改** | MySQL 事务内复核剩余名额、原子提交整组计划与 JD/简历快照，通过幂等回执避免重复提交；后续修改个人简历不影响历史申请留档。 | [申请闭环](docs/application-journey.md) |
| **慢任务异步执行、故障重投与隔离** | **MySQL 事务 Outbox + Kafka 分通道投递**（10 主题独立消费组隔离慢任务），MySQL 持久化执行租约（`lease > timeout`）、投递修订号与延迟重试，先提交业务结果再提交消费位点。 | [可靠任务调度](docs/task-scheduling.md) |
| **基于 KanaRPC 实现分析链路治理** | `Worker → Analysis` 通过独立 Go 模块接入 [KanaRPC](https://github.com/KanaDoodle/KanaRPC)（KNR2 协议 + etcd 服务发现），打通远端取消传播、连接平滑摘除，并以 SQL 调用凭据严格区分“发送前拒载（可重试）”与“已派发超时（UNKNOWN 不重放）”。 | [KanaRPC 接入设计](docs/kanarpc-migration.md) |
| **OpenSearch 故障隔离与回退性能调优** | Core / 远程查询 / SQL 回退三层并发与时间预算，带 `epoch` 隔离的查询熔断（读熔断不阻断写索引），故障回退 P95 从 **1,250 ms 降至 6.8 ms**；经 `pprof` 优化回退扫描，单文档匹配降至 **0 allocs**，1 万岗位扫描单请求内存分配下降 **58%**。 | [Search 故障隔离与调优](docs/search-resilience.md) |
| **Go + Python/LangGraph 可恢复 Agent** | Python / LangGraph 仅负责状态图编排与 SQLite Checkpoint 中断恢复；Go 掌控账号认证、一次性能力令牌、模型预算预留、单步序号幂等重放与引用复核；模型响应丢失保留 **UNKNOWN 态** 防止自动重复付费调用。 | [Go + LangGraph 架构](docs/preparation-langgraph.md) |

---

## 系统架构

```mermaid
flowchart LR
    UI["浏览器"] --> API["Core API (Go)"]
    API --> SQL[("MySQL 业务事实 / Outbox")]
    API <-->|"受控单步回调 & 能力令牌"| Prep["Preparation Agent (Python / LangGraph)"]
    Prep --> CP[("SQLite Checkpointer")]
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

- **Core（Go + MySQL + Kafka + Redis）**：承载业务事实、权限、事务 Outbox、投递留档、复盘检索与 Agent 受控工具/预算面。
- **Analysis（独立 Go 服务）**：通过 [KanaRPC](https://github.com/KanaDoodle/KanaRPC) 与 etcd 提供结构化岗位分析，支持有界执行槽、远端取消与优雅停机。
- **Search / Notify**：共享同一岗位事件流、使用独立 Kafka 消费组；Search 只维护 OpenSearch 派生索引，故障时 Core 有界回退到 MySQL 并保持权限与版本校验。
- **Preparation（Python / LangGraph）**：运行在内部网络，不持有模型密钥或数据库写权限；用户确认并经 Go 复核引用和版本后才幂等落库。
- **观测栈（按需启用）**：OpenTelemetry + Prometheus + Grafana + Tempo + k6。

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
| [系统架构](docs/architecture.md) | 模块边界、数据一致性、事件驱动与扩展设计 |
| [可靠任务调度](docs/task-scheduling.md) | MySQL Outbox、Kafka 分通道消费、租约重试与死信重放 |
| [Search 故障隔离与调优](docs/search-resilience.md) | 三层预算、带 epoch 查询熔断、1 万岗位 `pprof`/0-alloc 调优记录 |
| [KanaRPC 接入设计](docs/kanarpc-migration.md) | Worker → Analysis 迁移细节、etcd 发现与调用凭据幂等语义 |
| [Go + LangGraph 架构](docs/preparation-langgraph.md) | 双进程职责划分、能力令牌、检查点恢复与 UNKNOWN 态保护 |
| [申请闭环](docs/application-journey.md) | 选岗比较、限投留档、面试准备与复盘联动 |
| [运维与观测](docs/operations.md) / [备份恢复](docs/recovery.md) | Compose 组合部署、观测面板与数据库恢复步骤 |

---

## 隐私与许可

- 原始简历、模型 API 密钥和本地数据库备份默认被 `.gitignore` 排除，请勿提交到公开仓库。
- 项目采用 [AGPL-3.0](LICENSE) 许可协议。
