# MySkillo — Wiki

> Internal documentation for the MySkillo iOS project.
> Start here. Every other page is linked from this page.

---

## How to navigate this Wiki

This Wiki is organized by layer — not by feature.
Architecture decisions live with the layer they affect.
Feature documentation lives under the feature.
Read the Architecture section before reading any feature section.

---

## Architecture

| Page | Description |
|---|---|
| [Architecture Overview](Architecture-Overview) | Package map, dependency rule, communication patterns, composition flow |
| [Discussion Index](https://github.com/Ives-algorhym/MySkillo/discussions/categories/architecture-decision) | Every architecture discussion indexed by topic and decision |

---

## Platform

| Page | Description |
|---|---|
| [PlatformContracts](https://github.com/Ives-algorhym/MySkillo/wiki/Platform-—-PlatformContracts) | Logging protocol design — what features depend on |
| [Logging](Platform-Logging) | DefaultLogger, LogSink fan-out, InMemoryLogSink test spy |

---

## AppCore

| Page | Description |
|---|---|
| [AppCore Overview](AppCore-Overview) | Composition root, DI container, Environment, wiring decisions |

---

## Features

### Video Resume

| Page | Description |
|---|---|
| [PRD v1.0](https://github.com/Ives-algorhym/MySkillo/wiki/Feature-%E2%80%90-Video-Resume-PRD-v1.0) | Product requirements — problem, KPIs, 6-day timeline, risks |
| [Design](https://github.com/Ives-algorhym/MySkillo/wiki/Feature-—-Video-Resume-—-Design) | Figma explorations, screen designs, direction decisions |
| [Ubiquitous Language](https://github.com/Ives-algorhym/MySkillo/wiki/Feature-—-Video-Resume-—-Ubiquitous-Language) | Every domain term defined and frozen before code |
| [BDD Scenarios](https://github.com/Ives-algorhym/MySkillo/wiki/Feature-—-Video-Resume-—-BDD-Scenarios) | 38 scenarios across 6 features — the test contract |
| [Decision Log](https://github.com/Ives-algorhym/MySkillo/wiki/Feature-—-Video-Resume-—-Decision-Log) | All cross-functional decisions with owners and dates |

---

## Quick links

| Resource | Link |
|---|---|
| GitHub Discussions | [View all discussions](https://github.com/Ives-algorhym/MySkillo/discussions) |
| GitHub Issues | [View all issues](https://github.com/Ives-algorhym/MySkillo/issues) |
| CI/CD pipeline | [View runs](https://github.com/Ives-algorhym/MySkillo/actions/workflows/swift.yml) |
| README | [View](https://github.com/Ives-algorhym/MySkillo#) |

---

## Wiki conventions

| Convention | Rule |
|---|---|
| Page naming | Layer — Sublayer — Topic · Example: `Feature — Video Resume — PRD v1.0` |
| Decision format | Every decision has an owner and a date · decisions are never deleted — only superseded |
| Discussion links | Every Wiki page links to the discussion where its decisions were made |
| Version suffix | Pages with breaking changes get a new page · old pages kept for historical reference |

---

*MySkillo — internal documentation — confidential*
*Last updated: June 2026*