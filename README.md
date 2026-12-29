### Marat

Building local-first AI & LLM products end-to-end: live speech-to-text, hybrid RAG with verified citations, MCP & HITL agents, evaluation harnesses, and production web/macOS apps.

---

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

`Python` · `FastAPI` · `SQLite / FTS5` · `ONNX Runtime` · `PyTorch` · `MCP` · `Claude / OpenRouter / Ollama` · `Swift / SwiftUI` · `Docker` · `Caddy` · `GitHub Actions`
