<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:6EE7B7,50:A78BFA,100:3B82F6&height=200&section=header&text=Gentry&fontSize=54&fontColor=ffffff&desc=Systems%20Engineer%20%C2%B7%20Zero-Allocation%20Go%20%C2%B7%20Founder&descAlignY=74&descSize=16&animation=fadeIn" alt="Gentry — Systems Engineer" />

<a href="https://github.com/xDarkicex/libravdb">
  <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=24&duration=3000&pause=1200&color=6EE7B7&center=true&vCenter=true&width=780&height=64&lines=Systems%20Engineer%20%C2%B7%20Zero-Allocation%20Go;Author%20of%20LibraVDB%20%E2%80%94%20SQL%20%2B%20Graph%20%2B%20Vector%20%2B%20Temporal;Off-heap%20allocators%20%C2%B7%20lock-free%20caches%20%C2%B7%20SAT%20solvers;Local-first%20tooling%20for%20AI%20coding%20agents" alt="Systems Engineer · Zero-Allocation Go · Author of LibraVDB" />
</a>

<br/>

![Focus](https://img.shields.io/badge/Focus-Zero--Allocation%20Go-6EE7B7?style=flat-square&labelColor=0d1117)
![Database](https://img.shields.io/badge/Database-LibraVDB-A78BFA?style=flat-square&labelColor=0d1117)
![Location](https://img.shields.io/badge/Location-California-3B82F6?style=flat-square&labelColor=0d1117)
![Followers](https://img.shields.io/github/followers/xDarkicex?style=flat-square&label=followers&color=6EE7B7&labelColor=0d1117)

</div>

---

## 👤 About

**Systems engineer** building performance infrastructure in **Go** — and the author of **[LibraVDB](https://github.com/xDarkicex/libravdb)**, a single-file embedded database that answers relational, graph, vector and temporal queries from one SQL surface.

My work sits where the abstraction runs out: off-heap memory allocators, lock-free caches, zero-allocation routers and classifiers, SWAR lexers, BDDs and CDCL SAT solvers. Lately that has centred on the **LibraVDB ecosystem** — the engine, its query lexer, a cognitive memory daemon with an MCP server, and CLI tooling that gives AI coding agents durable memory, workflows, messaging and execution on top of it.

| | |
|:---|:---|
| **Role** | Founder & systems engineer, independent practice |
| **Location** | California |
| **Focus** | Zero-allocation systems · embedded databases · reasoning engines · AI agent infrastructure |
| **Primary stack** | Go · Rust · Python · C++ · TypeScript |
| **Website** | [bitdev.io](https://bitdev.io) |

---

## 🛠️ Stack & Languages

<div align="center">
  <img src="https://skillicons.dev/icons?i=go,rust,python,ts,js,c,cpp,linux,docker,postgres,redis,git,bash&perline=13" alt="Go, Rust, Python, TypeScript, JavaScript, C, C++, Linux, Docker, PostgreSQL, Redis, Git, Bash" />
</div>

<img src="assets/languages.svg" width="100%" alt="Language footprint — Go 52.9%, CSS/HTML 14.9%, JavaScript 10.9%, C 5.6%, Python 5.2%, C++ 3.4%, TypeScript 2.7%, Odin 1.0%, Shell 0.8%" />

| Area | What I build | Projects |
|:---|:---|:---|
| **Embedded databases** | Single-file engines answering SQL, graph, vector and temporal queries | `libravdb` · `lexer` · `mneme` |
| **Memory & concurrency** | Off-heap allocators, lock-free caches, zero-allocation data structures | `memory` · `liteLRU` · `gobdd` |
| **Networking & documents** | Radix routers, template runtimes, Markdown/HTML engines | `nanite` · `nanite-gsx` · `pupate` |
| **Classification & inference** | Zero-allocation NLP, conformal prediction, request routing | `steady` · `switchboard` |
| **Reasoning** | Classical, modal, temporal and fuzzy logic; CDCL SAT | `logic` · `gobdd` |
| **Agent tooling** | Skills, task DAGs, relays, MCP servers, calculators | `libra-skill` · `mneme` · `libra-relay` · `libra-exec` · `calc-cli` |

---

## 🗄️ Flagship — LibraVDB

<div align="center">

[![Go](https://img.shields.io/badge/Go-1.25.7%2B-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue?style=flat-square)](https://github.com/xDarkicex/libravdb/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/xDarkicex/libravdb?style=flat-square&label=stars&color=6EE7B7)](https://github.com/xDarkicex/libravdb)
[![pgwire](https://img.shields.io/badge/pgwire-compatible-A78BFA?style=flat-square)](https://github.com/xDarkicex/libravdb)
[![WAL](https://img.shields.io/badge/WAL-backed-3B82F6?style=flat-square)](https://github.com/xDarkicex/libravdb)

*Relational tables, graph relationships, vector search and history in one file.*

</div>

**[LibraVDB](https://github.com/xDarkicex/libravdb)** embeds in your Go application. One SQL surface — and one query — can follow graph edges with `MATCH`, filter rows, rank matches by vector similarity with `<->`, and read the database as it was at a past LSN with `QueryAtLSN`. Storage is WAL-backed, and the daemon speaks `pgwire`.

```sql
SELECT r.id AS runbook, r.embedding <-> $symptoms AS distance
FROM resources s JOIN MATCH (s)-[:USES]->(r)
WHERE s.name = 'checkout' AND r.status = 'approved'
ORDER BY distance, runbook
LIMIT 1
```

### The LibraVDB ecosystem

| Project | What it is | Stack |
|:---|:---|:---:|
| **[libravdb](https://github.com/xDarkicex/libravdb)** | Single-file embedded database — relational SQL, graph, vector, temporal | Go |
| **[lexer](https://github.com/xDarkicex/lexer)** | SWAR-accelerated lexer for the LibraVDB query language | Go |
| **[mneme](https://github.com/xDarkicex/mneme)** | Spec-driven task DAG & durable project memory for humans and coding agents | Go |
| **[libra-skill](https://github.com/xDarkicex/libra-skill)** | Versioned, queryable knowledge and durable workflows for coding agents — one Go CLI, no daemon | Go |
| **[libra-skill-hub](https://github.com/xDarkicex/libra-skill-hub)** | Published skill library (11 skills) for the libra-skill CLI | Skills |
| **[libra-relay](https://github.com/xDarkicex/libra-relay)** | Zero-daemon embedded multi-agent communication relay over per-project LibraVDB | Go |
| **[libra-exec](https://github.com/xDarkicex/libra-exec)** | Deterministic, parent-authored delegated execution over LibraVDB | Go |
| **[mcp-libravdb-server](https://github.com/xDarkicex/mcp-libravdb-server)** | Official MCP server for the libravdbd cognitive memory kernel | Go |
| **[openclaw-memory-libravdb](https://github.com/xDarkicex/openclaw-memory-libravdb)** | Local-first memory engine for OpenClaw — hybrid vector recall, compaction, gating (npm) | TypeScript |
| **[hermes-memory-libravdb](https://github.com/xDarkicex/hermes-memory-libravdb)** | Official Hermes libraVDB memory plugin | Python |

---

## 🧱 Core Systems & Libraries

Built for zero allocations, off-heap memory and deterministic behaviour on hot paths.

| Project | What it does | Stack |
|:---|:---|:---:|
| **[nanite](https://github.com/xDarkicex/nanite)** | Radix HTTP router for Go — Express-style API, middleware, WebSocket. ~654 ns/op static and ~491 ns/op with params at **0 allocs/op** on Apple M2 (Go 1.25.7) | Go |
| **[nanite-gsx](https://github.com/xDarkicex/nanite-gsx)** | React-style template file format for Go and the nanite framework | Go |
| **[memory](https://github.com/xDarkicex/memory)** | Off-heap allocator — lock-free slab allocation, generation-safe `Reset`, huge page support | Go |
| **[steady](https://github.com/xDarkicex/steady)** | Zero-allocation text classification — byte-level n-gram embeddings, OVA logistic regression, Platt scaling, conformal prediction; sub-millisecond, GC-free | Go |
| **[switchboard](https://github.com/xDarkicex/switchboard)** | Zero-alloc, mmap-backed AI proxy — classifies video-generation prompts across 8 dimensions and routes to the cheapest capable provider | Go |
| **[liteLRU](https://github.com/xDarkicex/liteLRU)** | 100% lock-free LRU cache with a hybrid memory architecture, built for the nanite router's hot path | Go |
| **[gobdd](https://github.com/xDarkicex/gobdd)** | Zero-allocation OBDDs for Go — full Buddy parity, off-heap memory, level indirection, modal logic integration | Go |
| **[logic](https://github.com/xDarkicex/logic)** | Complete reasoning engine in pure Go — classical, Kissat-derived CDCL SAT, modal (Kripke), LTL/epistemic, fuzzy; 670+ tests, race-clean | Go |
| **[pupate](https://github.com/xDarkicex/pupate)** | High-throughput Markdown ⇄ HTML conversion and document ingestion engine with pooled SoA storage | Go |
| **[calc-cli](https://github.com/xDarkicex/calc-cli)** | Deterministic math & bitwise calculator for AI agents — exact rationals, symbolic algebra, JSON/JSONL — built on libqalculate | Go · C++ |
| **[pidpeek](https://github.com/xDarkicex/pidpeek)** | Cross-platform process metrics (RSS, VMS, CPU time, threads) — no CGO, no shell execution | Go |

---

## 🗺️ The Stack at a Glance

<img src="assets/stack.svg" width="100%" alt="The stack at a glance: agent tooling (libra-skill, mneme, libra-relay, libra-exec, mcp-libravdb-server, openclaw-memory), services (switchboard, calc-cli, nanite, nanite-gsx, pupate), primitives (memory, liteLRU, steady, gobdd, logic, lexer) and libravdb" />

---

## 📊 GitHub

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=xDarkicex&theme=github_dark" alt="xDarkicex — GitHub profile summary and contribution graph" width="90%" />

<img src="https://streak-stats.demolab.com/?user=xDarkicex&theme=dark&hide_border=true&background=0d1117&stroke=30363d&ring=6EE7B7&fire=A78BFA&currStreakNum=c9d1d9&sideNums=c9d1d9&currStreakLabel=6EE7B7&sideLabels=8b949e&dates=6e7681" alt="GitHub streak stats" width="70%" />

</div>

---

## 🎯 How I Engineer

- **Zero allocations in hot paths.** Heap traffic is a design decision. I default it to none and prove it with `go test -benchmem`.
- **Own the primitive.** When the ecosystem stops one abstraction short — allocators, caches, routers, lexers, parsers, solvers — I build it.
- **Benchmarks over adjectives.** Numbers come from named hardware and reproducible benchmarks, not marketing.
- **One binary, one file.** Tools should be embeddable: a single CLI, a single database file, no daemon when the work doesn't need one. (`libra-skill` ships with zero daemon and zero LLM calls.)
- **Measure, then optimise.** Algorithmic improvements first; micro-optimisation only after profiling says so.

## 🔭 Current Focus — 2026

- **LibraVDB** — advancing the engine, the pgwire surface and temporal queries
- **Agent infrastructure** — `libra-skill`, `libra-relay`, `libra-exec` and `mneme` for Claude Code, Codex, Cursor and other agents
- **Zero-allocation libraries** — `nanite` / `nanite-gsx`, `steady`, `memory`, `switchboard`
- **Reasoning engine** — `logic` and `gobdd`

---

<div align="center">

**[GitHub](https://github.com/xDarkicex)** · **[Website](https://bitdev.io)** · **[LibraVDB](https://github.com/xDarkicex/libravdb)**

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:6EE7B7,50:A78BFA,100:3B82F6&height=140&section=footer" alt="" />

</div>
