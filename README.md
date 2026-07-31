# Mark Mandryk

Senior Backend Developer / Tech Lead, 9+ years (PHP·Laravel·PostgreSQL) — building AI/agent systems in production since 2023.

## What to look at

Agent infrastructure — MCP servers, each built around a different hard part of the protocol:

- **[mcp-artisan](https://github.com/0mandrock1/mcp-artisan)** — read-only MCP server over a Laravel codebase. An agent can answer "which routes are unauthenticated?" without gaining the ability to run a console command, edit a controller or read `.env`. The restrictions are structural, not conventional.
- **[mcp-vpsobs](https://github.com/0mandrock1/mcp-vpsobs)** — read-only observability for a single Linux host. No command string, no write path anywhere in the code, a YAML allowlist that denies before a subprocess starts, and a redaction pass over every byte returned.
- **[mcp-esp32](https://github.com/0mandrock1/mcp-esp32)** — ESP32 / MicroPython over MCP: progress notifications, mid-flash cancellation and structured failures, plus a fault-injecting simulator so all of it is testable without a board. 37 tests, no hardware required.

Retrieval — the three pieces of a RAG stack I care most about getting right:

- **[rag-eval](https://github.com/0mandrock1/rag-eval)** — offline evaluation harness for the retrieval stage. Metrics from a golden set with no model key required, and a `compare` command that fails the build when recall regresses.
- **[rag-lab](https://github.com/0mandrock1/rag-lab)** — measured comparison of retrieval configurations on a Ukrainian corpus. Postgres ships no Ukrainian dictionary, so `to_tsvector('simple', ...)` treats every inflected form as an unrelated lexeme and recall drops silently.
- **[rag-tenant](https://github.com/0mandrock1/rag-tenant)** — multi-tenant RAG service where isolation is enforced by Postgres row-level security. There is no `WHERE tenant_id = ...` in the application code, and a test asserts there never is.

Older work:

- **[schedule-tracker](https://github.com/0mandrock1/schedule-tracker)** — self-hosted task tracker using Google Calendar as the database; OAuth, systemd service, optimistic UI.
- **[sonargale](https://github.com/0mandrock1/sonargale)** — generative audio/visual instrument (WebGL2 + WebAudio) with its own WebSocket relay and a CI shader-compile gate.
- **[earForge](https://github.com/0mandrock1/earForge)** — ear-training PWA with spaced-repetition scheduling and a self-hosted leaderboard service.

## Stack

- **Backend:** PHP 8.4, Laravel, PostgreSQL, MySQL, MongoDB, Node.js, Python
- **Cloud/infra:** AWS (ECS/Fargate, EC2, S3, RDS), Terraform, Pulumi, GitHub Actions, Docker, nginx, systemd, Linux
- **AI/agents:** Claude API, custom MCP servers, LangChain, RAG + vector stores, multi-agent orchestration (56-agent Claude Code setup, 51 modular skills), LLM output evaluation

## Available for remote contract work

Senior backend / tech lead, or LLM/agent systems.

- Email: 0mandrock1@gmail.com
- LinkedIn: [linkedin.com/in/markmandryk](https://linkedin.com/in/markmandryk)
- Resume: [PDF](https://mandrock-files.duckdns.org/cv/Mark_Mandryk_Resume_Full.pdf)
