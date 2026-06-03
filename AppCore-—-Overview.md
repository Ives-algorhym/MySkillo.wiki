# AppCore — Overview

> For the full decision discussion see [Discussion #2 — AppCore](https://github.com/Ives-algorhym/MySkillo/discussions/72)

---

## What is AppCore

AppCore is the backbone of this project.
It does not provide user value directly.
It exists to wire together the packages that do.
It is the composition root — the single place where
all dependencies are assembled and connected.

---

## Responsibilities

```
Container               ← factory-based DI · no caching · no singleton
DependencyRegistering   ← static registration contract for features
FeatureRegistry         ← bulk registration · ordered · rethrows
CompositionRoot         ← lazy container · UIKit + SwiftUI roots
Environment             ← production/development · PresentationStack toggle
LoggingAdapter          ← bridges Logging ↔ Logger (decided in Discussion #5)
ResumeRegister          ← registration bridge for Resume package
RootCoordinator         ← UIKit tab bar · protocol-backed · testable
RootView                ← SwiftUI entry point · wired to SwiftUI coordinator
```

---

## Dependency injection

Factory-based. No caching. No singleton. No third party.
Each `resolve` call invokes the factory and returns
a new instance. Wrong usage produces a typed error —
never silent failure.

Constrained to `@MainActor` — all DI wiring happens
on the main thread. Not a performance constraint —
a correctness constraint.

---

## Registration order

Order matters. Platform services must be registered
before features. A feature resolving a platform service
during its own registration will fail if the service
is not already in the container.

```
1. Environment        ← needed by everything
2. Platform services  ← needed by features
3. Features           ← registered last — always
```

> Always include the error in fatal error messages.
> `fatalError("Failed to build container: \(error)")`
> A crash log without the error is useless in production.

---

## Feature registration pattern

Each feature provides a caseless enum registrant.
A caseless enum cannot be instantiated — enforces
static-only usage at compile time.

```
ResumeRegister: DependencyRegistering
  → registers ResumeFeatureProviding
  → registers ResumeSwiftUIFeatureProviding
```

`FeatureRegistry` coordinates all registrants in order.
Adding a new feature adds one line to the registry —
no existing files change.

---

## Composition root

`CompositionRoot` owns the container as a lazy property.
Initialized on first access — not at creation time.
No partial state risk — the container is either
fully built or the app terminates.

Two factory methods:
```
makeUIKitRoot()    → RootCoordinating (UIKit path)
makeSwiftUIRoot()  → some View (SwiftUI path)
```

`Environment.presentationStack` decides which runs:
```
.production  → SwiftUI path
.development → UIKit path
```

---

## Graceful degradation

If feature registration fails — a `FallbackResumeProvider`
produces an empty `UIViewController`. The app launches
with minimal functionality. No crash.
Crash reporting (v2) surfaces the failure to engineers
before users are affected.

---

## Decisions

| Decision | Outcome |
|---|---|
| DI container | Factory-based · no caching · no singleton · no third party |
| Thread safety | `@MainActor` on Container |
| Resolution failure | Typed `ResolutionError` — never silent |
| Registration order | Environment → Platform → Features — always |
| Fatal errors | Always include the underlying error |
| Feature registrants | Caseless enum — cannot be instantiated |
| Graceful degradation | Fallback provider · crash reporting in v2 |
| Dual presentation | Fully separate UIKit + SwiftUI coordinators |
| Environment toggle | `production` → SwiftUI · `development` → UIKit |
| Lazy container | First access only · no partial state risk |
| RootCoordinator | Protocol-backed — testable |

---

## Deferred to v2

| Item | Reason |
|---|---|
| Crash reporting sink | v1 observability minimal |
| Console logging sink | Production logging is v2 concern |
| Error UI in fallback | Crash reporting covers this |

---
