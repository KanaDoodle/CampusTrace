# CampusTrace

CampusTrace is a Go + Python/LangGraph **campus recruiting job analysis and interview-prep agent** system covering job ingestion and search, side-by-side company role comparison, controlled batch LLM analysis, and evidence-grounded interview preparation.

[中文](README.md) | **English** · [Core Engineering](#core-engineering) · [Architecture](#architecture) · [Quick Start](#quick-start)

---

## Core Engineering

- **LangGraph Orchestration + Go Hybrid Retrieval**: Python/LangGraph handles interview-prep graph routing and SQLite WAL checkpoints without holding API keys or DB write privileges; Go executes **BM25 + vector hybrid retrieval (RRF fusion & optional rerank)**, LLM calls, verbatim citation checks, and human-confirmed writes via one-time capability tokens ([docs/preparation-langgraph.md](docs/preparation-langgraph.md)).
- **Redis Lua Rate Limiting & MySQL LLM Concurrency Control**: Sliding-window rate limiting via Redis ZSet + Lua (server `TIME`) and `SETNX` + Lua distributed leases prevent duplicate triggers; MySQL pool locks and ledger rows bound cross-instance concurrency/quotas and hold timed-out calls in `UNKNOWN` state to prevent duplicate billing ([docs/architecture.md](docs/architecture.md)).
- **Transactional Outbox, Multi-Lane Kafka & KanaRPC**: Routes slow ingestion/analysis jobs via MySQL Outbox into 10 isolated Kafka task lanes with manual post-settlement commits, fans out job mutations to independent `search` and `notify` services, and isolates `analysis` behind [KanaRPC](https://github.com/KanaDoodle/KanaRPC) + etcd discovery ([docs/task-scheduling.md](docs/task-scheduling.md), [docs/kanarpc-migration.md](docs/kanarpc-migration.md)).
- **OpenSearch Fault Isolation & MySQL Fallback**: Independent OpenSearch service synced via Kafka with read circuit breaking (isolated from index writes), fallback timeout budgets, background probes, MySQL permission/hash re-hydration, and buffer-reused MySQL fallback scanning ([docs/search-resilience.md](docs/search-resilience.md)).

---

## Architecture

```mermaid
flowchart LR
    UI["Browser"] --> API["Core API (Go)"]
    API --> SQL[("MySQL Truth / Outbox")]
    API --> Redis[("Redis Rate Limit / Locks / Sessions")]
    API <-->|"Capability Token Callbacks"| Prep["Preparation Agent (Python / LangGraph)"]
    Prep --> CP[("SQLite WAL Checkpointer")]
    SQL --> Tasks[("Kafka Task Topics")]
    Tasks --> Worker["Core Worker (Go)"]
    Worker --> SQL
    Worker -->|"KanaRPC (KNR2)"| Analysis["Analysis Service (Go)"]
    Analysis -. "Lease" .-> Etcd[("etcd")]
    API -->|"HTTP + Circuit Breaker"| Search["Search Service (Go)"]
    Search --> OS[("OpenSearch")]
    Worker -. "Job Events" .-> Events[("Kafka Job Events")]
    Events -. "Independent Group" .-> Search
    Events -. "Independent Group" .-> Notify["Notify (Go)"]
    Notify --> SQL
```

---

## Quick Start

Requires **Go 1.27.3+, Git, Docker, and Docker Compose**:

```sh
git clone https://github.com/KanaDoodle/CampusTrace.git
cd CampusTrace
./campustrace start --open
```

Or run an isolated 5-minute synthetic demo (no LLM API key required):

```sh
sh scripts/journey-local.sh demo
```

## Verification

```sh
export GOWORK=off
go build ./...
go vet ./...
go test -count=1 ./...
go test -race -count=1 ./internal/...
node --test web/*.test.cjs
make verify-boundary
```

Licensed under [AGPL-3.0](LICENSE).
