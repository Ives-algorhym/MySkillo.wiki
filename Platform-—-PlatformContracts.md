# Platform — PlatformContracts

> For the full decision discussion see [Discussion #3 — PlatformContracts](https://github.com/Ives-algorhym/MySkillo/discussions/75)

---

## What is PlatformContracts

A package of platform-level abstractions that feature
packages depend on. Features import this — never
the concrete implementations behind it.

```
Imports:     Foundation only
Imported by: every feature package
Purpose:     formal contracts between platform and features
```

> The word Contracts is intentional.
> These are formal agreements.
> Breaking a contract is a breaking change.
> Stability is the priority of this package.

---

## Current contracts

### Logging

```
func log(_ string: String)
```

Single method. String only. No structured entry.
No log levels. Features call it with a plain string.
The concrete implementation decides what to do with it.

**Why string only:**
```
Features should not construct log entries
That is an infrastructure concern — not a feature concern
The protocol surface must be as small as possible
The simpler the protocol — the simpler the test spy
```

**Why not os.log directly:**
```
Permanent coupling to Apple's logging API
No flexibility for crash reporting or log aggregation
A protocol costs almost nothing
The flexibility it provides is permanent
```

---

## Test conformance

Conforming to `Logging` in tests requires five lines.
No mocking framework. No setup overhead.

```swift
struct LoggerSpy: Logging {
    var messages: [String] = []
    mutating func log(_ string: String) {
        messages.append(string)
    }
}
```

> If your protocol is hard to conform to in tests —
> your protocol is doing too much.

---

## Package growth

New platform capabilities that features need
become protocols here first — never direct imports.

```
Current:
  Logging         ← func log(_ string: String)

Future candidates — not decided:
  Analytics       ← func track(_ event: String)
  FeatureFlags    ← func isEnabled(_ flag: String) -> Bool
```

> Every addition requires a discussion.
> Additions are potential breaking changes
> for every feature that imports this package.

---

## Decisions

| Decision | Outcome |
|---|---|
| Package imports | Foundation only — never UIKit · never SwiftUI |
| Logging interface | `func log(_ string: String)` — one method · string only |
| Why string only | Infrastructure concern — not a feature concern |
| Why not os.log | Permanent coupling · no flexibility |
| Log levels | Deferred to v2 — no real requirements yet |
| Test conformance | Simple spy — no mocking framework needed |
| Protocol additions | Require a discussion — breaking change for all importers |

---

## Deferred to v2

| Item | Reason |
|---|---|
| Log levels in Logging protocol | No real requirements yet |
| Additional platform contracts | Decided as features require them |

---

## Related

| Resource | Link |
|---|---|
| Discussion #3 — PlatformContracts | [View](https://github.com/Ives-algorhym/MySkillo/discussions/75) |
| Discussion #2 — AppCore | [View](https://github.com/Ives-algorhym/MySkillo/discussions/72) |
| Discussion #5 — Logging | [View](../../discussions/5) |
| Wiki — Architecture Overview | [View](Architecture-Overview) |
| Wiki — Platform — Logging | [View](Platform-Logging) |
| Wiki — Home | [View](Home) |

---

*MySkillo — internal documentation — confidential*
*Last updated: June 2026*
