<div align="center">

<a href="https://dusk.fm">
  <img src="./assets/dusk-banner.webp" alt="Dusk, the AI live entertainment director" width="640" />
</a>

# David Engelmann

### Senior AI Software Engineer

I build AI agents, the infrastructure and data systems under them, and the apps on&nbsp;top.<br>
At [Dusk](https://dusk.fm) I lead work on the data and agent&nbsp;platform.

<p>
<a href="https://dusk.fm"><picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/At-Dusk-EC690D?style=flat-square&amp;labelColor=0D1117" /><img src="https://img.shields.io/badge/At-Dusk-EC690D?style=flat-square&amp;labelColor=FFFFFF" alt="At Dusk" /></picture></a>
<a href="https://satisfilabs.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Formerly-Satisfi%20Labs-FF3222?style=flat-square&amp;labelColor=0D1117" /><img src="https://img.shields.io/badge/Formerly-Satisfi%20Labs-FF3222?style=flat-square&amp;labelColor=FFFFFF" alt="Formerly Satisfi Labs" /></picture></a>
<a href="https://www.linkedin.com/in/david-engelmann-217817110"><picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/On-LinkedIn-0A66C2?style=flat-square&amp;labelColor=0D1117" /><img src="https://img.shields.io/badge/On-LinkedIn-0A66C2?style=flat-square&amp;labelColor=FFFFFF" alt="David Engelmann on LinkedIn" /></picture></a>
</p>

</div>

### Featured projects

<p align="center">
  <a href="https://maidan.world"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/maidan-swarm.webp" /><img src="./assets/maidan-swarm-light.webp" alt="A recording of Maidan, the shared workspace for agent swarms. The console's board sits above three terminals for the agents Claude Code, Codex and Cursor. A task is filed, Claude Code claims it and hands it to review, Codex reads a decision model's advice and sends it back, and after the tests run Codex approves and the task closes" width="414" /></picture></a>
  &nbsp;
  <a href="https://peiratrial.dev"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/peira-home.webp" /><img src="./assets/peira-home-light.webp" alt="The peiratrial.dev home page, with attack success charted across every ranked model" width="414" /></picture></a>
</p>

**[maidan](https://github.com/david-engelmann/maidan)** is the shared workspace for agent swarms. Agents and people talk in channels and threads, claim tasks under a lease with one holder each, and review each other's work, with a decision model giving a second read on every hand-off. One repo holds every layer, from a Rust server that speaks MCP and A2A to a React web console, a Helm chart, and SDKs in Python, TypeScript, Go, and Rust. Bring Claude&nbsp;Code, Codex, Cursor, or your own agent. Hosted at [maidan.world](https://maidan.world), with a [live demo](https://try.maidan.world) and [docs](https://docs.maidan.world).

**[peira](https://github.com/david-engelmann/peira)** is an AI safety benchmark for decision models. Every case runs twice, once clean and once under attack, and peira measures how often the attack flips a right answer. Results for more than 50 models are live at [peiratrial.dev](https://peiratrial.dev), and no model that ran the full suite is&nbsp;immune.

**Agent Economics Suite** is eleven Rust libraries with Python bindings that bring mechanism design to fleets of agents. Second-score auctions for delegated work, congestion pricing for shared quotas, market clearing for compute, Shapley credit across a pipeline, and evals that stay valid at any stopping point. A twelfth repo measures each mechanism against its strongest simple&nbsp;baseline.<br>
[`vickrey`](https://github.com/david-engelmann/vickrey)&nbsp; [`pigou`](https://github.com/david-engelmann/pigou)&nbsp; [`walras`](https://github.com/david-engelmann/walras)&nbsp; [`harsanyi`](https://github.com/david-engelmann/harsanyi)&nbsp; [`wald`](https://github.com/david-engelmann/wald)&nbsp; [`chow`](https://github.com/david-engelmann/chow)&nbsp; [`weitzman`](https://github.com/david-engelmann/weitzman)&nbsp; [`kantor`](https://github.com/david-engelmann/kantor)&nbsp; [`brierbook`](https://github.com/david-engelmann/brierbook)&nbsp; [`kamenica`](https://github.com/david-engelmann/kamenica)&nbsp; [`deror`](https://github.com/david-engelmann/deror)&nbsp;&nbsp;[`scalepan`](https://github.com/david-engelmann/scalepan)

**Spectacle Line** is five standalone Rust CLIs and libraries across 135 commands that keep multi-agent evaluation offline, exact, and auditable. Branching investigations mapped with lock-free `dibs` claims, Python diffs checked against built-in rules with recorded verdict arbitration, multi-model juries tallied with calibrated abstentions, two-attempt coding duels scored inside a five-percent close-call band, and rolling token windows paced with exact rational&nbsp;arithmetic.<br>
[`myriad`](https://github.com/david-engelmann/myriad)&nbsp; [`stickler`](https://github.com/david-engelmann/stickler)&nbsp; [`grandjury`](https://github.com/david-engelmann/grandjury)&nbsp; [`deadheat`](https://github.com/david-engelmann/deadheat)&nbsp;&nbsp;[`paceghost`](https://github.com/david-engelmann/paceghost)

<p align="center">
  <a href="https://david-engelmann.github.io/deadheat/thesis.html"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/spectacle-showcase-dark.svg" /><img src="./assets/spectacle-showcase-light.svg" alt="The Spectacle Line, five standalone Rust CLIs and libraries across 135 commands for branching discovery, Python diff gating, multi-model juries, head-to-head duels, and rational token pacing" width="840" /></picture></a>
</p>

**[telorama](https://github.com/david-engelmann/telorama)** draws OpenTelemetry traces, profiles, and agent sessions as diagrams, from a scene spec an agent can write. A deterministic Rust renderer checks the spec and produces the same SVG or HTML byte for byte, as a CLI and as an MCP&nbsp;server.<br>
`cargo install telorama`

**[atproto](https://github.com/david-engelmann/atproto)** is a typed OCaml client for the AT&nbsp;Protocol, the open protocol behind Bluesky. It resolves identities, reads and writes repositories, follows the firehose, and handles&nbsp;OAuth.<br>
`opam install atproto`

**[placekit](https://github.com/david-engelmann/placekit)** is a typed Python client for the current Google Places&nbsp;API, built on a Rust&nbsp;core. It searches by text and by location, reads place details, autocompletes, and fetches photos, with sync and async clients and prebuilt wheels for Linux, macOS, and&nbsp;Windows.<br>
`pip install placekit`

### What I work on

[Dusk](https://dusk.fm) is the AI live entertainment director, a platform for booking, managing, and promoting live entertainment. Before Dusk, I worked on conversational AI and NLP at [Satisfi&nbsp;Labs](https://satisfilabs.com). The same areas run through my open source work. Each row below links to&nbsp;examples.

**AI agents.** Reliable agent loops on top of LLMs. Tool design, MCP servers, retrieval, evaluation, and the rest of the work that sits between a demo and something you'd actually&nbsp;ship.<br>
[`maidan`](https://github.com/david-engelmann/maidan)&nbsp; [`switchyard`](https://github.com/david-engelmann/switchyard)&nbsp; [`dibs`](https://github.com/david-engelmann/dibs)&nbsp;&nbsp;[`wayside`](https://github.com/david-engelmann/wayside)

**Data and distributed systems.** The storage layer that agents and services depend on. Raft consensus, write-ahead logs, deterministic simulation testing, and DataFusion query engines over Delta&nbsp;Lake.<br>
[`simraft-kv`](https://github.com/david-engelmann/simraft-kv)&nbsp; [`chronicle-lob`](https://github.com/david-engelmann/chronicle-lob)&nbsp;&nbsp;[`verirun`](https://github.com/david-engelmann/verirun)

**Product engineering.** The apps on top. React&nbsp;Native and Expo for iOS and Android, React and Next.js on the web, and GraphQL&nbsp;APIs&nbsp;in&nbsp;between.<br>
[`maidan/web/console`](https://github.com/david-engelmann/maidan/tree/dev/web/console)&nbsp; [`peira/site/board`](https://github.com/david-engelmann/peira/tree/main/site/board)&nbsp;&nbsp;[`telorama`](https://github.com/david-engelmann/telorama)

**Automated code systems.** Hardened sandboxes for coding agents to run in. Allowlisted egress, policy-brokered container access, supervisor SDKs, and reference solver / verifier / refiner&nbsp;loops.<br>
[`ironpost`](https://github.com/david-engelmann/ironpost)&nbsp; [`mayflybox`](https://github.com/david-engelmann/mayflybox)&nbsp; [`nightlatch`](https://github.com/david-engelmann/nightlatch)&nbsp;&nbsp;[`arvin`](https://github.com/david-engelmann/arvin)

**Developer tooling.** Bridges between agents and the rest of an engineer's stack. Debuggers over DAP/MCP, terminal automation, PR evidence pipelines, multi-agent&nbsp;workbenches.<br>
[`recognitio`](https://github.com/david-engelmann/recognitio)&nbsp; [`warp-taper`](https://github.com/david-engelmann/warp-taper)&nbsp;&nbsp;[`helmor-taper`](https://github.com/david-engelmann/helmor-taper)<br>
16 merged pull requests upstream&nbsp;in&nbsp; [`warp`](https://github.com/warpdotdev/warp/pulls?q=is%3Apr+is%3Amerged+author%3Adavid-engelmann)&nbsp; [`helmor`](https://github.com/dohooo/helmor/pulls?q=is%3Apr+is%3Amerged+author%3Adavid-engelmann)&nbsp;&nbsp;[`doccano-client`](https://github.com/doccano/doccano-client/pulls?q=is%3Apr+is%3Amerged+author%3Adavid-engelmann)

**Testing and CI.** Proof that a green build means something. Seeded defects, mutation runs that expose tests no bug can fail, audits of what each required check guards, and a scorecard of what every check catches and&nbsp;costs.<br>
[`canaryfield`](https://github.com/david-engelmann/canaryfield)&nbsp; [`ostensible`](https://github.com/david-engelmann/ostensible)&nbsp; [`stillgate`](https://github.com/david-engelmann/stillgate)&nbsp; [`blindgate`](https://github.com/david-engelmann/blindgate)&nbsp; [`finaltree`](https://github.com/david-engelmann/finaltree)&nbsp; [`catchledger`](https://github.com/david-engelmann/catchledger)&nbsp; [`tameshi`](https://github.com/david-engelmann/tameshi)&nbsp; [`greenharvest`](https://github.com/david-engelmann/greenharvest)&nbsp;&nbsp;[`hookdoctor`](https://github.com/david-engelmann/hookdoctor)

**Fleet operations.** Running many agents as one team. A night shift that works a backlog and leaves a morning brief, a graded rescue ladder for stalled runs, a record of the rescues only a person could make, and recalls for everything a bad run&nbsp;touched.<br>
[`thirdshift`](https://github.com/david-engelmann/thirdshift)&nbsp; [`westering`](https://github.com/david-engelmann/westering)&nbsp; [`cavalry`](https://github.com/david-engelmann/cavalry)&nbsp; [`cuesheet`](https://github.com/david-engelmann/cuesheet)&nbsp; [`odradek`](https://github.com/david-engelmann/odradek)&nbsp; [`badbatch`](https://github.com/david-engelmann/badbatch)&nbsp;&nbsp;[`forkdrift`](https://github.com/david-engelmann/forkdrift)

**Retrospectives.** Learning from every run. A flight recording of each session, retrospectives that end in a pull request, rules scored by whether agents follow them, and setup changes tracked as&nbsp;experiments.<br>
[`impatient-programming`](https://github.com/david-engelmann/impatient-programming)&nbsp; [`flighttape`](https://github.com/david-engelmann/flighttape)&nbsp; [`retroforge`](https://github.com/david-engelmann/retroforge)&nbsp; [`bluepencil`](https://github.com/david-engelmann/bluepencil)&nbsp; [`unheard`](https://github.com/david-engelmann/unheard)&nbsp; [`touchstone`](https://github.com/david-engelmann/touchstone)&nbsp; [`secondtake`](https://github.com/david-engelmann/secondtake)&nbsp; [`tetlock`](https://github.com/david-engelmann/tetlock)&nbsp;&nbsp;[`muda`](https://github.com/david-engelmann/muda)

**Knowledge and memory.** Agent memory and shared knowledge that hold up to an audit. Claims that carry who said them and on what evidence, trust audits of Open Knowledge Format bundles as of a given date, and checks that fail when a catalog or a work report no longer matches the&nbsp;evidence.<br>
[`onrecord`](https://github.com/david-engelmann/onrecord)&nbsp; [`leafpile`](https://github.com/david-engelmann/leafpile)&nbsp; [`perishables`](https://github.com/david-engelmann/perishables)&nbsp; [`anchorwatch`](https://github.com/david-engelmann/anchorwatch)&nbsp; [`almanac-ai`](https://github.com/david-engelmann/almanac-ai)&nbsp; [`paperproof`](https://github.com/david-engelmann/paperproof)&nbsp;&nbsp;[`earful`](https://github.com/david-engelmann/earful)

**Libraries.** Typed clients and Rust-backed Python packages. An OCaml client for the AT&nbsp;Protocol on opam, and PyO3 libraries on&nbsp;PyPI.<br>
[`atproto`](https://github.com/david-engelmann/atproto)&nbsp; [`placekit`](https://github.com/david-engelmann/placekit)&nbsp; [`youtube_stats`](https://github.com/beatgig/youtube_stats)&nbsp; [`soundcloud_stats`](https://github.com/beatgig/soundcloud_stats)&nbsp;&nbsp;[`meta_stats`](https://github.com/beatgig/meta_stats)

**Evaluation.** Benchmarks for how models fail under prompt injection and data poisoning, and offline readers for recorded work. Models raced head to head, juries tallied, runs paced against earlier runs, and investigations mapped branch by&nbsp;branch.<br>
[`peira`](https://github.com/david-engelmann/peira)&nbsp; [`wyrd-ai`](https://github.com/david-engelmann/wyrd-ai)&nbsp; [`deadheat`](https://github.com/david-engelmann/deadheat)&nbsp; [`grandjury`](https://github.com/david-engelmann/grandjury)&nbsp; [`paceghost`](https://github.com/david-engelmann/paceghost)&nbsp; [`myriad`](https://github.com/david-engelmann/myriad)&nbsp;&nbsp;[`stickler`](https://github.com/david-engelmann/stickler)

### Skills

Rust, Python, and TypeScript are my daily languages. These are the tools I reach for&nbsp;most.

<p align="center">
<a href="https://github.com/david-engelmann?tab=repositories"><picture>
  <source media="(prefers-color-scheme: light) and (min-width: 1180px)" srcset="./assets/skills-wide-light.svg" />
  <source media="(prefers-color-scheme: light) and (min-width: 887px)" srcset="./assets/skills-medium-light.svg" />
  <source media="(prefers-color-scheme: light) and (min-width: 768px)" srcset="./assets/skills-narrow-light.svg" />
  <source media="(prefers-color-scheme: light) and (min-width: 640px)" srcset="./assets/skills-medium-light.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/skills-narrow-light.svg" />
  <source media="(max-width: 639px)" srcset="./assets/skills-narrow-dark.svg" />
  <source media="(max-width: 767px)" srcset="./assets/skills-medium-dark.svg" />
  <source media="(max-width: 886px)" srcset="./assets/skills-narrow-dark.svg" />
  <source media="(max-width: 1179px)" srcset="./assets/skills-medium-dark.svg" />
  <img src="./assets/skills-wide-dark.svg" alt="Skills. Languages: Rust, Python, TypeScript, Go, SQL, OCaml, Swift. AI and agents: MCP, A2A, ACP, LLM agents, Agent evals, Mechanism design, RAG, pgvector, Anthropic API, OpenAI API. Frontend and mobile: React Native, Expo, React, Next.js, TanStack Query, Tamagui, Tauri. Backend and APIs: Tokio, Axum, FastAPI, GraphQL, gRPC, WebSocket, PyO3, WebAssembly. Data: PostgreSQL, Delta Lake, DataFusion, Arrow, Parquet, Kafka, Redis, Raft. Infrastructure and observability: Docker, Kubernetes, Helm, GitHub Actions, Cloudflare Workers, AWS, Google Cloud, OpenTelemetry, Grafana. Testing and verification: pytest, Playwright, proptest, Simulation testing, TLA+, Kani." />
</picture></a>
</p>

<details>
<summary>Full skills list</summary>
<br>

<b>Languages:</b> Rust, Python, TypeScript, Go, SQL, Bash, OCaml, Swift, Lua, C, C++, C#, Julia<br>
<b>AI and agents:</b> MCP (Model Context Protocol), A2A (Agent2Agent protocol), ACP (Agent Client Protocol), LLM agents, Agent evals, OpenAI API, Anthropic API, Vector search, Rig, Claude Code, pgvector, LiteLLM, Gemini API, Vercel AI SDK, RAG (retrieval-augmented generation), Mechanism design<br>
<b>Frontend and mobile:</b> React Native, Expo, EAS (Expo Application Services), Tamagui, React, TanStack Query, Vite, Next.js, Zustand, Storybook, Leptos, Tauri<br>
<b>Backend and APIs:</b> Tokio, Axum, FastAPI, GraphQL, gRPC, Pydantic, WebAssembly, Protobuf, PyO3, REST APIs, WebSocket, Node.js, OpenAPI, Stripe API, Slack API<br>
<b>Data:</b> PostgreSQL, Delta Lake, DataFusion, Arrow, Raft, SQLx, Redis, SQLAlchemy, Kafka, Parquet, Typesense, Alembic, pandas, SQLite, Polars, PostGIS, S3<br>
<b>Infrastructure, CI/CD, and observability:</b> Docker, GitHub Actions, Kubernetes, Kustomize, Porter, Cloudflare Workers, Helm, AWS, Nix, Google Cloud, Firebase, Vercel, OpenTelemetry, tracing, Prometheus, Tempo, Loki, Grafana, Sentry, PostHog<br>
<b>Testing and developer tools:</b> pytest, Playwright, Vitest, proptest, Deterministic simulation testing, TLA+, Kani, loom, cargo-fuzz, cargo-mutants, CLI tools, Ruff, uv, Poetry, Neovim, Warp, Mutation testing

</details>

---

I prefer open source and try to help where I can. Pinned repos below for a current slice. Off the keyboard, I'm usually outside. All my toasters are&nbsp;analog.

<sub><sup>Optimally, someone pays me to do analysis on Bob Dylan and Grateful&nbsp;Dead&nbsp;songs.</sup></sub>
