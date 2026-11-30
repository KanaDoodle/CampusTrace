# CampusTrace

CampusTrace is a Go + Python/LangGraph **campus recruiting job analysis and interview-prep agent** system covering **job ingestion, side-by-side comparison with application-quota snapshots, reliable asynchronous analysis and search, and evidence-grounded interview preparation**.

[中文](README.md) | **English** · [Core Engineering](#core-engineering) · [Architecture](#architecture) · [Quick Start](#quick-start)

---

## Core Engineering

- **Transactional Snapshots & Idempotent Submission**: Validates application quotas and freezes JD/resume snapshots inside a MySQL transaction with idempotent receipts ([docs/application-journey.md](docs/application-journey.md)).
- **Transactional Outbox + Multi-Lane Kafka Tasks**: Routes background jobs through MySQL Outbox into 10 isolated Kafka topics/consumer groups with MySQL-backed execution leases (`lease > timeout`), delivery revisions, and delayed retries ([docs/task-scheduling.md](docs/task-scheduling.md)).
- **KanaRPC Integration**: Connects `Worker → Analysis` over [KanaRPC](https://github.com/KanaDoodle/KanaRPC) (KNR2 protocol + etcd discovery) with cancellation propagation and explicit separation between pre-dispatch refusals (safe retry) and post-dispatch timeouts (`UNKNOWN`, never auto-replayed) ([docs/kanarpc-migration.md](docs/kanarpc-migration.md)).
- **Search Fault Isolation & Go Memory Tuning**: Three-tier read budgets (Core / remote Search / SQL fallback) plus an epoch-fenced read circuit breaker cut fallback P95 from **1,250 ms to 6.8 ms**; `pprof`-guided optimization brought per-document fallback matching to **0 allocs** and reduced per-request allocation by **58%** on 10k-job scans ([docs/search-resilience.md](docs/search-resilience.md)).
- **Go + Python/LangGraph Agent Control Plane**: LangGraph manages graph routing and SQLite checkpoints without holding API keys or DB write privileges; Go enforces auth, one-time capability tokens, model budgets, step-sequence idempotency, and `UNKNOWN`-state protection against duplicate paid calls ([docs/preparation-langgraph.md](docs/preparation-langgraph.md)).

---

## Architecture

```mermaid
flowchart LR
    UI["Browser"] --> API["Core API (Go)"]
    API --> SQL[("MySQL Truth / Outbox")]
    API <-->|"Capability Token Callbacks"| Prep["Preparation Agent (Python / LangGraph)"]
    Prep --> CP[("SQLite Checkpointer")]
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
