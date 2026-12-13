# Hi, I'm Mustafa 👋

I build **opinionated, local-first developer tooling**, **AI agent infrastructure**, and **zero-dependency systems software** in Python.

Everything in this portfolio is engineered with clean architecture (`ARCHITECTURE.md`), deterministic integration tests, GitHub Actions CI, and zero third-party runtime bloat.

---

## Flagship Developer-Tooling Systems

| Project | What It Solves | Key Architecture |
|---|---|---|
| [**`agent-rewind`**](https://github.com/mustafa-09121992/agent-rewind) | Deterministic time-travel debugger for multi-step AI agents | SQLite WAL append-only store, O(1) replay with 0 redundant prior LLM calls, tool-output mocking, fork lineage, OTel trace/span IDs, Web Inspector |
| [**`semfs`**](https://github.com/mustafa-09121992/semfs) | Local-first semantic file system projecting dynamic virtual folders by meaning | FUSE (`VirtualSemFS`) + OS symlink materializer, L2-normalized token+trigram embeddings + optional Ollama adapter, SQLite WAL vector index |
| [**`cloak-vault`**](https://github.com/mustafa-09121992/cloak-vault) | Zero-knowledge encrypted CLI secret vault & ephemeral secret sharing | `scrypt` + Encrypt-then-MAC (`HMAC-SHA256`), Git-backed `.cloak.json` sync, `bash`/`zsh` `cd` auto-load hook, burn-after-read relay (`410 Gone`) |
| [**`faultline`**](https://github.com/mustafa-09121992/faultline) | Local chaos engineering reverse proxy for API & webhook resilience testing | Latency jitter, HTTP 429 + `Retry-After`, HTTP 503 outages, mid-stream drops, JSON schema drift, live `/_faultline/` Control Dashboard |
| [**`diffguard`**](https://github.com/mustafa-09121992/diffguard) | Data diff & natural-language-to-SQL database migration verifier | Null-spike, truncation & numeric-drift profiling, deterministic + optional Ollama NL-to-SQL compiler with strict read-only SQL guardrails, HTML report |
| [**`ast-merge`**](https://github.com/mustafa-09121992/ast-merge) | AST-level semantic Git merge driver & conflict resolver | 3-way Python AST & JSON structural merging, format-equivalence fast path, recursive class-member merge, static call-graph context, opt-in fail-closed Ollama fallback |
| [**`deadcode-reaper`**](https://github.com/mustafa-09121992/deadcode-reaper) | Automated dead code & dependency bloat reaper | Static AST call-graph + `sys.monitoring`/`settrace` runtime tracing in SQLite WAL, PyPI import-alias audit, safe AST-span patcher with `--verify` auto-rollback |

---

## Productivity & Automation Suite

| Project | Description |
|---|---|
| [**`devbox-kit`**](https://github.com/mustafa-09121992/devbox-kit) | Zero-dependency Swiss-army developer CLI & Web Workbench (JSON, JWT, regex, hashing, encoding) |
| [**`prompt-vault`**](https://github.com/mustafa-09121992/prompt-vault) | Local-first versioned LLM prompt registry with variable templates, diffing, and Web UI |
| [**`repo-pulse`**](https://github.com/mustafa-09121992/repo-pulse) | GitHub repository health & maintenance scorecard CLI + self-contained HTML reports |
| [**`doc-mind`**](https://github.com/mustafa-09121992/doc-mind) | Local-first Markdown & code knowledge base powered by BM25 full-text search |
| [**`flow-cron`**](https://github.com/mustafa-09121992/flow-cron) | Lightweight DAG workflow & cron task scheduler with retries and live DAG monitor |

---

## Engineering Principles
- **Local-First & Zero-Dependency Core:** Every tool runs out of the box on standard Python 3.10+ with SQLite WAL and stdlib networking/crypto.
- **Documented Trade-Offs:** Flagship repositories include an `ARCHITECTURE.md` covering state machines, threat models, and data flow.
- **Deterministic Verification:** Automated `unittest` suites, throughput benchmarks, and GitHub Actions CI across Python 3.10–3.12.

## Public Roadmap
Track upcoming releases and active work on my [**Engineering & AI Roadmap**](https://github.com/users/mustafa-09121992/projects/1).
