<img src="assets/banner.svg?v=3" alt="Chayapol Promsavana — Agentic AI Developer, Full Stack Developer, Systems Architect">

## Chayapol Promsavana

A solo developer. My work is harness engineering: I build the layer that turns a model into something that works on a
real computer, and then I use that layer for every job I have. I make the tool I need, and hand it to anyone who
needs the same thing.

<img src="assets/stack.svg?v=3" alt="Stack: many languages used, these three shipped">

## The stack

Aetox harness is Go with a Wails 2 shell and a Svelte 5 + TypeScript front end, SQLite under the app, and Python
where a model or OCR has to run. Aetox runtime is a Rust host around V8 with a Go command line. The years before are
in the image above — PHP and Laravel, Next.js, C++ — and Qdrant, PostgreSQL and MongoDB still come out when a job is
shaped that way.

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

**Aetox runtime — the layer under it, and my own.** A JavaScript and TypeScript runtime that sits where Node sits,
built first for the thing that runs code fifty times an hour: a fresh V8 isolate per job, TypeScript stripped instead
of compiled, `fs`, `net` and `env` granted by name, a memory cap that kills the one job and lets the rest finish. On
ten ES-module fixtures it ran 372 ms against Node 22's 4,098 ms, at 33 MB peak against 62, and the harness's own
Svelte tests run inside a real browser page on it.

The intention is an ecosystem I own end to end — runtime, toolchain, harness — so the tools I build stand on parts I
understand. I use it myself every day.

[The repository](https://github.com/Mikedev115/aetox-runtime) · [releases](https://github.com/Mikedev115/aetox-runtime/releases)

**Before that, and beside it:**

- **AI-Robot-Guide** — a tour-guide robot for Nan that took a national gold medal; it runs on the web, LINE OA and
  the robot itself, on two brains (Gemini for depth, Llama for speed) over Qdrant, MongoDB and Redis. I led the
  system architecture and built the core system.
- **BookMind** — took a traditional RAG pipeline and made it agentic: HyDE query rewriting, hybrid dense + BM25
  search, adaptive reranking, live web search and sentence-level compression, rebuilt into separate API, service,
  retrieval and agentic layers.

## Elsewhere

- [dev.to/mikedev115](https://dev.to/mikedev115) — notes from building the harness
- [aetox-skills](https://github.com/aetox-skills) — skills you can install and read

## Talking to me

Thai or English, both fine. A bug report with the version and the log gets my attention faster than anything else —
the [CONTRIBUTING](https://github.com/Mikedev115/Aetox-Harness/blob/main/CONTRIBUTING.md) page says what helps.
