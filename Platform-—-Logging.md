> For the full decision discussion see [Discussion #5 — Logging](../../discussions/5)

---

## What is the Logging package

Concrete logging infrastructure for MySkillo.
Never imported by feature packages directly.
Only `AppCore` knows this package exists.

```
Imports:     Foundation · PlatformContracts
Imported by: AppCore only
Purpose:     structured logging pipeline behind
             the PlatformContracts.Logging abstraction
```

---

## Types

```
LogEntry              ← structured log message · message: String
                        foundation for future level/timestamp in v2

LogSink protocol      ← write(_ entry: LogEntry)
                        a destination that receives log entries

Logger protocol       ← log(_ entry: LogEntry)
                        infrastructure-facing logging contract

DefaultLogger         ← final class · fan-out to [any LogSink]
                        extend via sinks — never via subclassing

InMemoryLogSink       ← class · stores entries in memory
                        the test spy — no mocking framework needed
                        private(set) entries — external code reads only
```

---

## The fan-out pattern

```
DefaultLogger
  → [any LogSink]
      ├── InMemoryLogSink  ← active in v1 (tests)
      ├── ConsoleSink      ← v2
      └── CrashSink        ← v2
```

Adding a new sink never requires touching `DefaultLogger`.
Open/closed principle at the infrastructure level.

---

## The LoggingAdapter

Bridges `PlatformContracts.Logging` and `Platform.Logger`.
Lives in `AppCore` — the only package that imports both.
Translates `log(_ string: String)` into
`logger.log(LogEntry(message: string))`.

Registered in `makeContainer()` before features:

```
Registration order — final:
  1. Environment
  2. Logging (LoggingAdapter wrapping DefaultLogger)
  3. Features
```

> This closes the open item from Discussion #2.
> Platform services are now defined.
> Registration order is complete and final.

---

## InMemoryLogSink — the test spy

```swift
// In tests — inject and observe
let sink = InMemoryLogSink()
let logger = DefaultLogger(sinks: [sink])
let adapter = LoggingAdapter(logger: logger)
// after action
#expect(sink.entries.first?.message == "expected message")
```

**Why class not struct:**
A struct passed into `[any LogSink]` is boxed into
an existential container as a copy. The logger writes
to the copy — the test observes the original.
Entries are invisible. A class holds one shared instance.

**Why `private(set)` on entries:**
External code can read entries — never write directly.
Only `write(_ entry:)` can append.
Prevents test state corruption from outside.

---

## Key design decisions

**`LogEntry` is a struct — not a String**
A String cannot carry metadata, cannot be filtered
by level, cannot be routed to different sinks.
`LogEntry` is the foundation for future observability.
Construction is centralized in `LoggingAdapter` —
one file to update when `LogEntry` gains new fields in v2.

**`DefaultLogger` is final**
Composed through sinks — never through inheritance.
`final` signals: "add a sink, never a subclass."
Also enables compiler devirtualization.

---

## Decisions

| Decision | Outcome |
|---|---|
| `LogEntry` | Struct · `message: String` |
| `LogSink` | Protocol · `write(_ entry: LogEntry)` |
| `Logger` | Protocol · `log(_ entry: LogEntry)` |
| `DefaultLogger` | `final class` · fan-out to `[any LogSink]` |
| `InMemoryLogSink` | `class` — reference semantics required |
| `private(set) entries` | External reads only — never direct writes |
| `LoggingAdapter` | Lives in `AppCore` · bridges `Logging` ↔ `Logger` |
| Registration | Before features — Environment → Logging → Features |
| Extend behavior | Add a `LogSink` — never subclass `DefaultLogger` |

---

## Deferred to v2

| Item | Reason |
|---|---|
| Log levels in `LogEntry` | No production requirements yet |
| `ConsoleSink` | Production logging is v2 concern |
| `CrashSink` | Production crash reporting is v2 concern |
| `LogEntry` metadata — timestamp · subsystem | v1 observability minimal |

---

## Related

| Resource | Link |
|---|---|
| Discussion #5 — Logging | [View](../../discussions/5) |
| Discussion #4 — PlatformContracts | [View](https://github.com/Ives-algorhym/MySkillo/discussions/75) |
| Discussion #2 — AppCore | [View](https://github.com/Ives-algorhym/MySkillo/discussions/72) |
| Wiki — Platform — PlatformContracts | [View](Platform-PlatformContracts) |
| Wiki — AppCore — Overview | [View](AppCore-Overview) |
| Wiki — Architecture Overview | [View](Architecture-Overview) |
| Wiki — Home | [View](Home) |

---

*MySkillo — internal documentation — confidential*
*Last updated: June 2026*
