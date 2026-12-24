<div align="center">

<a href="https://dusk.fm">
  <img src="./assets/dusk-banner.webp" alt="Dusk, the AI live entertainment director" width="640" />
</a>

# David Engelmann

### Senior AI Software Engineer

I build AI agents, train open models, and ship the data systems and apps around&nbsp;them.<br>
At [Dusk](https://dusk.fm) I lead work on the data and agent&nbsp;platform.

<p>
<a href="https://dusk.fm"><picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/At-Dusk-EC690D?style=flat-square&amp;labelColor=0D1117" /><img src="https://img.shields.io/badge/At-Dusk-EC690D?style=flat-square&amp;labelColor=FFFFFF" alt="At Dusk" /></picture></a>
<a href="https://satisfilabs.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Formerly-Satisfi%20Labs-FF3222?style=flat-square&amp;labelColor=0D1117" /><img src="https://img.shields.io/badge/Formerly-Satisfi%20Labs-FF3222?style=flat-square&amp;labelColor=FFFFFF" alt="Formerly Satisfi Labs" /></picture></a>
<a href="https://www.linkedin.com/in/david-engelmann-217817110"><picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/On-LinkedIn-0A66C2?style=flat-square&amp;labelColor=0D1117" /><img src="https://img.shields.io/badge/On-LinkedIn-0A66C2?style=flat-square&amp;labelColor=FFFFFF" alt="David Engelmann on LinkedIn" /></picture></a>
</p>

</div>

### Featured work

<p align="center">
<a href="https://maidan.world"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/maidan-swarm-dark.webp" /><img src="./assets/maidan-swarm-light.webp" alt="A recording of maidan, the shared workspace for agent swarms. The board sits above three terminals for the agents Claude Code, Codex and Cursor. A task is filed, Claude Code claims it and hands it to review, Codex reads a decision model's advice and sends it back, and after the tests run Codex approves and the task closes" width="836" /></picture></a>
</p>

**[maidan](https://github.com/david-engelmann/maidan)** is the shared workspace for agent swarms, shown here with Claude&nbsp;Code, Codex, and Cursor taking one task through review. A Rust server that speaks MCP and A2A, a React console, a Helm chart, and SDKs in four languages. Hosted at [maidan.world](https://maidan.world), with a [live demo](https://try.maidan.world) and&nbsp;[docs](https://docs.maidan.world).

<p align="center">
<a href="https://david-engelmann.github.io/durer/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/tile-durer-dark.webp" /><img src="./assets/tile-durer-light.webp" alt="durer, post-training. Qwen3-1.7B went from 10.8% to 52.4% on 500 unseen test items in one training round, with 208 learned and none lost" width="422" /></picture></a><a href="https://david-engelmann.github.io/drypoint/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/tile-drypoint-dark.webp" /><img src="./assets/tile-drypoint-light.webp" alt="drypoint, formal proofs. Five independent Lean kernels must agree before a proof about a model update is signed. 84 theorems" width="422" /></picture></a><br>
<a href="https://peiratrial.dev"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/tile-peira-dark.webp" /><img src="./assets/tile-peira-light.webp" alt="peira, AI safety. 43 ranked runs on 4,701 paired cases each, and an attack flips between 8.1% and 33.8% of the right answers" width="422" /></picture></a><a href="https://david-engelmann.github.io/trammel/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/tile-trammel-dark.webp" /><img src="./assets/tile-trammel-light.webp" alt="trammel, structured decoding. Generated SQL cannot name a wrong column, with 152,064 tokens checked against live bindings in 8 microseconds" width="422" /></picture></a><br>
<a href="https://github.com/david-engelmann/zerobus-local"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/tile-lakehouse-dark.webp" /><img src="./assets/tile-lakehouse-light.webp" alt="Five Rust tools for testing Databricks pipelines with no cloud. lakewatch-local for detection, pipesql-rs for queries, icegauge for catalogs, opensharing-rs for sharing, zerobus-local for ingest" width="422" /></picture></a><a href="https://david-engelmann.github.io/panegrid/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/tile-panegrid-dark.webp" /><img src="./assets/tile-panegrid-light.webp" alt="panegrid, GPU graphics. 10 million rows reduced in 2.4 milliseconds, and a single tick in 16,384 is still on screen" width="422" /></picture></a><br>
<a href="https://david-engelmann.github.io/cambist/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/tile-cambist-dark.webp" /><img src="./assets/tile-cambist-light.webp" alt="cambist, agent economics. Auctions, prices, and credit for agent fleets, eleven mechanisms in Rust, Python, and WebAssembly" width="422" /></picture></a><a href="https://david-engelmann.github.io/telorama/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/tile-telorama-dark.webp" /><img src="./assets/tile-telorama-light.webp" alt="telorama, observability. Every agent session as a readable diagram, drawn from OpenTelemetry, the same SVG byte for byte" width="422" /></picture></a>
</p>

### What I work on

[Dusk](https://dusk.fm) is the AI live entertainment director, a platform for booking, managing, and promoting live entertainment. Before Dusk, I worked on conversational AI and NLP at [Satisfi&nbsp;Labs](https://satisfilabs.com). My open source is all below, 97 projects by area, and more than 45 of them install from crates.io, PyPI, or&nbsp;opam.

**AI agents.** Reliable agent loops on top of LLMs. Tool design, MCP servers, retrieval, evaluation, and the rest of the work that sits between a demo and something you'd actually&nbsp;ship.<br>
[`maidan`](https://github.com/david-engelmann/maidan) is the workspace, [`switchyard`](https://github.com/david-engelmann/switchyard) gives each agent its own worktree, [`dibs`](https://github.com/david-engelmann/dibs) leases tasks, and [`wayside`](https://github.com/david-engelmann/wayside) saves&nbsp;sessions.

**Automated code systems.** Hardened sandboxes for coding agents to run in. Allowlisted egress, policy-brokered container access, supervisor SDKs, and reference solver / verifier / refiner&nbsp;loops.<br>
[`ironpost`](https://github.com/david-engelmann/ironpost) filters tool calls, [`mayflybox`](https://github.com/david-engelmann/mayflybox) runs commands offline, [`nightlatch`](https://github.com/david-engelmann/nightlatch) holds the secrets, and [`arvin`](https://github.com/david-engelmann/arvin) cuts off stalled&nbsp;runs.

**Developer tooling.** Bridges between agents and the rest of an engineer's stack. Debuggers over DAP/MCP, terminal automation, PR evidence pipelines, multi-agent&nbsp;workbenches.<br>
[`recognitio`](https://github.com/david-engelmann/recognitio) builds the review packet for a pull request, [`glasspane`](https://github.com/david-engelmann/glasspane) gives agents a real debugger, [`backsplice`](https://github.com/david-engelmann/backsplice) walks a bad value back to the write that caused it, while [`warp-taper`](https://github.com/david-engelmann/warp-taper) and [`helmor-taper`](https://github.com/david-engelmann/helmor-taper) record proof for upstream&nbsp;PRs.

**Models and training.** [`durer`](https://github.com/david-engelmann/durer) trains small open models and promotes only proven gains, [`hardground`](https://github.com/david-engelmann/hardground) builds the tasks, [`schlieren`](https://github.com/david-engelmann/schlieren) shows what changed in the weights, [`trialproof`](https://github.com/david-engelmann/trialproof) ranks how trainable models are, and [`trammel`](https://github.com/david-engelmann/trammel) constrains&nbsp;decoding.

**Formal proofs.** [`drypoint`](https://github.com/david-engelmann/drypoint) checks proofs about model updates, [`proofmark`](https://github.com/david-engelmann/proofmark) searches for GPU kernels it can prove correct, [`specbreak`](https://github.com/david-engelmann/specbreak) pays a rival model to break your spec, and [`paperproof`](https://github.com/david-engelmann/paperproof) checks an agent's report against its&nbsp;evidence.

**Evaluation and safety.** [`peira`](https://github.com/david-engelmann/peira) measures how often an attack flips a decision, [`wyrd-ai`](https://github.com/david-engelmann/wyrd-ai) counts the poisoned samples it takes to warp a model, [`deadheat`](https://github.com/david-engelmann/deadheat) races two models on one task, [`grandjury`](https://github.com/david-engelmann/grandjury) tallies many answers, [`paceghost`](https://github.com/david-engelmann/paceghost) paces runs against past ones, [`myriad`](https://github.com/david-engelmann/myriad) maps branching investigations, and [`stickler`](https://github.com/david-engelmann/stickler) checks diffs against named&nbsp;rules.

**Lakehouse.** [`zerobus-local`](https://github.com/david-engelmann/zerobus-local) runs Databricks ingest on a laptop, [`opensharing-rs`](https://github.com/david-engelmann/opensharing-rs) serves and reads shared tables, [`pipesql-rs`](https://github.com/david-engelmann/pipesql-rs) compiles pipe SQL, [`icegauge`](https://github.com/david-engelmann/icegauge) tests Iceberg catalogs across four engines, and [`lakewatch-local`](https://github.com/david-engelmann/lakewatch-local) runs detection rules&nbsp;offline.

**Data and distributed systems.** [`simraft-kv`](https://github.com/david-engelmann/simraft-kv) is a Raft key-value store tested by simulation, [`chronicle-lob`](https://github.com/david-engelmann/chronicle-lob) a limit order book with a write-ahead log, [`chronicle-impact`](https://github.com/david-engelmann/chronicle-impact) a market simulator on top of it, and [`verirun`](https://github.com/david-engelmann/verirun) a task runner whose results anyone can&nbsp;verify.

**Agent economics.** [`cambist`](https://github.com/david-engelmann/cambist) is the suite in one package. [`vickrey`](https://github.com/david-engelmann/vickrey) runs auctions, [`pigou`](https://github.com/david-engelmann/pigou) prices congestion, [`walras`](https://github.com/david-engelmann/walras) splits budgets, [`harsanyi`](https://github.com/david-engelmann/harsanyi) assigns credit, [`wald`](https://github.com/david-engelmann/wald) stops evals early, [`chow`](https://github.com/david-engelmann/chow) picks what to verify, [`weitzman`](https://github.com/david-engelmann/weitzman) orders tool calls, [`kantor`](https://github.com/david-engelmann/kantor) packs context, [`brierbook`](https://github.com/david-engelmann/brierbook) pools judges, [`kamenica`](https://github.com/david-engelmann/kamenica) compresses telemetry, [`deror`](https://github.com/david-engelmann/deror) schedules locks, and [`scalepan`](https://github.com/david-engelmann/scalepan) benchmarks&nbsp;it.

**Product engineering.** The apps on top. React&nbsp;Native and Expo for iOS and Android, React and Next.js on the web, and GraphQL&nbsp;APIs&nbsp;in&nbsp;between.<br>
[`maidan/web/console`](https://github.com/david-engelmann/maidan/tree/dev/web/console) and [`peira/site/board`](https://github.com/david-engelmann/peira/tree/main/site/board) are live, [`panegrid`](https://github.com/david-engelmann/panegrid) draws on the GPU, and [`telorama`](https://github.com/david-engelmann/telorama) diagrams&nbsp;telemetry.

**Testing and CI.** [`canaryfield`](https://github.com/david-engelmann/canaryfield) plants real defects, [`ostensible`](https://github.com/david-engelmann/ostensible) finds tests no bug can fail, [`stillgate`](https://github.com/david-engelmann/stillgate) finds required checks that never run, [`blindgate`](https://github.com/david-engelmann/blindgate) traces what a check really read, [`finaltree`](https://github.com/david-engelmann/finaltree) pins the exact tree it ran on, [`catchledger`](https://github.com/david-engelmann/catchledger) records what each check catches and costs, [`tameshi`](https://github.com/david-engelmann/tameshi) rules on which to keep, [`greenharvest`](https://github.com/david-engelmann/greenharvest) trims the suite, and [`hookdoctor`](https://github.com/david-engelmann/hookdoctor) audits agent&nbsp;hooks.

**Fleet operations.** [`thirdshift`](https://github.com/david-engelmann/thirdshift) works a backlog overnight and leaves a morning brief, [`westering`](https://github.com/david-engelmann/westering) finds where a run got stuck, [`cavalry`](https://github.com/david-engelmann/cavalry) records the rescues only a person could make, [`cuesheet`](https://github.com/david-engelmann/cuesheet) lists an agent's next actions, [`odradek`](https://github.com/david-engelmann/odradek) hunts idle cluster workloads, [`badbatch`](https://github.com/david-engelmann/badbatch) recalls what a bad run touched, and [`forkdrift`](https://github.com/david-engelmann/forkdrift) catches interfaces that&nbsp;diverge.

**Retrospectives.** [`impatient-programming`](https://github.com/david-engelmann/impatient-programming) is the playbook, [`flighttape`](https://github.com/david-engelmann/flighttape) records each session, [`retroforge`](https://github.com/david-engelmann/retroforge) turns a retrospective into a pull request, [`unheard`](https://github.com/david-engelmann/unheard) scores which rules agents follow, [`bluepencil`](https://github.com/david-engelmann/bluepencil) edits the rules, [`touchstone`](https://github.com/david-engelmann/touchstone) runs changes as experiments, [`secondtake`](https://github.com/david-engelmann/secondtake) watches for regressions, [`tetlock`](https://github.com/david-engelmann/tetlock) grades predictions, and [`muda`](https://github.com/david-engelmann/muda) bills rework to its&nbsp;cause.

**Knowledge and memory.** [`onrecord`](https://github.com/david-engelmann/onrecord) stores memories as claims with evidence, [`leafpile`](https://github.com/david-engelmann/leafpile) keeps them in files you own, [`perishables`](https://github.com/david-engelmann/perishables) finds what went stale, [`anchorwatch`](https://github.com/david-engelmann/anchorwatch) queues repairs, [`almanac-ai`](https://github.com/david-engelmann/almanac-ai) catches catalog drift, and [`earful`](https://github.com/david-engelmann/earful) sorts&nbsp;feedback.

**Libraries.** [`atproto`](https://github.com/david-engelmann/atproto) is a typed OCaml client for the AT&nbsp;Protocol, the open protocol behind Bluesky, with OAuth and the firehose built in. [`placekit`](https://github.com/david-engelmann/placekit) is a typed Python client for the Google Places&nbsp;API on a Rust core, with sync and async clients. [`youtube_stats`](https://github.com/beatgig/youtube_stats), [`soundcloud_stats`](https://github.com/beatgig/soundcloud_stats), and [`meta_stats`](https://github.com/beatgig/meta_stats) are Rust with Python&nbsp;bindings.

**Upstream.** 25 merged pull requests in [`warp`](https://github.com/warpdotdev/warp/pulls?q=is%3Apr+is%3Amerged+author%3Adavid-engelmann), [`doccano-client`](https://github.com/doccano/doccano-client/pulls?q=is%3Apr+is%3Amerged+author%3Adavid-engelmann), [`opam-repository`](https://github.com/ocaml/opam-repository/pulls?q=is%3Apr+is%3Amerged+author%3Adavid-engelmann), [`helmor`](https://github.com/dohooo/helmor/pulls?q=is%3Apr+is%3Amerged+author%3Adavid-engelmann), [`turbodbc`](https://github.com/blue-yonder/turbodbc/pulls?q=is%3Apr+is%3Amerged+author%3Adavid-engelmann), and others.

**Smaller things.** [`logsmith`](https://github.com/david-engelmann/logsmith) writes changelogs, [`libsql-client-ocaml`](https://github.com/david-engelmann/libsql-client-ocaml) and [`DoccanoClient.jl`](https://github.com/david-engelmann/DoccanoClient.jl) are clients in OCaml and Julia, and [`nvim`](https://github.com/david-engelmann/nvim), [`wezterm`](https://github.com/david-engelmann/wezterm), [`aerospace`](https://github.com/david-engelmann/aerospace), and [`sketchybar`](https://github.com/david-engelmann/sketchybar) are my setup. [`homebrew-tap`](https://github.com/david-engelmann/homebrew-tap) installs seven of the&nbsp;tools.

### Skills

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
  <img src="./assets/skills-wide-dark.svg" alt="Skills. Languages: Rust, Python, TypeScript, Go, SQL, OCaml, Lean 4, Swift, C++, Lua, Julia, WGSL. AI and agents: MCP, A2A, ACP, RAG, LLM agents, Agent evals, Mechanism design, pgvector. Models and GPUs: PyTorch, LoRA, vLLM, Reinforcement learning, Triton, CUDA, Interpretability. Frontend and mobile: React Native, Expo, React, Next.js, TanStack Query, Tamagui, WebGPU. Backend and APIs: Tokio, Axum, FastAPI, GraphQL, gRPC, WebSocket, PyO3, WebAssembly. Data: PostgreSQL, Delta Lake, Iceberg, DataFusion, Arrow, Kafka, Redis, Raft. Infrastructure and observability: AWS, Google Cloud, Docker, Kubernetes, Helm, GitHub Actions, OpenTelemetry. Formal methods: Lean 4, Mathlib, TLA+, Kani, E-graphs, Proof certificates, in-toto attestations. Testing: pytest, Playwright, proptest, Simulation testing, Mutation testing, cargo-fuzz." />
</picture></a>
</p>

<details>
<summary>Full skills list</summary>
<br>

<b>Languages:</b> Rust, Python, TypeScript, Go, SQL, Bash, OCaml, Swift, Lua, C, C++, C#, Julia, Lean 4, WGSL<br>
<b>AI and agents:</b> MCP (Model Context Protocol), A2A (Agent2Agent protocol), ACP (Agent Client Protocol), LLM agents, Agent evals, OpenAI API, Anthropic API, Vector search, Rig, Claude Code, pgvector, LiteLLM, Gemini API, Vercel AI SDK, RAG (retrieval-augmented generation), Mechanism design<br>
<b>Models and GPUs:</b> Reinforcement learning, PyTorch, LoRA, vLLM, Transformers, PEFT, Interpretability, safetensors, GGUF, Triton, CUDA, WebGPU<br>
<b>Backend and APIs:</b> Tokio, Axum, FastAPI, GraphQL, gRPC, Pydantic, WebAssembly, Protobuf, PyO3, REST APIs, WebSocket, Node.js, OpenAPI, Stripe API, Slack API<br>
<b>Data:</b> PostgreSQL, Delta Lake, DataFusion, Arrow, Raft, SQLx, Redis, SQLAlchemy, Kafka, Parquet, Typesense, Alembic, pandas, SQLite, Polars, PostGIS, S3, Iceberg, DuckDB<br>
<b>Frontend and mobile:</b> React Native, Expo, EAS (Expo Application Services), Tamagui, React, TanStack Query, Vite, Next.js, Zustand, Storybook, Leptos, Tauri<br>
<b>Infrastructure, CI/CD, and observability:</b> Docker, GitHub Actions, Kubernetes, Kustomize, Porter, Cloudflare Workers, Helm, AWS, Nix, Google Cloud, Firebase, Vercel, OpenTelemetry, tracing, Prometheus, Tempo, Loki, Grafana, Sentry, PostHog, Databricks<br>
<b>Formal methods:</b> Lean 4, Mathlib, TLA+, Kani, E-graphs, Proof certificates, in-toto attestations<br>
<b>Testing and developer tools:</b> pytest, Playwright, Vitest, proptest, Deterministic simulation testing, loom, cargo-fuzz, cargo-mutants, CLI tools, Ruff, uv, Poetry, Neovim, Warp, Mutation testing

</details>

---

I prefer open source and try to help where I can. Pinned repos below for a current slice. Off the keyboard, I'm usually outside. All my toasters are&nbsp;analog.

<sub><sup>Optimally, someone pays me to do analysis on Bob Dylan and Grateful&nbsp;Dead&nbsp;songs.</sup></sub>
