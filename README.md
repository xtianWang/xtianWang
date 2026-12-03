# Hi, I'm Xiaotian Wang (`xtianWang`) 👋

CS Undergraduate (Class of 2028) · Focusing on **AI/Agent Engineering** & **Python High-Concurrency Backend**.

---

## Featured Projects

### 1. [BugFlow](https://github.com/xtianWang/BugFlow) — Controlled AI Debug Agent & Issue Tracker
> V3.2 FastAPI Issue Tracker + Controlled AI Debug Agent & 9-Tool MCP Server · 218 offline pytest tests passing

- **Agentic Architecture**: Built a controlled debugging workflow with Hybrid RAG memory, 0-token AST spec compiler, and patch lineage tracking.
- **Security & Isolation**: Executes untrusted code patches inside a **gVisor (`runsc`) sandbox** with strict verification gates.
- **MCP Integration**: Exposes a 9-tool Model Context Protocol (MCP) server for structured agent-environment interaction.
- **Gateway Integration**: Verified mock chat caching with MiniLLM-Gateway on [`feat/v4-lab`](https://github.com/xtianWang/BugFlow/blob/feat/v4-lab/docs/GATEWAY_INTEGRATION.md). Two identical requests produced a cache miss followed by a hit.

### 2. [MiniLLM-Gateway](https://github.com/xtianWang/MiniLLM-Gateway) — High-Concurrency Async LLM Gateway
> v1.3 · Lightweight OpenAI-compatible async LLM gateway + offline benchmark CLI (~1,900 LOC, zero external middleware)

- **Async Networking & Streaming**: FastAPI `lifespan`-managed shared `httpx.AsyncClient` connection pool, zero-buffer SSE token streaming with cancellation-safe resource cleanup, and `X-Request-ID` structured JSON access logs.
- **Resilience & Concurrency Control**: Per-API-key async Token Bucket rate limiter (`429` + `Retry-After`), 3-state Circuit Breaker FSM (`CLOSED → OPEN → HALF_OPEN`), multi-upstream failover, TTL+LRU cache, and `asyncio.Future`-based **Singleflight** request coalescing.
- **Observability & Offline Verification**: Built-in sliding-window P50/P95/P99 latency & TTFT metrics (JSON + Prometheus), fault-injecting Mock LLM upstream, process-isolated benchmark suite, 47 passing async unit/integration tests, live SSE `/dashboard`, GitHub Actions CI, and Docker support.

### 3. [MiniHybridDB](https://github.com/xtianWang/MiniHybridDB) — Hybrid Vector & BM25 Search Engine
> Lightweight hybrid retrieval engine from scratch (HNSW + BM25 + RRF + WAL/Snapshot + FastAPI + Recall/QPS bench CLI)

- **Hybrid Retrieval**: Implemented **HNSW** approximate nearest-neighbor graph index (`cosine`/`L2`), **BM25** inverted index, and **RRF (Reciprocal Rank Fusion)** with metadata filtering.
- **Durability & Concurrency**: Append-only **WAL** with `fsync` rollback protection + atomic Snapshot recovery, protected by read-write locks and verified with 27 passing unit/integration tests.
- **Retrieval Benchmarks**: The [benchmark CLI](https://github.com/xtianWang/MiniHybridDB/blob/master/minihybriddb/bench.py) sweeps HNSW `efSearch` to measure Recall@10, QPS, and latency, and reports QPS and latency for hybrid retrieval. [Benchmark results](https://github.com/xtianWang/MiniHybridDB/blob/master/README.md)

### 4. Developer & Agent Tooling
- **[coding-worker-dispatcher](https://github.com/xtianWang/coding-worker-dispatcher)**: Explicit local coding-worker dispatch with bounded execution and Git evidence.
- **[backend-issue-fixer-skill](https://github.com/xtianWang/backend-issue-fixer-skill)**: Evidence-driven backend bug-fixing skill emphasizing regression testing, minimal diffs, and hygiene.

---

## Open Source Contributions

- **[redis/redis-py #4726](https://github.com/redis/redis-py/pull/4726)**: Fixes awaitable handler support in asyncio PubSub and `KeyspaceNotifications` (under review).
- **[aio-libs/aiohttp #14579](https://github.com/aio-libs/aiohttp/pull/14579)**: Fixes `FormData.add_field()` mutating `_is_multipart` before argument validation completes (under review).
- **[encode/httpx #3890](https://github.com/encode/httpx/pull/3890)**: Fixes `_parse_header_links()` when a Link parameter value contains `=` (under review).
- **[chroma-core/chroma #8053](https://github.com/chroma-core/chroma/pull/8053)**: Rejects list operands for `$eq` and `$ne` in `validate_where()` to match backend parser behavior (under review).
- **[fastapi/fastapi #16860](https://github.com/fastapi/fastapi/pull/16860)**: Recursively encodes `Enum` values in `jsonable_encoder()` (under review).
- **[pytest-dev/pytest #15529](https://github.com/pytest-dev/pytest/pull/15529)**: Rejects absolute basenames in `TempPathFactory.mktemp()` (under review).

---

## Tech Stack
- **Languages**: Python, C/C++, SQL
- **Backend & Async**: FastAPI, asyncio, httpx, Uvicorn, Pydantic, Docker, GitHub Actions
- **AI / Agent**: LLM Gateway & Routing, MCP (Model Context Protocol), Hybrid RAG, Sandboxed Execution (gVisor)

---

📫 **Contact**: [811850735@qq.com](mailto:811850735@qq.com)
