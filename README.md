<img src="assets/banner.svg?v=3" alt="Chayapol Promsavana — Agentic AI Developer, Full Stack Developer, Systems Architect">

## Chayapol Promsavana

A solo developer. My work is harness engineering: I build the layer that turns a model into something that works on a
real computer, and then I use that layer for every job I have. I make the tool I need, and hand it to anyone who
needs the same thing.

<img src="assets/stack.svg?v=4" alt="Stack: many languages used, these three shipped">

## The stack

Aetox harness is Go with a Wails 2 shell and a Svelte 5 + TypeScript front end, SQLite under the app, and Python
where a model or OCR has to run. Aetox runtime is a Rust host around V8 with a Go command line. The years before are
in the image above — PHP and Laravel, Next.js, C++ — and Qdrant, PostgreSQL and MongoDB still come out when a job is
shaped that way. From here on, a new front end is Svelte 5 with TypeScript and Tailwind — the panels that ship today
stay hand-written CSS, and I do not go back to rewrite what already works.

## How I work

I built the workflow before I built the product. Aetox harness runs two modes on one memory: an assistant that keeps
what we decided and what is still open, and a code desk where a whole job goes out to agents that read the project,
write the code and run the tests.

The architecture, the plan and the scope are mine. The code I have AI write, plainly, without pretending otherwise.
What I do not hand over is the check: I run the thing, look at the screen and read the number before the work is
called done. A good system can be measured in numbers that compare; it does not need to be sold with words.

## What I have built

**Aetox harness — the flagship.** Where AI actually works on your computer: a real terminal and a real browser,
documents and code in real projects, and its own work checked before it says done. The skills are tuned with the
harness, so what shows is the model's strength. Data stays on your machine, and the context architecture reaches
every skill, tool and memory while loading only what the job uses.

[The site](https://mikedev115.github.io/Aetox-landing/) · [the repository](https://github.com/Mikedev115/Aetox-Harness) · [what's new](https://github.com/Mikedev115/Aetox-Harness/releases)

**Aetox runtime — the layer under it, and my own.** A JavaScript and TypeScript runtime built for the one job Node
and Bun were not: code a model wrote, arriving on someone else's machine. It does not try to sit where Node sits.
Each job gets a fresh V8 isolate; `fs`, `net` and `env` are granted by name; a memory cap kills the one job and lets
the rest finish; a deterministic mode replays a failure exactly. TypeScript is transformed in full — enum, namespace,
parameter properties, decorators, JSX — so the file an agent writes is the file that runs. On the 154-file floor
corpus it ran 16.9 ms a file against Node's 55.7, at 32.9 MB peak, on the same NTFS disk. Three of the harness's own
Svelte tests run inside it unchanged.

The intention is an ecosystem I own end to end — runtime, toolchain, harness — so the tools I build stand on parts I
understand, and a change in one is mine to make.

[The repository](https://github.com/Mikedev115/aetox-runtime) · [releases](https://github.com/Mikedev115/aetox-runtime/releases)

**Before that, and beside it:**

- **AI-Robot-Guide** — a tour-guide robot for Nan that took a national gold medal; it runs on the web, LINE OA and
the robot itself, on two brains (Gemini for depth, Llama for speed) over Qdrant, MongoDB and Redis. I led the
system architecture and built the core system.
- **BookMind** — took a traditional RAG pipeline and made it agentic: HyDE query rewriting, hybrid dense + BM25
search, adaptive reranking, live web search and sentence-level compression, rebuilt into separate API, service,
retrieval and agentic layers.

## Backend & Enterprise Systems

**ALM X IMPACT — tennis venue platform.** A booking, membership and payment system for a tennis club: FastAPI and
async SQLAlchemy over PostgreSQL, three schemas (`public` legacy, `app`, `billing`), 69 SQL migrations and 40+
tables, with a `business_unit_id` boundary on the core tables. Access is role-gated — admin, manager, staff, court
admin, coach — down to page and action level. Money runs on a wallet ledger with holds and an audit log; admin money
actions require an `idempotency_key`, and a replay returns the original result or `IDEMPOTENCY_CONFLICT`. Queue
workers claim jobs with `FOR UPDATE SKIP LOCKED` and a lease, so replicas do not double-process. Payment settles
through 2C2P (checkout, webhook, inquiry), messages leave through a LINE OA outbox, and the service exposes
`/healthz` and `/readyz`.

**หลังบ้าน (backoffice).** A local-first business back office for small Thai businesses: a two-book ledger
(business and personal), eight Thai commercial document types, reports and reminders, on one local database file.
Money is integer satang end to end; every change to master data lands in an audit log with soft delete; one
business-rule layer serves the CLI, the local HTTP API and the scheduler; every command answers `--json`, so an AI
assistant works on the same data as the person.

## Security

Security is built into the harness rather than sold beside it. Aetox runtime gives every job its own V8
isolate, grants `fs`, `net` and `env` by name, and caps memory per job. Two public skills cover the code
side: [aetox-security](https://github.com/aetox-skills/aetox-security) writes against OWASP Top 10:2025
and CWE Top 25 per unit, and [aetox-security-audit](https://github.com/aetox-skills/aetox-security-audit)
builds a threat model, hunts in read-only, and puts every finding through a fresh verifier that tries
to refute it.

## Elsewhere

- [dev.to/mikedev115](https://dev.to/mikedev115) — notes from building the harness
- [aetox-skills](https://github.com/aetox-skills) — skills you can install and read
- [Aetox Harness Community Thailand](https://www.facebook.com/groups/1752800796036418/) — the Thai user group, where
releases and problems get posted

## Talking to me

Thai or English, both fine. A bug report with the version and the log gets my attention faster than anything else —
the [CONTRIBUTING](https://github.com/Mikedev115/Aetox-Harness/blob/main/CONTRIBUTING.md) page says what helps.