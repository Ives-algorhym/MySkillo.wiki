<head></head><h1 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Architecture Overview</h1><blockquote style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><p>All decisions documented here were made in architecture discussions. Links to each discussion are provided at the end of every section.</p></blockquote><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Table of contents</h2><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#philosophy">Philosophy</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#package-structure">Package structure</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#dependency-rule">Dependency rule</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#package-responsibilities">Package responsibilities</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#communication-patterns">Communication patterns</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#dependency-injection">Dependency injection</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#logging-architecture">Logging architecture</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#composition-flow">Composition flow</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#presentation-strategy">Presentation strategy</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#resume--internal-layers">Resume — internal layers</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#adding-a-new-feature">Adding a new feature</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#open-items--v2">Open items — v2</a></li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Philosophy</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Two principles govern every architectural decision in this project.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>1. The compiler is the best code reviewer.</strong><span class="Apple-converted-space"> </span>Swift packages enforce boundaries at compile time — not by convention, not by code review. A wrong dependency is a compile error.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>2. Convention is not architecture.</strong><span class="Apple-converted-space"> </span>A rule that the compiler does not enforce is a rule that will eventually be broken under deadline pressure.</p><blockquote style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><p>→ Full discussion:<span class="Apple-converted-space"> </span><a href="https://claude.ai/discussions/1">Discussion #1 — Project structure + dependency rule</a></p></blockquote><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Package structure</h2><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>MySkillo (UIKit app host)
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
</code></pre><blockquote style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><p>→ Full discussion:<span class="Apple-converted-space"> </span><a href="https://claude.ai/discussions/1">Discussion #1 — Project structure + dependency rule</a></p></blockquote><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Dependency rule</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">One rule. Absolute. No exceptions.</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>Dependencies point inward only.
Inner layers never import outer layers.
</code></pre><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>         ┌─────────────────────────────┐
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
</code></pre><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>AppCore           → can import anything
FeatureContracts  → can import UIKit · SwiftUI
Resume            → can import FeatureContracts · PlatformContracts only
                    CANNOT import AppCore
                    CANNOT import Logging
                    CANNOT import other features
PlatformContracts → can import Foundation only
Logging           → CANNOT be imported by features
</code></pre><blockquote style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><p>→ Full discussion:<span class="Apple-converted-space"> </span><a href="https://claude.ai/discussions/1">Discussion #1 — Project structure + dependency rule</a></p></blockquote><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Package responsibilities</h2>
Package | Owner | Imported by | Purpose
-- | -- | -- | --
PlatformContracts | Platform | every feature | platform abstractions features depend on
Logging | Platform | AppCore only | DefaultLogger · LogSink · InMemoryLogSink
FeatureContracts | Architecture | AppCore + features | boundary contracts between app and features
AppCore | Architecture | app target only | composition root · wiring · DI container
Resume | Feature | AppCore only | video resume feature

<hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><em>MySkillo — internal documentation — confidential</em><span class="Apple-converted-space"> </span><em>Last updated: June 2026</em></p># Architecture Overview

> All decisions documented here were made in architecture discussions.
> Links to each discussion are provided at the end of every section.

---

## Table of contents

