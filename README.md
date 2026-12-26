<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:6EE7B7,50:A78BFA,100:3B82F6&height=200&section=header&text=Gentry&fontSize=50&fontColor=ffffff&desc=Systems%20Engineer%20%C2%B7%20Zero-Allocation%20Go%20%C2%B7%20Founder&fontAlignY=36&descAlignY=57&descSize=16&animation=fadeIn" alt="Gentry — Systems Engineer" />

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

## <img src="https://api.iconify.design/lucide/user-round.svg?color=%236EE7B7&width=24&height=24" width="24" height="24" alt="" /> About

**Systems engineer** building performance infrastructure in **Go** — and the author of **[LibraVDB](https://github.com/xDarkicex/libravdb)**, a single-file embedded database that answers relational, graph, vector and temporal queries from one SQL surface.

My work sits where the abstraction runs out: off-heap memory allocators, lock-free caches, zero-allocation routers and classifiers, SWAR lexers, BDDs and CDCL SAT solvers. Lately that has centred on the **LibraVDB ecosystem** — the engine, its query lexer, a cognitive memory daemon with an MCP server, and CLI tooling that gives AI coding agents durable memory, workflows, messaging and execution on top of it.

| | |
|:---|:---|
| **Role** | Founder & systems engineer, independent practice |
| **Location** | California |
| **Focus** | Zero-allocation systems · embedded databases · reasoning engines · AI agent infrastructure |
| **Primary stack** | Go · Rust · Python · C++ · TypeScript |
| **Website** | [libravdb.com](https://libravdb.com) — LibraVDB Memory |

---

## <img src="https://api.iconify.design/lucide/layers.svg?color=%23A78BFA&width=24&height=24" width="24" height="24" alt="" /> Stack & Languages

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

## <img src="https://api.iconify.design/lucide/database.svg?color=%236EE7B7&width=24&height=24" width="24" height="24" alt="" /> Flagship — LibraVDB

<div align="center">

[![Go](https://img.shields.io/badge/Go-1.25.7%2B-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue?style=flat-square)](https://github.com/xDarkicex/libravdb/blob/master/LICENSE)
[![Stars](https://img.shields.io/github/stars/xDarkicex/libravdb?style=flat-square&label=stars&color=6EE7B7)](https://github.com/xDarkicex/libravdb)
[![pgwire](https://img.shields.io/badge/pgwire-compatible-A78BFA?style=flat-square)](https://github.com/xDarkicex/libravdb)
[![WAL](https://img.shields.io/badge/WAL-backed-3B82F6?style=flat-square)](https://github.com/xDarkicex/libravdb)

*Relational tables, graph relationships, vector search and history in one file.*

</div>

**[LibraVDB](https://github.com/xDarkicex/libravdb)** embeds in your Go application — relational tables, graph relationships, vector search and temporal history in one database file, through one SQL surface. Storage is WAL-backed, and the daemon speaks `pgwire`.

One statement can use all of them at once: pin a historical snapshot, follow causal lineage, traverse a graph edge, join and filter in SQL, and rank by vector distance.

```sql
WITH events AS (
  SELECT event_id, cause_id, provenance, note_id FROM alerts AS OF LSN $known
), effects AS (
  SELECT target, note_id, hops, path_provenance FROM causal_lineage('events','a') l
), links AS (
  MATCH (s {id:'log'})-[:SUPPORTS]->(n)
  RETURN n.id AS note, n.team AS team, n.vec AS embedding
)
SELECT e.target AS event, g.note AS note, e.hops AS depth,
       e.path_provenance AS evidence, g.embedding <-> $q AS dist
FROM effects e JOIN links g ON e.note_id = g.note
WHERE g.team = 'ops'
ORDER BY dist, note LIMIT 1
```

- **Temporal** — `AS OF LSN` pins alerts, graph edges, team properties and embeddings to one committed view
- **Causal** — `causal_lineage` follows parent IDs from alert `a`
- **Graph** — `MATCH` requires a direct `SUPPORTS` edge
- **SQL** — the join matches on note ID; the team predicate filters the candidates
- **Vector** — `<->` (squared L2) ranks the surviving embeddings

Bound to two different commits, the same statement returns different evidence as a new edge becomes visible:

| Snapshot | Event | Note | Depth | Evidence | Squared L2 |
|:---|:---:|:---:|:---:|:---|:---:|
| `before` | `b` | `trace` | 1 | `sensor` | 1 |
| `after` | `c` | `fix` | 2 | `sensor → review` | 0 |

More recipes — historical routes, semantic drift, bitemporal audits, causal lineage — in the [unified query cookbook](https://github.com/xDarkicex/libravdb/blob/master/docs/unified-query-cookbook.md).

### The LibraVDB ecosystem

| Project | What it is | Stack |
|:---|:---|:---:|
| **[libravdb](https://github.com/xDarkicex/libravdb)** | Single-file embedded database — relational SQL, graph, vector, temporal | Go |
| **[lexer](https://github.com/xDarkicex/lexer)** | SWAR-accelerated lexer for the LibraVDB query language | Go |
| **mneme** | Spec-driven task DAG & durable project memory for humans and coding agents | Go |
| **[libra-skill](https://github.com/xDarkicex/libra-skill)** | Versioned, queryable knowledge and durable workflows for coding agents — one Go CLI, no daemon | Go |
| **libra-skill-hub** | Published skill library (11 skills) for the libra-skill CLI | Skills |
| **libra-relay** | Zero-daemon embedded multi-agent communication relay over per-project LibraVDB | Go |
| **libra-exec** | Deterministic, parent-authored delegated execution over LibraVDB | Go |
| **[mcp-libravdb-server](https://github.com/xDarkicex/mcp-libravdb-server)** | Official MCP server for the libravdbd cognitive memory kernel | Go |
| **[openclaw-memory-libravdb](https://github.com/xDarkicex/openclaw-memory-libravdb)** | Local-first memory engine for OpenClaw — hybrid vector recall, compaction, gating (npm) | TypeScript |
| **[hermes-memory-libravdb](https://github.com/xDarkicex/hermes-memory-libravdb)** | Official Hermes libraVDB memory plugin | Python |

*Private repositories are listed by name only.*

---

## <img src="https://api.iconify.design/lucide/cpu.svg?color=%233B82F6&width=24&height=24" width="24" height="24" alt="" /> Core Systems & Libraries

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
| **pupate** | High-throughput Markdown ⇄ HTML conversion and document ingestion engine with pooled SoA storage | Go |
| **[calc-cli](https://github.com/xDarkicex/calc-cli)** | Deterministic math & bitwise calculator for AI agents — exact rationals, symbolic algebra, JSON/JSONL — built on libqalculate | Go · C++ |
| **[pidpeek](https://github.com/xDarkicex/pidpeek)** | Cross-platform process metrics (RSS, VMS, CPU time, threads) — no CGO, no shell execution | Go |

---

## <img src="https://api.iconify.design/lucide/network.svg?color=%23A78BFA&width=24&height=24" width="24" height="24" alt="" /> The Stack at a Glance

<img src="assets/stack.svg" width="100%" alt="The stack at a glance: agent tooling (libra-skill, mneme, libra-relay, libra-exec, mcp-libravdb-server, openclaw-memory), services (switchboard, calc-cli, nanite, nanite-gsx, pupate), primitives (memory, liteLRU, steady, gobdd, logic, lexer) and libravdb" />

---

## <img src="https://api.iconify.design/simple-icons/github.svg?color=%23c9d1d9&width=24&height=24" width="24" height="24" alt="" /> GitHub

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=xDarkicex&theme=github_dark" alt="xDarkicex — GitHub profile summary and contribution graph" width="90%" />

<img src="https://streak-stats.demolab.com/?user=xDarkicex&theme=dark&hide_border=true&background=0d1117&stroke=30363d&ring=6EE7B7&fire=A78BFA&currStreakNum=c9d1d9&sideNums=c9d1d9&currStreakLabel=6EE7B7&sideLabels=8b949e&dates=6e7681" alt="GitHub streak stats" width="70%" />

</div>

---

## <img src="https://api.iconify.design/lucide/compass.svg?color=%236EE7B7&width=24&height=24" width="24" height="24" alt="" /> How I Engineer

- **Zero allocations in hot paths.** Heap traffic is a design decision. I default it to none and prove it with `go test -benchmem`.
- **Own the primitive.** When the ecosystem stops one abstraction short — allocators, caches, routers, lexers, parsers, solvers — I build it.
- **Benchmarks over adjectives.** Numbers come from named hardware and reproducible benchmarks, not marketing.
- **One binary, one file.** Tools should be embeddable: a single CLI, a single database file, no daemon when the work doesn't need one. (`libra-skill` ships with zero daemon and zero LLM calls.)
- **Measure, then optimise.** Algorithmic improvements first; micro-optimisation only after profiling says so.

## <img src="https://api.iconify.design/lucide/target.svg?color=%233B82F6&width=24&height=24" width="24" height="24" alt="" /> Current Focus — 2026

- **LibraVDB** — advancing the engine, the pgwire surface and temporal queries
- **Agent infrastructure** — `libra-skill`, `libra-relay`, `libra-exec` and `mneme` for Claude Code, Codex, Cursor and other agents
- **Zero-allocation libraries** — `nanite` / `nanite-gsx`, `steady`, `memory`, `switchboard`
- **Reasoning engine** — `logic` and `gobdd`

---

<div align="center">

**[GitHub](https://github.com/xDarkicex)** · **[libravdb.com](https://libravdb.com)** · **[LibraVDB](https://github.com/xDarkicex/libravdb)**

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:6EE7B7,50:A78BFA,100:3B82F6&height=140&section=footer" alt="" />

</div>
