# Matthew Goluba

Software engineer and network engineer. I am building **[ThothOS](https://thothos.net)** — business software that builds itself to fit the customer — self-funded, on AI agent infrastructure of my own design.

📫 **mkgoluba@outlook.com**

*Last updated 2026-12-23. ThothOS counts were measured from the repository on that date.*

---

## Background

I am an L3 engineer in enterprise network virtualization support (NSX, HCX, Aria Operations, vCenter, ESXi). Before that I was a Network Virtualization Engineer and then a Senior Network Virtualization Engineer at VMware. Before VMware I built, upgraded and operated ISP and MSP infrastructure: at a wireless ISP with 800+ subscribers I led deployment of a redundant 11 GHz OSPF backhaul loop, configured a 3.65 GHz LTE network and filed FCC licenses; at a second ISP I upgraded the fiber infrastructure from 100 Mbps to 1 Gbps, with BGP and OSPF across two 1 Gbps feeds and a 10 Gbps internal network, and hosted websites for more than 100 customers.

I hold a B.S. in Information Technology, but much of the working skill set is self-taught — Linux, bash, and routing protocols learned during the ISP years because production networks required it. In 2023–24 I hired a professional engineer at $50/hour for one-on-one instruction in software engineering, paid for out of my own pocket.

Beyond the public portfolio, the systems I have designed and operated span several categories: high-throughput PII detection and redaction pipelines (built in Python, converted to Rust for performance, with self-training feedback loops in which user-reported misses propagate automatically back into the detection layer); a scheduling and approval platform used across global regions; runtime emulators that run cloud-only application source locally, so thousands of backend tests can run against the real source without the cloud environment; and browser extensions with machine-enforced requirements coverage, where an unmapped requirement fails the build.

---

## ThothOS — [thothos.net](https://thothos.net)

**Business software that builds itself to fit you.** The published roadmap is three phases: build a complete business platform; teach it to build itself; launch it publicly. The platform and the AI builder are built, and the homepage demo is live at thothos.net. ThothOS is **prelaunch**, and no launch date has been set. It has been in development since April 2023.

Current state:

- **About 1.7 million lines of product TypeScript** (about 6,300 source files, comments included, tests and generated code excluded) **across 24 integrated workspaces** — invoicing, contracts with e-signature, scheduling, inventory, email marketing, learning management, IPAM/network administration, and customer and employee portals over one shared data layer. Point-of-sale on Stripe Terminal is built but held back from launch.
- **About 270 entity models, each declared once.** From each manifest, a shared kernel and code generation derive the Mongoose model, GraphQL resolvers, cached server readers, TanStack Query hooks, and Zod input schemas. The model, API, and types come from one source, and most forms use the generated validation too.
- **First-party authentication** — passwordless email/SMS/TOTP, 384-bit session tokens SHA-256-hashed at rest, OIDC and SAML 2.0 SSO with SCIM provisioning. No Auth0, Clerk, or NextAuth.
- **The homepage demo is the production builder.** An anonymous visitor's build request runs the real builder tools against a disposable draft in a sandbox, constrained by an allowlist of draft-only tools, a denylist covering everything that publishes, writes records, moves money, or reaches the network, and a static check that the two sets never intersect.
- **AI-built workspaces use the same code as hand-built ones.** The builder writes configuration that activates the same canonical routes, components, and server data paths as the shipped product — not generated lookalikes. A parity harness compares the chat-built company, employee, and customer experience against the hand-built reference.
- **The agent operates the business as well as building it** — more than 50 tool modules spanning accounting, contracts, invoicing, network administration, loyalty, inventory forecasting, and scheduling.
- **A large test suite, written to run against a real build and a real database:** about 900 Playwright spec files across the five portals, the public site, and the API, plus more than 13,000 unit and integration test files.

The architecture is deliberately built ahead of current AI economics. Model selection is centralized in one configuration file, AI usage is metered and priced at cost plus 15% beyond a pooled per-seat credit, and capability boundaries are policy objects. Those dials are set where today's inference costs make sense; as costs fall, they turn up. The end state — a full AI-builder platform — is designed for now, and expands on a price curve rather than a rewrite.

---

## cat-annihilation — [github.com/goobz22/cat-annihilation](https://github.com/goobz22/cat-annihilation)

This project is two separate implementations of the same wave-survival game, sharing the design but no code.

The first is a playable browser game built on **Three.js / React Three Fiber** (React 19, Zustand): wave-based enemy AI with projectile and collision systems, procedurally placed forest scenery, an NPC and story-encounter layer with quest tracking and dialog, elemental spells with an inventory hotbar, character customization with equipment, mobile support with a virtual joystick, and persistent save state — in roughly 10K lines across 45 modules, including defensive details like per-entity error boundaries that recover a crashed enemy without tearing down the running wave.

The second is a **from-scratch C++20 / Vulkan / CUDA engine** — no Unity, Unreal, or third-party renderer — built to run the same game natively and to understand the full path from draw call to pixel. The web build serves as the specification: the gameplay constants the two builds share live in one header, cited to their web source lines, and rendered output was checked against screenshots of the running web game.

Running in the native game today: Vulkan rendering with real-time directional shadows; CUDA rigid-body physics (spatial-hash broadphase, analytic sphere/box/capsule narrow phase) sized for 20,000 bodies; a CUDA particle simulation with stream compaction; a custom ECS on C++20 concepts; and SIMD math. Written, but not yet connected to the running game: a render graph with topological pass sorting and per-resource barriers, a clustered deferred PBR path with a 16×9×24 light grid, cascaded shadow maps with a Guillotine-packed atlas, a work-stealing job scheduler, custom allocators, and GPU timestamp profiling.

**About 450 C++/CUDA source files and 1,200+ deterministic, replayable test cases**, with a headless test harness that drives the engine through scripted input and screen-state assertions.

---

## Engineering methodology

Spec-, test-, and bug-driven, backed by tooling where possible:

- **Bugs are treated as classes, not instances.** Confirming a bug means first writing a detection script that enumerates the same shape across the codebase, with a self-test proving it flags the defective pattern and stays silent on the compliant one. The class is then fixed at the root, architecturally where possible, and the detector is added to the project's check suite. ThothOS has **more than 1,200 such detector scripts**.
- **Tests must fail first.** The working rule: a regression test is written against the defect and confirmed red before the fix; tests are not edited to reach green; and the reviewer of a change is a fresh context, not its author.
- **AI review runs automatically.** Git hooks start a background model review of code commits, and of pushes in the main repositories, with content-addressed verdict caching and large diffs split into batches. The review is advisory: findings are recorded and fixed in follow-up commits.
- **Release readiness is a computed number, not a judgment.** On the ThothOS readiness scoreboard, a required check that has not been measured counts as unknown and keeps the release at not-shippable, and skipped tests never count as green.
- **The measuring instruments are audited too** — tested against planted defects and checked for scans that examined nothing.

---

## Open source

| Project | Description |
|---|---|
| [Network-Monitor](https://github.com/Technologies-Unlimited/Network-Monitor) | Distributed network monitoring in Go — ~36K lines, distributed nodes with gRPC peer connections and a heartbeat lifecycle, bandwidth testing over parallel gRPC streams, SNMPv3, raw ICMP, 4,424 OID definitions across 122 vendor templates, 14 diagnostic tools. |
| [goobs-frontend](https://github.com/goobz22/goobs-frontend) | A complete React design system on [npm](https://www.npmjs.com/package/goobs-frontend) — 100+ components, 261 icons, CSS-module design tokens, a zod-native form engine, nine runtime dependencies. About 174K lines of TypeScript across 720 files. Consumed from npm in ThothOS. [Storybook.](https://storybook.technologiesunlimited.net/) |
| [cat-annihilation](https://github.com/goobz22/cat-annihilation) | The browser game and C++20/Vulkan/CUDA engine described above. |
| [data-redactor](https://github.com/goobz22/data-redactor) | Presidio-backed PII redaction for text, images (OCR), and PDF before data reaches an AI system — token, mask, hash, and synthetic-data strategies. |
| [next-smart-hmr](https://github.com/Technologies-Unlimited/next-smart-hmr) | Route-aware HMR for Next.js ([npm](https://www.npmjs.com/package/next-smart-hmr)) — dependency-graph-driven so only affected tabs refresh; about 25 ms for a full graph build over 7,785 edges on a 2,301-file application when tested. |
| [HomeSchoolApp](https://github.com/Technologies-Unlimited/HomeSchoolApp) | Event-management platform for homeschool communities (Next.js 16, React 19, MongoDB). |

---

**Matthew Goluba** · [ThothOS](https://thothos.net) · **mkgoluba@outlook.com**
