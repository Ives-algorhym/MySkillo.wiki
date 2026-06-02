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
| [Discussion Index](Discussion-Index) | Every architecture discussion indexed by topic and decision |

---

## Platform

| Page | Description |
|---|---|
| [PlatformContracts](Platform-PlatformContracts) | Logging protocol design — what features depend on |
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
| [PRD v1.0](Feature-Video-Resume-PRD) | Product requirements — problem, KPIs, 6-day timeline, risks |
| [Design](Feature-Video-Resume-Design) | Figma explorations, screen designs, direction decisions |
| [Ubiquitous Language](Feature-Video-Resume-Ubiquitous-Language) | Every domain term defined and frozen before code |
| [BDD Scenarios](Feature-Video-Resume-BDD-Scenarios) | 38 scenarios across 6 features — the test contract |
| [Decision Log](Feature-Video-Resume-Decision-Log) | All cross-functional decisions with owners and dates |

---

## Quick links

| Resource | Link |
|---|---|
| GitHub Discussions | [View all discussions](../../discussions) |
| GitHub Issues | [View all issues](../../issues) |
| CI/CD pipeline | [View runs](../../actions) |
| README | [View](../../blob/main/README.md) |

---

## Wiki conventions