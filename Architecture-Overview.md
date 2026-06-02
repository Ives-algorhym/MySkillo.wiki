# Architecture Overview

> All decisions documented here were made in architecture discussions.
> Links to each discussion are provided at the end of every section.

---

## Table of contents

- [Philosophy](#philosophy)
- [Package structure](#package-structure)
- [Dependency rule](#dependency-rule)
- [Package responsibilities](#package-responsibilities)
- [Communication patterns](#communication-patterns)
- [Dependency injection](#dependency-injection)
- [Logging architecture](#logging-architecture)
- [Composition flow](#composition-flow)
- [Presentation strategy](#presentation-strategy)
- [Resume — internal layers](#resume--internal-layers)
- [Adding a new feature](#adding-a-new-feature)
- [Open items — v2](#open-items--v2)

---

## Philosophy

Two principles govern every architectural decision in this project.

**1. The compiler is the best code reviewer.**
Swift packages enforce boundaries at compile time — not by convention, not by code review. A wrong dependency is a compile error.

**2. Convention is not architecture.**
A rule that the compiler does not enforce is a rule that will eventually be broken under deadline pressure.

> → Full discussion: [Discussion #1 — Project structure + dependency rule](../../discussions/1)

---

## Package structure

```
MySkillo (UIKit app host)
│
├── Platform/
│   ├── PlatformContracts      ← feature-facing platform abstractions
│   └── Logging                ← concrete logging infrastructure
│
├── FeatureSupport/
│   └── FeatureContracts       ← boundary contracts (app ↔ features)
│
├── Features/
│   └── Resume                 ← video resume feature (v1)
│
└── AppCore                    ← composition root · DI container · wiring
```

> → Full discussion: [Discussion #1 — Project structure + dependency rule](../../discussions/1)

---

## Dependency rule

One rule. Absolute. No exceptions.

```
Dependencies point inward only.
Inner layers never import outer layers.
```

```
         ┌─────────────────────────────┐
         │           AppCore           │ ← imports everything
         └──────────────┬──────────────┘
                        │ depends on
         ┌──────────────▼──────────────┐
         │       FeatureContracts      │ ← boundary
         └──────────────┬──────────────┘
                        │ implemented by
         ┌──────────────▼──────────────┐
         │            Resume           │ ← imports contracts only
         └──────────────┬──────────────┘
                        │ depends on
         ┌──────────────▼──────────────┐
         │      PlatformContracts      │ ← platform abstractions
         └──────────────┬──────────────┘
                        │ implemented by
         ┌──────────────▼──────────────┐
         │            Logging          │ ← infrastructure
         └─────────────────────────────┘
```

```
AppCore           → can import anything
FeatureContracts  → can import UIKit · SwiftUI
Resume            → can import FeatureContracts · PlatformContracts only
                    CANNOT import AppCore
                    CANNOT import Logging
                    CANNOT import other features
PlatformContracts → can import Foundation only
Logging           → CANNOT be imported by features
```

> → Full discussion: [Discussion #1 — Project structure + dependency rule](../../discussions/1)

---

## Package responsibilities

| Package | Owner | Imported by | Purpose |
|---|---|---|---|
| `PlatformContracts` | Platform | every feature | platform abstractions features depend on |
| `Logging` | Platform | AppCore only | DefaultLogger · LogSink · InMemoryLogSink |
| `FeatureContracts` | Architecture | AppCore + features | boundary contracts between app and features |
| `AppCore` | Architecture | app target only | composition root · wiring · DI container |
| `Resume` | Feature | AppCore only | video resume feature |

> → Full discussion: [Discussion #1](../../discussions/1) · [Discussion #2](../../discussions/2) · [Discussion #3](../../discussions/3) · [Discussion #4](../../discussions/4) · [Discussion #5](../../discussions/5)

---

## Communication patterns

Three patterns. No others exist.

---

**Pattern 1 — Protocol contract**
Used when AppCore needs functionality from a feature.

```swift
// FeatureContracts
@MainActor
public protocol ResumeFeatureProviding {
    func makeResumeViewController() -> UIViewController
}

// AppCore — depends on protocol only
let vc = try container.resolve(ResumeFeatureProviding.self)
                      .makeResumeViewController()
```

---

**Pattern 2 — Platform abstraction**
Used when a feature needs a platform capability.

```swift
// Resume — depends on abstraction only
final class AnalyzeTakeUseCase {
    private let logger: any Logging
    init(logger: any Logging) { self.logger = logger }
}
```

---

**Pattern 3 — Registration bridge**
Used when AppCore wires a feature into the container.

```swift
// AppCore — the seam. Controlled boundary crossing.
public enum ResumeRegister: DependencyRegistering {
    public static func register(in container: Container) throws {
        try container.register(ResumeFeatureProviding.self) { _ in
            ResumeFeature()
        }
    }
}
```

> → Full discussion: [Discussion #1 — Project structure + dependency rule](../../discussions/1)

---

## Dependency injection

Factory-based. No caching. No singleton. No third party.

```swift
try container.register(MyProtocol.self) { _ in MyConcreteImpl() }
let instance = try container.resolve(MyProtocol.self)
```

**Registration order — matters:**

```
1. Environment        ← needed by everything
2. Platform services  ← needed by features
3. Features           ← registered last
```

```swift
enum ResolutionError: Error {
    case missingRegistration
    case typeMismatch
}
```

> → Full discussion: [Discussion #5 — AppCore](../../discussions/5)

---

## Logging architecture

Two-level design. Features get simplicity. Infrastructure gets structure.

```
PlatformContracts.Logging     ← features import this
  func log(_ string: String)

Platform.Logger               ← AppCore only
  func log(_ entry: LogEntry)
```

**LoggingAdapter** — bridges both levels. Lives in AppCore.

```swift
final class LoggingAdapter: Logging {
    private let logger: any Logger
    func log(_ string: String) {
        logger.log(LogEntry(message: string))
    }
}
```

**Fan-out:**
```
DefaultLogger → [LogSink]
                  ├── InMemoryLogSink  (tests)
                  ├── ConsoleSink      (v2)
                  └── CrashSink        (v2)
```

> → Full discussion: [Discussion #2 — PlatformContracts](../../discussions/2) · [Discussion #3 — Logging](../../discussions/3)

---

## Composition flow

**UIKit path:**
```
App launch → CompositionRoot(.development)
  → makeContainer()
  → makeUIKitRoot()
      → resolve ResumeFeatureProviding
      → RootCoordinator(resumeProvider:)
  → coordinator.start()
      → window.rootViewController = tabBarController
```

**SwiftUI path:**
```
App launch → CompositionRoot(.production)
  → makeContainer()
  → makeSwiftUIRoot()
      → resolve ResumeSwiftUIFeatureProviding
      → RootView(resumeProvider:)
  → window.rootViewController = UIHostingController(rootView:)
```

**Environment toggle:**

```swift
public static let production = Environment(
    name: "production",
    presentationStack: .swiftUI
)

public static let development = Environment(
    name: "development",
    presentationStack: .uiKit
)
```

> → Full discussion: [Discussion #5 — AppCore](../../discussions/5)

---

## Presentation strategy

Both UIKit and SwiftUI paths fully built in v1.
Not a migration. Two complete independent stacks.
Same domain. Same use cases. Same infrastructure.

**Shared across both paths:**
```
Domain/          entities · value objects · events · protocols
Application/     use cases
Infrastructure/  one implementation — serves both paths
```

**Not shared — separate per path:**

| Layer | UIKit | SwiftUI |
|---|---|---|
| State | delegates + KVO | @Observable (iOS 17) |
| Async | GCD + DispatchGroup | async/await + TaskGroup |
| Events | NotificationCenter | AsyncStream + Combine |
| Navigation | UINavigationController | NavigationStack |
| Memory | manual weak references | structured concurrency |

> → Full discussion: [Discussion #5 — AppCore](../../discussions/5)

---

## Resume — internal layers

```
Resume/Sources/Resume/
├── Domain/                    ← zero framework imports
│   ├── Entities/
│   ├── ValueObjects/
│   ├── Events/
│   └── Protocols/
├── Application/               ← domain protocols only
│   └── UseCases/
├── Infrastructure/            ← all frameworks isolated here
│   ├── Recording/
│   ├── Analysis/
│   ├── Location/
│   └── Persistence/
└── Presentation/
    ├── UIKit/                 ← GCD · delegates · KVO
    │   ├── Coordinator/
    │   ├── Profile/
    │   ├── Recorder/
    │   ├── ReportCard/
    │   └── Identity/
    └── SwiftUI/               ← @Observable · async/await
        ├── Coordinator/
        ├── Profile/
        ├── Recorder/
        ├── ReportCard/
        └── Identity/
```

> → Full discussion: [Discussion #47 — Video Resume feature kickoff](../../discussions/47)

---

## Adding a new feature

```
Step 1 — New Swift package:        Features/Onboarding
Step 2 — New contract:             FeatureContracts/OnboardingFeatureProviding
Step 3 — Conform in feature:       OnboardingFeature: OnboardingFeatureProviding
Step 4 — Registration bridge:      AppCore/OnboardingRegister
Step 5 — Add to FeatureRegistry:   OnboardingRegister.self
```

**Files changed in existing packages: one line.**

> Adding a new feature never requires modifying existing feature packages.
> Only AppCore wiring and FeatureContracts change.

> → Full discussion: [Discussion #1 — Project structure + dependency rule](../../discussions/1)

---

## Open items — v2

| Item | Reason deferred |
|---|---|
| `LogEntry` metadata — level · timestamp · subsystem | v1 observability needs are minimal |
| `ConsoleSink` + `CrashSink` | Production logging is a v2 concern |
| SwiftUI `ResumeFeatureProviding` with concrete View type | Shape defined when SwiftUI Resume is built |
| Additional tab bar features | Not in v1 scope |

---

## Related

| Resource | Link |
|---|---|
| Discussion #1 — Project structure + dependency rule | [View](../../discussions/1) |
| Discussion #2 — PlatformContracts | [View](../../discussions/2) |
| Discussion #3 — Logging | [View](../../discussions/3) |
| Discussion #4 — FeatureContracts | [View](../../discussions/4) |
| Discussion #5 — AppCore | [View](../../discussions/5) |
| Discussion #47 — Video Resume feature kickoff | [View](../../discussions/47) |
| Wiki — Ubiquitous Language | [View](Feature-Video-Resume-Ubiquitous-Language) |
| Wiki — BDD Scenarios | [View](Feature-Video-Resume-BDD-Scenarios) |
| Wiki — Home | [View](Home) |

---

*MySkillo — internal documentation — confidential*
*Last updated: June 2026*