- [[Philosophy](https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#philosophy)](#philosophy)
- [[Package structure](https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#package-structure)](#package-structure)
- [[Dependency rule](https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#dependency-rule)](#dependency-rule)
- [[Package responsibilities](https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#package-responsibilities)](#package-responsibilities)
- [[Communication patterns](https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#communication-patterns)](#communication-patterns)
- [[Dependency injection](https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#dependency-injection)](#dependency-injection)
- [[Logging architecture](https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#logging-architecture)](#logging-architecture)
- [[Composition flow](https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#composition-flow)](#composition-flow)
- [[Presentation strategy](https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#presentation-strategy)](#presentation-strategy)
- [[Resume — internal layers](https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#resume--internal-layers)](#resume--internal-layers)
- [[Adding a new feature](https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#adding-a-new-feature)](#adding-a-new-feature)
- [[Open items — v2](https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#open-items--v2)](#open-items--v2)

---

## Philosophy

Two principles govern every architectural decision in this project.

**1. The compiler is the best code reviewer.**
Swift packages enforce boundaries at compile time — not by convention, not by code review. A wrong dependency is a compile error.

**2. Convention is not architecture.**
A rule that the compiler does not enforce is a rule that will eventually be broken under deadline pressure.

> → Full discussion: [[Discussion #1 — Project structure + dependency rule](https://claude.ai/discussions/1)](../../discussions/1)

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

> → Full discussion: [[Discussion #1 — Project structure + dependency rule](https://claude.ai/discussions/1)](../../discussions/1)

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

> → Full discussion: [[Discussion #1 — Project structure + dependency rule](https://claude.ai/discussions/1)](../../discussions/1)

---

## Package responsibilities

| Package | Owner | Imported by | Purpose |
|---|---|---|---|
| `PlatformContracts` | Platform | every feature | platform abstractions features depend on |
| `Logging` | Platform | AppCore only | DefaultLogger · LogSink · InMemoryLogSink |
| `FeatureContracts` | Architecture | AppCore + features | boundary contracts between app and features |
| `AppCore` | Architecture | app target only | composition root · wiring · DI container |
| `Resume` | Feature | AppCore only | video resume feature |

> → Full discussion: [[Discussion #1](https://claude.ai/discussions/1)](../../discussions/1) · [[Discussion #2](https://claude.ai/discussions/2)](../../discussions/2) · [[Discussion #3](https://claude.ai/discussions/3)](../../discussions/3) · [[Discussion #4](https://claude.ai/discussions/4)](../../discussions/4) · [[Discussion #5](https://claude.ai/discussions/5)](../../discussions/5)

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

> → Full discussion: [[Discussion #1 — Project structure + dependency rule](https://claude.ai/discussions/1)](../../discussions/1)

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

> → Full discussion: [[Discussion #5 — AppCore](https://claude.ai/discussions/5)](../../discussions/5)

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

> → Full discussion: [[Discussion #2 — PlatformContracts](https://claude.ai/discussions/2)](../../discussions/2) · [[Discussion #3 — Logging](https://claude.ai/discussions/3)](../../discussions/3)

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

> → Full discussion: [[Discussion #5 — AppCore](https://claude.ai/discussions/5)](../../discussions/5)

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

> → Full discussion: [[Discussion #5 — AppCore](https://claude.ai/discussions/5)](../../discussions/5)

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

> → Full discussion: [[Discussion #47 — Video Resume feature kickoff](https://claude.ai/discussions/47)](../../discussions/47)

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

> → Full discussion: [[Discussion #1 — Project structure + dependency rule](https://claude.ai/discussions/1)](../../discussions/1)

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
| Discussion #1 — Project structure + dependency rule | [[View](https://claude.ai/discussions/1)](../../discussions/1) |
| Discussion #2 — PlatformContracts | [[View](https://claude.ai/discussions/2)](../../discussions/2) |
| Discussion #3 — Logging | [[View](https://claude.ai/discussions/3)](../../discussions/3) |
| Discussion #4 — FeatureContracts | [[View](https://claude.ai/discussions/4)](../../discussions/4) |
| Discussion #5 — AppCore | [[View](https://claude.ai/discussions/5)](../../discussions/5) |
| Discussion #47 — Video Resume feature kickoff | [[View](https://claude.ai/discussions/47)](../../discussions/47) |
| Wiki — Ubiquitous Language | [[View](https://claude.ai/chat/Feature-Video-Resume-Ubiquitous-Language)](Feature-Video-Resume-Ubiquitous-Language) |
| Wiki — BDD Scenarios | [[View](https://claude.ai/chat/Feature-Video-Resume-BDD-Scenarios)](Feature-Video-Resume-BDD-Scenarios) |
| Wiki — Home | [[View](https://claude.ai/chat/Home)](Home) |

---

*MySkillo — internal documentation — confidential*
*Last updated: June 2026*