### Marat

Building local-first AI & LLM products end-to-end: live speech-to-text, hybrid RAG with verified citations, evaluation harnesses, and production web/macOS apps.

---

#### Featured Project: [Meeting Copilot](https://github.com/4NARCHIS7/meeting-copilot) (`v0.4.0`)

Local-first meeting assistant for work calls on macOS + public web demo: **[217-30-10-236.sslip.io](https://217-30-10-236.sslip.io/)** *(fictional archive, no sign-up)*.

- **Live macOS capture & local STT:** native Swift menu-bar app (`ScreenCaptureKit` + Core Audio) capturing **Me / Them** without virtual drivers; **GigaAM-v4** (default) + `MLX Whisper` benchmarked on mixed RU/EN speech (~0.7 s p50 live latency; filler-word, p95 tail, and glossary trade-offs documented in [ADR 0009](https://github.com/4NARCHIS7/meeting-copilot/blob/main/docs/decisions/0009-stt-engine-gigaam.md)), Silero VAD, echo suppression, zero audio retention.
- **Grounded Hybrid RAG:** SQLite FTS5 + `multilingual-e5-small` (ONNX Runtime) fused with RRF (eval corpus: **recall@5 96%, p95 8 ms**), server-side verbatim citation verification or honest refusal, prompt-injection defenses, delta rolling summaries, and hard daily budget caps.
- **Connected folders (Office + Vision OCR):** isolated parser worker for `.docx` / `.pptx` / `.xlsx` / `.pdf` and macOS Vision OCR (benchmarked on 1,000 files: 56 s initial index, 14 ms unchanged re-check).
- **Web UI, deployment & CI:** FastAPI + SSE + Preact/htm (strict CSP), Docker + Caddy public demo with per-visitor sandboxes, **716 offline Python unit/API tests (fake engines)**, **40 Swift tests**, `mypy`, `ruff`, and 9 ADRs.

#### Other Public Work

- **[pbr-relighting-studio](https://github.com/4NARCHIS7/pbr-relighting-studio)** — Real-time 2.5D PBR WebGL2 HDR relighting studio with 7-map raymarched shadows, caustics, and BYOK Gemini API map generation.

#### Stack

`Python` · `FastAPI` · `SQLite / FTS5` · `ONNX Runtime` · `PyTorch` · `Claude / OpenRouter / Ollama` · `Swift / SwiftUI` · `Docker` · `Caddy` · `GitHub Actions`
