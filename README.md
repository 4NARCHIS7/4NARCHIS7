### Marat

Building production AI & full-stack products end-to-end: deterministic analytics & PostgreSQL workers, grounded LLM/RAG systems with fail-closed verification, live speech-to-text, MCP & HITL agents, evaluation harnesses, and web/macOS apps.

---

#### Featured Project: [AnomalyDesk](https://github.com/4NARCHIS7/anomaly-desk) (`v1.0.2`)

Business metrics control center, deterministic anomaly investigation engine, and safe HITL approval plane for Russian e-commerce (`WB`, `Ozon`) & `B2B (1C)` + public web demo: **[anomalydesk.217-30-10-236.sslip.io](https://anomalydesk.217-30-10-236.sslip.io/)** *(90-day RF demo dataset, no sign-up, works in RF without VPN)*.

- **0% LLM math & deterministic analytics:** strictly PostgreSQL 16 (`NUMERIC(14,2)`, zero `FLOAT`) + Python `Decimal` across 16 Alembic-managed tables ([ADR-0001](https://github.com/4NARCHIS7/anomaly-desk/blob/main/docs/decisions/ADR-0001-architecture-and-vps-budget.md), [ADR-0002](https://github.com/4NARCHIS7/anomaly-desk/blob/main/docs/decisions/ADR-0002-deterministic-math-and-fact-ledger.md)); additive **P&L Waterfall** (`Σ = Δ` to `0.00 ₽`, safe on zeros & negative margins), **3-factor Shapley** (`Orders × AOV × Buyout`), **MAD/DOW** detector with OOS exclusion & RF promo suppression (`11.11`, Black Friday, `23.02`, `08.03`), **6 RF business invariants**, and honest open-cohort **Abstention** (`409 Conflict`).
- **Grounded AI, Fail-Closed Verifier & deterministic CI harness:** `Deterministic-First` routing (`$0` when SQL + `ops_events` explain an incident), random-nonce `<untrusted_data_...>` isolation, zero-tool LLM client with atomic PostgreSQL `$0.50`/day budget cap, **4-gate Fail-Closed Verifier** (`{{F_id}}` / `{{Q_id}}`, strict `ProposedAction` enum, live `$0` Test Verifier UI), and a **38-case deterministic verifier & analytics CI harness** (**38/38 PASS**, **no live LLM calls** — `p95 2 ms` on curated & adversarial fixtures: 0 raw numbers, 100% verbatim quotes, 12 prompt-injection blocks incl. ZWSP/bidi/Roman/`.рф`, 0 weekend/promo noise FP; optional `--live-llm` mode reporting `raw_llm_pass_rate` separately).
- **PostgreSQL worker, ACID HITL & integrations:** `asyncio` **`FOR UPDATE SKIP LOCKED`** Transactional Outbox worker (backoff, lease recovery, DLQ, per-sandbox Circuit Breaker, PG `worker_heartbeat` healthcheck — zero Celery/Redis), Copy-on-Write visitor sandboxes (`FULL OUTER JOIN` CTE + TTL GC + streaming `UTF-8`/`cp1251` CSV 2-tier Circuit Breaker), optimistic-locked HITL (`version` + `idempotency_key`), **Telegram Night HITL Preview** / deep-link bot, single-connection `PG LISTEN/NOTIFY` SSE, SSRF-safe **HMAC-SHA256 Webhook Inspector**, and stdlib **CSV / 3-sheet OOXML `.xlsx` / Markdown** exports.
- **Read-only MCP server:** pure-stdlib stdio JSON-RPC 2.0 **MCP server** (`python -m backend.app.mcp`) exposing 5 analytics & evidence tools strictly inside `SET TRANSACTION READ ONLY` transactions with `untrusted_text: true` tagging.
- **Frontend, deployment & CI:** React 19 + TypeScript (`strict`, zero `any`) + Vite + Tailwind v4 + Inline SVG + `openapi-typescript` (`Mineral Ledger` UI, **111.57 KB** JS+CSS gzip, self-hosted `.woff2` with `₽` subset, **0 external CDNs**, `360px` mobile), CI-gated multi-stage GHCR image + Caddy HTTP/3 (`161 MiB` live VPS RAM across 3 healthy containers), **181 live PostgreSQL 16 tests**, **25 frontend tests** (`node --test` + `tsconfig.test.json`), `mypy --strict`, `ruff`, `alembic check`, and MIT license.

#### Featured Project: [Meeting Copilot](https://github.com/4NARCHIS7/meeting-copilot) (`v0.6.0`)

Local-first meeting assistant for work calls on macOS + public web demo: **[217-30-10-236.sslip.io](https://217-30-10-236.sslip.io/)** *(fictional archive, no sign-up)*.

- **Live macOS capture, local STT & speaker diarization:** native Swift menu-bar & desktop app (`ScreenCaptureKit` + Core Audio + `WKWebView`) capturing **Me / Them** without virtual drivers; **GigaAM-v4** (default) + `MLX Whisper` benchmarked on mixed RU/EN speech (~0.7 s p50 live latency, [ADR 0009](https://github.com/4NARCHIS7/meeting-copilot/blob/main/docs/decisions/0009-stt-engine-gigaam.md)), Silero VAD, echo suppression, offline speaker diarization (CAM++ ONNX) with turn cutting (`pyannote segmentation-3.0`: **5.4%** attribution error on 16 held-out AMI meetings, [ADR 0013](https://github.com/4NARCHIS7/meeting-copilot/blob/main/docs/decisions/0013-speakers.md) & [0014](https://github.com/4NARCHIS7/meeting-copilot/blob/main/docs/decisions/0014-speaker-turns.md)), editable IT glossary with hot-reload, and zero audio retention.
- **Grounded Hybrid RAG:** SQLite FTS5 + `multilingual-e5-small` (ONNX Runtime) fused with RRF (eval corpus: **recall@5 96%, p95 8 ms**), retrieval debugger, server-side verbatim citation verification or honest refusal, prompt-injection defenses, single-meeting Q&A, delta rolling summaries, deterministic secret redaction (`[REDACTED]`), and hard daily budget caps.
- **Connected folders (Office + Vision OCR):** isolated parser worker for `.docx` / `.pptx` / `.xlsx` / `.pdf` and macOS Vision OCR (benchmarked on 1,000 files: 56 s initial index, 14 ms unchanged re-check, [ADR 0007](https://github.com/4NARCHIS7/meeting-copilot/blob/main/docs/decisions/0007-connected-folders.md)).
- **MCP server & HITL GitHub Issues agent:** thin-proxy local read-only stdio **MCP server** (`mc mcp`, `< 60 MB` RSS SQLite fallback) for Claude Code / Claude Desktop / Cursor, plus a post-call HITL **GitHub Issues** agent with quote verification, editable drafts, explicit confirmation gate, SQLite idempotency, and rollback ([ADR 0010](https://github.com/4NARCHIS7/meeting-copilot/blob/main/docs/decisions/0010-mcp-server-and-hitl-github-agent.md)).
- **Web UI, deployment & CI:** FastAPI + SSE + Preact/htm (strict CSP, Obsidian `.md` export, speaker timeline, light/dark themes), Docker + Caddy public demo with per-visitor sandboxes, **907 offline Python tests** (93% coverage), **38 JS tests** (`node --test` + Biome), **41 Swift tests**, `mypy`, `ruff`, and **14 ADRs**.

#### Other Public Work

- **[pbr-relighting-studio](https://github.com/4NARCHIS7/pbr-relighting-studio)** — Real-time 2.5D PBR WebGL2 HDR relighting studio with 7-map raymarched shadows, caustics, and BYOK Gemini API map generation.

#### Stack

`Python` · `FastAPI` · `PostgreSQL 16` · `Alembic` · `SQLite / FTS5` · `React / TypeScript` · `Tailwind v4` · `ONNX Runtime` · `PyTorch` · `MCP` · `Claude / DeepSeek / OpenRouter / Ollama` · `Swift / SwiftUI` · `Docker` · `Caddy` · `GitHub Actions`
