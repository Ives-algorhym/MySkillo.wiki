<head></head><h1 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">MySkillo — Architecture overview</h1><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Table of contents</h2><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#philosophy">Philosophy</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#package-structure">Package structure</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#dependency-rule">Dependency rule</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#package-responsibilities">Package responsibilities</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#communication-patterns">Communication patterns</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#dependency-injection">Dependency injection</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#logging-architecture">Logging architecture</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#composition-flow">Composition flow</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#presentation-strategy">Presentation strategy</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#resume-feature--internal-layers">Resume feature — internal layers</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#adding-a-new-feature">Adding a new feature</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#open-items--v2">Open items — v2</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#related">Related</a></li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Philosophy</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Two principles govern every architectural decision in this project.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>1. The compiler is the best code reviewer.</strong></p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">A rule enforced by the compiler cannot be violated under deadline pressure. Swift packages enforce boundaries at compile time — not by convention, not by code review. If a dependency is wrong, the project does not compile.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>2. Convention is not architecture.</strong></p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">A folder structure with an implied layering rule is not an architecture. It is a suggestion. Every engineer on a team will interpret it differently. Every deadline will erode it. Real architecture makes wrong decisions impossible — not just discouraged.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Package structure</h2><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>MySkillo (UIKit app host)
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
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Dependency rule</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">One rule. Absolute. No exceptions.</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>Dependencies point inward only.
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
</code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Import rules per package:</strong></p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>AppCore           → can import anything
FeatureContracts  → can import UIKit · SwiftUI
Resume            → can import FeatureContracts · PlatformContracts
                    CANNOT import AppCore
                    CANNOT import Logging
                    CANNOT import other features
PlatformContracts → can import Foundation only
Logging           → can import PlatformContracts
                    CANNOT be imported by features
</code></pre><blockquote style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><p>If you find yourself adding AppCore as a dependency of Resume — stop. That is a dependency rule violation. The fix is always a protocol in FeatureContracts. Never a direct import.</p></blockquote><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Package responsibilities</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">PlatformContracts</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>Owner:       Platform team
Imports:     Foundation only
Imported by: every feature package
Purpose:     platform-level abstractions features depend on
             never the concrete implementations

Current contracts:
  Logging    ← func log(_ string: String)
</code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Features import<span class="Apple-converted-space"> </span><code>PlatformContracts</code><span class="Apple-converted-space"> </span>and depend on the<span class="Apple-converted-space"> </span><code>Logging</code><span class="Apple-converted-space"> </span>protocol. They never know if log output goes to the console, a crash reporter, or an analytics service. Swapping the implementation requires zero feature changes.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Logging</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>Owner:       Platform team
Imports:     Foundation · PlatformContracts
Imported by: AppCore only
Purpose:     concrete logging infrastructure
             never imported by feature packages directly

Types:
  Logger protocol       ← log(_ entry: LogEntry)
  LogSink protocol      ← write(_ entry: LogEntry)
  LogEntry struct       ← message: String
  DefaultLogger class   ← fan-out to [LogSink]
  InMemoryLogSink class ← test spy
</code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Fan-out pattern:</strong></p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>DefaultLogger
  → [LogSink]
      ├── InMemoryLogSink  (tests — currently active)
      ├── ConsoleSink      (v2)
      └── CrashSink        (v2)
</code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Adding a new sink never requires touching<span class="Apple-converted-space"> </span><code>DefaultLogger</code>. Open/closed principle applied at the infrastructure level.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">FeatureContracts</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>Owner:       Architecture
Imports:     UIKit · SwiftUI
Imported by: AppCore + feature packages
Purpose:     boundary contracts between AppCore and features
             AppCore depends on these protocols
             never on feature internals directly

Current contracts:
  ResumeFeatureProviding
    → makeResumeViewController() → UIViewController

  ResumeSwiftUIFeatureProviding
    → makeResumeView() → ResumeView: View
</code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>AppCore</code><span class="Apple-converted-space"> </span>depends on these protocols.<span class="Apple-converted-space"> </span><code>Resume</code><span class="Apple-converted-space"> </span>conforms to them.<span class="Apple-converted-space"> </span><code>AppCore</code><span class="Apple-converted-space"> </span>never imports<span class="Apple-converted-space"> </span><code>Resume</code><span class="Apple-converted-space"> </span>directly.<span class="Apple-converted-space"> </span><code>Resume</code><span class="Apple-converted-space"> </span>can be replaced, rewritten, or removed without touching a single line of<span class="Apple-converted-space"> </span><code>AppCore</code>.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">AppCore</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>Owner:       Architecture
Imports:     everything
Imported by: app target only
Purpose:     the only package that knows about all others
             wires everything together at startup
             single composition root
             never imported by features

Types:
  Container               ← factory-based DI
  DependencyRegistering   ← static register(in:) protocol
  FeatureRegistry         ← bulk registration coordinator
  CompositionRoot         ← central wiring · lazy container
  Environment             ← production · development
  LoggingAdapter          ← bridges Logging ↔ Logger
  ResumeRegister          ← bridges Resume into container
  RootCoordinator         ← UIKit tab bar assembly
  RootView                ← SwiftUI entry point
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Resume</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>Owner:       Feature team
Imports:     FeatureContracts · PlatformContracts
Imported by: AppCore (via ResumeRegister only)
Purpose:     video resume feature — v1

Internal layers:
  Domain/          ← zero framework imports
  Application/     ← domain protocols only
  Infrastructure/  ← all frameworks isolated here
  Presentation/
    UIKit/         ← GCD · delegates · KVO
    SwiftUI/       ← @Observable · async/await
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Communication patterns</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Every cross-package communication uses one of three patterns. No other patterns exist.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Pattern 1 — Protocol contract</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Used when AppCore needs functionality from a feature.</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code class="language-swift">// FeatureContracts — the contract
@MainActor
public protocol ResumeFeatureProviding {
    func makeResumeViewController() -&gt; UIViewController
}

// Resume — the conformance
public final class ResumeFeature: ResumeFeatureProviding {
    public func makeResumeViewController() -&gt; UIViewController {
        // Resume builds and returns its root view controller
    }
}

// AppCore — depends on protocol only
let provider = try container.resolve(ResumeFeatureProviding.self)
let vc = provider.makeResumeViewController()
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Pattern 2 — Platform abstraction</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Used when a feature needs a platform capability.</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code class="language-swift">// PlatformContracts — the abstraction
public protocol Logging {
    func log(_ string: String)
}

// Resume — depends on abstraction only
final class AnalyzeTakeUseCase {
    private let logger: any Logging
    init(logger: any Logging) { self.logger = logger }
}

// AppCore — injects the concrete implementation
try container.register(Logging.self) { _ in
    LoggingAdapter(
        logger: DefaultLogger(sinks: [InMemoryLogSink()])
    )
}
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Pattern 3 — Registration bridge</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Used when AppCore needs to wire a feature into the container without importing it directly.</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code class="language-swift">// AppCore/ResumeRegister.swift
// The seam — controlled boundary crossing
// Caseless enum — cannot be instantiated
public enum ResumeRegister: DependencyRegistering {
    public static func register(in container: Container) throws {
        try container.register(ResumeFeatureProviding.self) { _ in
            ResumeFeature()
        }
        try container.register(ResumeSwiftUIFeatureProviding.self) { _ in
            ResumeFeature()
        }
    }
}
</code></pre><blockquote style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><p><code>ResumeRegister</code><span class="Apple-converted-space"> </span>is the seam. The one place the boundary is intentionally crossed — in a controlled, explicit, reviewable way. Every other file in AppCore respects the boundary strictly.</p></blockquote><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Dependency injection</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Design</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Factory-based. No caching. No singleton. No shared state. Each call to<span class="Apple-converted-space"> </span><code>resolve</code><span class="Apple-converted-space"> </span>invokes the registered factory and returns a new instance. Lightweight. No third party.</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code class="language-swift">// Register
try container.register(MyProtocol.self) { _ in
    MyConcreteImpl()
}

// Resolve
let instance = try container.resolve(MyProtocol.self)
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Error types</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code class="language-swift">enum ResolutionError: Error {
    case missingRegistration  // no factory registered for type
    case typeMismatch         // factory returned wrong type
}
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Registration order</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Order matters. Features may resolve platform services during their own<span class="Apple-converted-space"> </span><code>register(in:)</code><span class="Apple-converted-space"> </span>call.</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code class="language-swift">private func makeContainer() -&gt; Container {
    let container = Container()
    do {
        // 1. Environment — needed by everything
        try container.register(Environment.self) { _ in
            self.environment
        }

        // 2. Platform services — needed by features
        try container.register(Logging.self) { _ in
            LoggingAdapter(
                logger: DefaultLogger(
                    sinks: [InMemoryLogSink()]
                )
            )
        }

        // 3. Features — registered last
        try registry.registerAll(in: container)
        return container

    } catch {
        fatalError("Failed to build container: \(error)")
    }
}
</code></pre><blockquote style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><p>Always register platform services before features. Always include the error in fatal error messages. A crash log without the error is useless in production.</p></blockquote><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Logging architecture</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Two-level design. Features get simplicity. Infrastructure gets structure.</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>PlatformContracts.Logging     ← feature-facing
  func log(_ string: String)
  simple · string only
  features import this

Platform.Logger               ← infrastructure-facing
  func log(_ entry: LogEntry)
  structured · extensible
  only AppCore sees this
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">LoggingAdapter</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Bridges the two levels. Lives in<span class="Apple-converted-space"> </span><code>AppCore</code><span class="Apple-converted-space"> </span>— the only package that imports both<span class="Apple-converted-space"> </span><code>PlatformContracts</code><span class="Apple-converted-space"> </span>and<span class="Apple-converted-space"> </span><code>Platform/Logging</code>.</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code class="language-swift">final class LoggingAdapter: Logging {
    private let logger: any Logger

    init(logger: any Logger) {
        self.logger = logger
    }

    func log(_ string: String) {
        logger.log(LogEntry(message: string))
    }
}
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">InMemoryLogSink — the test spy</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">No third party mocking framework needed for logging tests.</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code class="language-swift">// In tests
let sink = InMemoryLogSink()
let logger = DefaultLogger(sinks: [sink])
let adapter = LoggingAdapter(logger: logger)

// After action
#expect(sink.entries.first?.message == "expected message")
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Composition flow</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">UIKit path</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>App launch
  → SceneDelegate
  → CompositionRoot(
        environment: .development,
        registry: FeatureRegistry(registrants: [
            ResumeRegister.self
        ])
    )
  → makeUIKitRoot()
      → container.resolve(ResumeFeatureProviding.self)
      → RootCoordinator(resumeProvider:)
  → coordinator.start()
      → tab bar assembled
      → window.rootViewController = tabBarController
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">SwiftUI path</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>App launch
  → MySkilloSwiftUIApp
  → CompositionRoot(
        environment: .production,
        registry: FeatureRegistry(registrants: [
            ResumeRegister.self
        ])
    )
  → makeSwiftUIRoot()
      → container.resolve(ResumeSwiftUIFeatureProviding.self)
      → RootView(resumeProvider:)
  → UIHostingController(rootView:)
      → window.rootViewController = hostingController
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Environment toggle</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code class="language-swift">public struct Environment: Sendable {
    public let name: String
    public let presentationStack: PresentationStack

    public enum PresentationStack: Sendable {
        case uiKit
        case swiftUI
    }

    public static let production = Environment(
        name: "production",
        presentationStack: .swiftUI
    )

    public static let development = Environment(
        name: "development",
        presentationStack: .uiKit
    )
}
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Presentation strategy</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Both UIKit and SwiftUI paths are fully built in v1. Not a migration. Not a wrapper. Two complete, independent presentation stacks consuming identical domain, application, and infrastructure layers.</p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">What is shared</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>Domain/          entities · value objects · events · protocols
Application/     use cases
Infrastructure/  one implementation — serves both paths
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">What is not shared</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>ViewModels       UIKit: GCD · delegates · KVO · NotificationCenter
                 SwiftUI: @Observable · async/await · AsyncStream

Views            UIKit: UIViewController subclasses
                 SwiftUI: View structs

Coordinators     UIKit: UINavigationController based
                 SwiftUI: NavigationStack based
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Technology map</h3>
Layer | UIKit path | SwiftUI path
-- | -- | --
State | delegates + KVO | @Observable (iOS 17)
Async | GCD + DispatchGroup | async/await + TaskGroup
Events | NotificationCenter | AsyncStream + Combine
Navigation | UINavigationController | NavigationStack
Memory | manual weak references | structured concurrency
Concurrency | completion handlers | async/await

<hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><em>MySkillo — internal documentation — confidential</em><span class="Apple-converted-space"> </span><em>Last updated: June 2026</em></p># MySkillo — Architecture overview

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
- [[Resume feature — internal layers](https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#resume-feature--internal-layers)](#resume-feature--internal-layers)
- [[Adding a new feature](https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#adding-a-new-feature)](#adding-a-new-feature)
- [[Open items — v2](https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#open-items--v2)](#open-items--v2)
- [[Related](https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#related)](#related)

---

## Philosophy

Two principles govern every architectural decision in this project.

**1. The compiler is the best code reviewer.**

A rule enforced by the compiler cannot be violated under deadline pressure. Swift packages enforce boundaries at compile time — not by convention, not by code review. If a dependency is wrong, the project does not compile.

**2. Convention is not architecture.**

A folder structure with an implied layering rule is not an architecture. It is a suggestion. Every engineer on a team will interpret it differently. Every deadline will erode it. Real architecture makes wrong decisions impossible — not just discouraged.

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

**Import rules per package:**

```
AppCore           → can import anything
FeatureContracts  → can import UIKit · SwiftUI
Resume            → can import FeatureContracts · PlatformContracts
                    CANNOT import AppCore
                    CANNOT import Logging
                    CANNOT import other features
PlatformContracts → can import Foundation only
Logging           → can import PlatformContracts
                    CANNOT be imported by features
```

> If you find yourself adding AppCore as a dependency
> of Resume — stop. That is a dependency rule violation.
> The fix is always a protocol in FeatureContracts.
> Never a direct import.

---

## Package responsibilities

### PlatformContracts

```
Owner:       Platform team
Imports:     Foundation only
Imported by: every feature package
Purpose:     platform-level abstractions features depend on
             never the concrete implementations

Current contracts:
  Logging    ← func log(_ string: String)
```

Features import `PlatformContracts` and depend on the
`Logging` protocol. They never know if log output goes
to the console, a crash reporter, or an analytics service.
Swapping the implementation requires zero feature changes.

---

### Logging

```
Owner:       Platform team
Imports:     Foundation · PlatformContracts
Imported by: AppCore only
Purpose:     concrete logging infrastructure
             never imported by feature packages directly

Types:
  Logger protocol       ← log(_ entry: LogEntry)
  LogSink protocol      ← write(_ entry: LogEntry)
  LogEntry struct       ← message: String
  DefaultLogger class   ← fan-out to [LogSink]
  InMemoryLogSink class ← test spy
```

**Fan-out pattern:**

```
DefaultLogger
  → [LogSink]
      ├── InMemoryLogSink  (tests — currently active)
      ├── ConsoleSink      (v2)
      └── CrashSink        (v2)
```

Adding a new sink never requires touching `DefaultLogger`.
Open/closed principle applied at the infrastructure level.

---

### FeatureContracts

```
Owner:       Architecture
Imports:     UIKit · SwiftUI
Imported by: AppCore + feature packages
Purpose:     boundary contracts between AppCore and features
             AppCore depends on these protocols
             never on feature internals directly

Current contracts:
  ResumeFeatureProviding
    → makeResumeViewController() → UIViewController

  ResumeSwiftUIFeatureProviding
    → makeResumeView() → ResumeView: View
```

`AppCore` depends on these protocols. `Resume` conforms
to them. `AppCore` never imports `Resume` directly.
`Resume` can be replaced, rewritten, or removed without
touching a single line of `AppCore`.

---

### AppCore

```
Owner:       Architecture
Imports:     everything
Imported by: app target only
Purpose:     the only package that knows about all others
             wires everything together at startup
             single composition root
             never imported by features

Types:
  Container               ← factory-based DI
  DependencyRegistering   ← static register(in:) protocol
  FeatureRegistry         ← bulk registration coordinator
  CompositionRoot         ← central wiring · lazy container
  Environment             ← production · development
  LoggingAdapter          ← bridges Logging ↔ Logger
  ResumeRegister          ← bridges Resume into container
  RootCoordinator         ← UIKit tab bar assembly
  RootView                ← SwiftUI entry point
```

---

### Resume

```
Owner:       Feature team
Imports:     FeatureContracts · PlatformContracts
Imported by: AppCore (via ResumeRegister only)
Purpose:     video resume feature — v1

Internal layers:
  Domain/          ← zero framework imports
  Application/     ← domain protocols only
  Infrastructure/  ← all frameworks isolated here
  Presentation/
    UIKit/         ← GCD · delegates · KVO
    SwiftUI/       ← @Observable · async/await
```

---

## Communication patterns

Every cross-package communication uses one of three
patterns. No other patterns exist.

---

### Pattern 1 — Protocol contract

Used when AppCore needs functionality from a feature.

```swift
// FeatureContracts — the contract
@MainActor
public protocol ResumeFeatureProviding {
    func makeResumeViewController() -> UIViewController
}

// Resume — the conformance
public final class ResumeFeature: ResumeFeatureProviding {
    public func makeResumeViewController() -> UIViewController {
        // Resume builds and returns its root view controller
    }
}

// AppCore — depends on protocol only
let provider = try container.resolve(ResumeFeatureProviding.self)
let vc = provider.makeResumeViewController()
```

---

### Pattern 2 — Platform abstraction

Used when a feature needs a platform capability.

```swift
// PlatformContracts — the abstraction
public protocol Logging {
    func log(_ string: String)
}

// Resume — depends on abstraction only
final class AnalyzeTakeUseCase {
    private let logger: any Logging
    init(logger: any Logging) { self.logger = logger }
}

// AppCore — injects the concrete implementation
try container.register(Logging.self) { _ in
    LoggingAdapter(
        logger: DefaultLogger(sinks: [InMemoryLogSink()])
    )
}
```

---

### Pattern 3 — Registration bridge

Used when AppCore needs to wire a feature into
the container without importing it directly.

```swift
// AppCore/ResumeRegister.swift
// The seam — controlled boundary crossing
// Caseless enum — cannot be instantiated
public enum ResumeRegister: DependencyRegistering {
    public static func register(in container: Container) throws {
        try container.register(ResumeFeatureProviding.self) { _ in
            ResumeFeature()
        }
        try container.register(ResumeSwiftUIFeatureProviding.self) { _ in
            ResumeFeature()
        }
    }
}
```

> `ResumeRegister` is the seam. The one place the
> boundary is intentionally crossed — in a controlled,
> explicit, reviewable way. Every other file in AppCore
> respects the boundary strictly.

---

## Dependency injection

### Design

Factory-based. No caching. No singleton. No shared state.
Each call to `resolve` invokes the registered factory
and returns a new instance. Lightweight. No third party.

```swift
// Register
try container.register(MyProtocol.self) { _ in
    MyConcreteImpl()
}

// Resolve
let instance = try container.resolve(MyProtocol.self)
```

### Error types

```swift
enum ResolutionError: Error {
    case missingRegistration  // no factory registered for type
    case typeMismatch         // factory returned wrong type
}
```

### Registration order

Order matters. Features may resolve platform services
during their own `register(in:)` call.

```swift
private func makeContainer() -> Container {
    let container = Container()
    do {
        // 1. Environment — needed by everything
        try container.register(Environment.self) { _ in
            self.environment
        }

        // 2. Platform services — needed by features
        try container.register(Logging.self) { _ in
            LoggingAdapter(
                logger: DefaultLogger(
                    sinks: [InMemoryLogSink()]
                )
            )
        }

        // 3. Features — registered last
        try registry.registerAll(in: container)
        return container

    } catch {
        fatalError("Failed to build container: \(error)")
    }
}
```

> Always register platform services before features.
> Always include the error in fatal error messages.
> A crash log without the error is useless in production.

---

## Logging architecture

Two-level design. Features get simplicity.
Infrastructure gets structure.

```
PlatformContracts.Logging     ← feature-facing
  func log(_ string: String)
  simple · string only
  features import this

Platform.Logger               ← infrastructure-facing
  func log(_ entry: LogEntry)
  structured · extensible
  only AppCore sees this
```

### LoggingAdapter

Bridges the two levels. Lives in `AppCore` — the only
package that imports both `PlatformContracts` and
`Platform/Logging`.

```swift
final class LoggingAdapter: Logging {
    private let logger: any Logger

    init(logger: any Logger) {
        self.logger = logger
    }

    func log(_ string: String) {
        logger.log(LogEntry(message: string))
    }
}
```

### InMemoryLogSink — the test spy

No third party mocking framework needed for logging tests.

```swift
// In tests
let sink = InMemoryLogSink()
let logger = DefaultLogger(sinks: [sink])
let adapter = LoggingAdapter(logger: logger)

// After action
#expect(sink.entries.first?.message == "expected message")
```

---

## Composition flow

### UIKit path

```
App launch
  → SceneDelegate
  → CompositionRoot(
        environment: .development,
        registry: FeatureRegistry(registrants: [
            ResumeRegister.self
        ])
    )
  → makeUIKitRoot()
      → container.resolve(ResumeFeatureProviding.self)
      → RootCoordinator(resumeProvider:)
  → coordinator.start()
      → tab bar assembled
      → window.rootViewController = tabBarController
```

### SwiftUI path

```
App launch
  → MySkilloSwiftUIApp
  → CompositionRoot(
        environment: .production,
        registry: FeatureRegistry(registrants: [
            ResumeRegister.self
        ])
    )
  → makeSwiftUIRoot()
      → container.resolve(ResumeSwiftUIFeatureProviding.self)
      → RootView(resumeProvider:)
  → UIHostingController(rootView:)
      → window.rootViewController = hostingController
```

### Environment toggle

```swift
public struct Environment: Sendable {
    public let name: String
    public let presentationStack: PresentationStack

    public enum PresentationStack: Sendable {
        case uiKit
        case swiftUI
    }

    public static let production = Environment(
        name: "production",
        presentationStack: .swiftUI
    )

    public static let development = Environment(
        name: "development",
        presentationStack: .uiKit
    )
}
```

---

## Presentation strategy

Both UIKit and SwiftUI paths are fully built in v1.
Not a migration. Not a wrapper. Two complete,
independent presentation stacks consuming identical
domain, application, and infrastructure layers.

### What is shared

```
Domain/          entities · value objects · events · protocols
Application/     use cases
Infrastructure/  one implementation — serves both paths
```

### What is not shared

```
ViewModels       UIKit: GCD · delegates · KVO · NotificationCenter
                 SwiftUI: @Observable · async/await · AsyncStream

Views            UIKit: UIViewController subclasses
                 SwiftUI: View structs

Coordinators     UIKit: UINavigationController based
                 SwiftUI: NavigationStack based
```

### Technology map

| Layer | UIKit path | SwiftUI path |
|---|---|---|
| State | delegates + KVO | @Observable (iOS 17) |
| Async | GCD + DispatchGroup | async/await + TaskGroup |
| Events | NotificationCenter | AsyncStream + Combine |
| Navigation | UINavigationController | NavigationStack |
| Memory | manual weak references | structured concurrency |
| Concurrency | completion handlers | async/await |

---

## Resume feature — internal layers

```
Resume/
└── Sources/Resume/
    │
    ├── Domain/                    ← zero framework imports
    │   ├── Entities/
    │   │   ├── Take.swift
    │   │   ├── UserIdentity.swift
    │   │   ├── CoachingReport.swift
    │   │   ├── VideoResume.swift
    │   │   └── DimensionScore.swift
    │   ├── ValueObjects/
    │   │   ├── InterviewScore.swift
    │   │   ├── TakeDuration.swift
    │   │   ├── FillerWordCount.swift
    │   │   ├── WordsPerMinute.swift
    │   │   ├── NonEmptyString.swift
    │   │   ├── VerifiedLocation.swift
    │   │   ├── Coordinate.swift
    │   │   ├── Suggestion.swift
    │   │   ├── TakeStatus.swift
    │   │   ├── DimensionType.swift
    │   │   ├── RecordingSessionState.swift
    │   │   ├── AnalysisPipelineState.swift
    │   │   ├── PacingAssessment.swift
    │   │   ├── RecordingError.swift
    │   │   ├── AnalysisError.swift
    │   │   ├── LocationError.swift
    │   │   └── TakeError.swift
    │   ├── Events/
    │   │   ├── RecordingStarted.swift
    │   │   ├── RecordingCompleted.swift
    │   │   ├── AnalysisStarted.swift
    │   │   ├── AnalysisCompleted.swift
    │   │   └── TakePromoted.swift
    │   └── Protocols/
    │       ├── TakeRepository.swift
    │       ├── UserIdentityRepository.swift
    │       ├── TranscriptAnalyzer.swift
    │       ├── FaceAnalyzer.swift
    │       ├── NLPScorer.swift
    │       ├── PacingAnalyzer.swift
    │       ├── TakeTranscriber.swift
    │       ├── FieldDictationService.swift
    │       └── LocationVerificationService.swift
    │
    ├── Application/               ← domain protocols only
    │   └── UseCases/
    │       ├── Recording/
    │       │   ├── StartRecordingUseCase.swift
    │       │   └── StopRecordingUseCase.swift
    │       ├── Analysis/
    │       │   └── AnalyzeTakeUseCase.swift
    │       ├── Profile/
    │       │   ├── PromoteTakeUseCase.swift
    │       │   ├── DiscardTakeUseCase.swift
    │       │   └── FetchCoachingReportUseCase.swift
    │       └── Identity/
    │           ├── SaveUserIdentityUseCase.swift
    │           └── FetchUserIdentityUseCase.swift
    │
    ├── Infrastructure/            ← all frameworks isolated here
    │   ├── Recording/
    │   │   └── AVFoundationRecorder.swift
    │   ├── Analysis/
    │   │   ├── SpeechRecognizerService.swift
    │   │   ├── VisionFaceAnalyzer.swift
    │   │   ├── RulesBasedNLPScorer.swift
    │   │   └── RulesBasedPacingAnalyzer.swift
    │   ├── Location/
    │   │   └── MapKitLocationVerifier.swift
    │   └── Persistence/
    │       ├── SwiftDataTakeRepository.swift
    │       └── SwiftDataUserIdentityRepository.swift
    │
    └── Presentation/
        ├── UIKit/                 ← GCD · delegates · KVO
        │   ├── Coordinator/
        │   │   └── ResumeUIKitCoordinator.swift
        │   ├── Profile/
        │   │   ├── Profile[View](https://claude.ai/discussions/1)Controller.swift
        │   │   └── ProfileUIKit[View](https://claude.ai/discussions/2)Model.swift
        │   ├── Recorder/
        │   │   ├── Recorder[View](https://claude.ai/discussions/3)Controller.swift
        │   │   └── RecorderUIKit[View](https://claude.ai/discussions/4)Model.swift
        │   ├── ReportCard/
        │   │   ├── ReportCard[View](https://claude.ai/discussions/5)Controller.swift
        │   │   └── ReportCardUIKit[View](https://claude.ai/chat/Ubiquitous-Language)Model.swift
        │   └── Identity/
        │       ├── UserIdentity[View](https://claude.ai/chat/BDD-Scenarios)Controller.swift
        │       └── UserIdentityUIKit[View](https://claude.ai/docs/features/video-resume/PRD-v1.0.md)Model.swift
        └── SwiftUI/               ← @Observable · async/await
            ├── Coordinator/
            │   └── ResumeSwiftUICoordinator.swift
            ├── Profile/
            │   ├── ProfileView.swift
            │   └── ProfileSwiftUIViewModel.swift
            ├── Recorder/
            │   ├── RecorderView.swift
            │   └── RecorderSwiftUIViewModel.swift
            ├── ReportCard/
            │   ├── ReportCardView.swift
            │   └── ReportCardSwiftUIViewModel.swift
            └── Identity/
                ├── UserIdentityView.swift
                └── UserIdentitySwiftUIViewModel.swift
```

---

## Adding a new feature

```
Step 1 — Create new Swift package
         Features/Onboarding

Step 2 — Add contract to FeatureContracts
         OnboardingFeatureProviding.swift
         OnboardingSwiftUIFeatureProviding.swift

Step 3 — Conform in the feature package
         OnboardingFeature: OnboardingFeatureProviding
         OnboardingFeature: OnboardingSwiftUIFeatureProviding

Step 4 — Create registration bridge in AppCore
         OnboardingRegister: DependencyRegistering

Step 5 — Add to FeatureRegistry at startup
         FeatureRegistry(registrants: [
             ResumeRegister.self,
             OnboardingRegister.self
         ])
```

**Files changed in existing packages: one line.**

```swift
// AppCore — only this line changes
FeatureRegistry(registrants: [
    ResumeRegister.self,
    OnboardingRegister.self    // ← add here only
])
```

> Adding a new feature never requires modifying
> existing feature packages.
> Only AppCore wiring and FeatureContracts change.
> This is the open/closed principle at package level.

---

## Open items — v2

| Item | Reason deferred |
|---|---|
| `LogEntry` metadata — level · timestamp · subsystem | v1 observability needs are minimal |
| `ConsoleSink` + `CrashSink` | Production logging is a v2 concern |
| `ResumeSwiftUIFeatureProviding` with concrete View type | Shape defined when SwiftUI Resume is built |
| Additional tab bar features | Not in v1 scope |

---

## Related

| Resource | Link |
|---|---|
| Discussion #1 — Project structure + dependency rule | [View][d1] |
| Discussion #2 — PlatformContracts | [View][d2] |
| Discussion #3 — Logging | [View][d3] |
| Discussion #4 — FeatureContracts | [View][d4] |
| Discussion #5 — AppCore | [View][d5] |
|<head></head><h1 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">MySkillo — Architecture overview</h1><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Table of contents</h2><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#philosophy">Philosophy</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#package-structure">Package structure</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#dependency-rule">Dependency rule</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#package-responsibilities">Package responsibilities</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#communication-patterns">Communication patterns</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#dependency-injection">Dependency injection</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#logging-architecture">Logging architecture</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#composition-flow">Composition flow</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#presentation-strategy">Presentation strategy</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#resume-feature--internal-layers">Resume feature — internal layers</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#adding-a-new-feature">Adding a new feature</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#open-items--v2">Open items — v2</a></li><li><a href="https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#related">Related</a></li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Philosophy</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Two principles govern every architectural decision in this project.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>1. The compiler is the best code reviewer.</strong></p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">A rule enforced by the compiler cannot be violated under deadline pressure. Swift packages enforce boundaries at compile time — not by convention, not by code review. If a dependency is wrong, the project does not compile.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>2. Convention is not architecture.</strong></p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">A folder structure with an implied layering rule is not an architecture. It is a suggestion. Every engineer on a team will interpret it differently. Every deadline will erode it. Real architecture makes wrong decisions impossible — not just discouraged.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Package structure</h2><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>MySkillo (UIKit app host)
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
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Dependency rule</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">One rule. Absolute. No exceptions.</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>Dependencies point inward only.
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
</code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Import rules per package:</strong></p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>AppCore           → can import anything
FeatureContracts  → can import UIKit · SwiftUI
Resume            → can import FeatureContracts · PlatformContracts
                    CANNOT import AppCore
                    CANNOT import Logging
                    CANNOT import other features
PlatformContracts → can import Foundation only
Logging           → can import PlatformContracts
                    CANNOT be imported by features
</code></pre><blockquote style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><p>If you find yourself adding AppCore as a dependency of Resume — stop. That is a dependency rule violation. The fix is always a protocol in FeatureContracts. Never a direct import.</p></blockquote><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Package responsibilities</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">PlatformContracts</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>Owner:       Platform team
Imports:     Foundation only
Imported by: every feature package
Purpose:     platform-level abstractions features depend on
             never the concrete implementations

Current contracts:
  Logging    ← func log(_ string: String)
</code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Features import<span class="Apple-converted-space"> </span><code>PlatformContracts</code><span class="Apple-converted-space"> </span>and depend on the<span class="Apple-converted-space"> </span><code>Logging</code><span class="Apple-converted-space"> </span>protocol. They never know if log output goes to the console, a crash reporter, or an analytics service. Swapping the implementation requires zero feature changes.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Logging</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>Owner:       Platform team
Imports:     Foundation · PlatformContracts
Imported by: AppCore only
Purpose:     concrete logging infrastructure
             never imported by feature packages directly

Types:
  Logger protocol       ← log(_ entry: LogEntry)
  LogSink protocol      ← write(_ entry: LogEntry)
  LogEntry struct       ← message: String
  DefaultLogger class   ← fan-out to [LogSink]
  InMemoryLogSink class ← test spy
</code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Fan-out pattern:</strong></p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>DefaultLogger
  → [LogSink]
      ├── InMemoryLogSink  (tests — currently active)
      ├── ConsoleSink      (v2)
      └── CrashSink        (v2)
</code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Adding a new sink never requires touching<span class="Apple-converted-space"> </span><code>DefaultLogger</code>. Open/closed principle applied at the infrastructure level.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">FeatureContracts</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>Owner:       Architecture
Imports:     UIKit · SwiftUI
Imported by: AppCore + feature packages
Purpose:     boundary contracts between AppCore and features
             AppCore depends on these protocols
             never on feature internals directly

Current contracts:
  ResumeFeatureProviding
    → makeResumeViewController() → UIViewController

  ResumeSwiftUIFeatureProviding
    → makeResumeView() → ResumeView: View
</code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>AppCore</code><span class="Apple-converted-space"> </span>depends on these protocols.<span class="Apple-converted-space"> </span><code>Resume</code><span class="Apple-converted-space"> </span>conforms to them.<span class="Apple-converted-space"> </span><code>AppCore</code><span class="Apple-converted-space"> </span>never imports<span class="Apple-converted-space"> </span><code>Resume</code><span class="Apple-converted-space"> </span>directly.<span class="Apple-converted-space"> </span><code>Resume</code><span class="Apple-converted-space"> </span>can be replaced, rewritten, or removed without touching a single line of<span class="Apple-converted-space"> </span><code>AppCore</code>.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">AppCore</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>Owner:       Architecture
Imports:     everything
Imported by: app target only
Purpose:     the only package that knows about all others
             wires everything together at startup
             single composition root
             never imported by features

Types:
  Container               ← factory-based DI
  DependencyRegistering   ← static register(in:) protocol
  FeatureRegistry         ← bulk registration coordinator
  CompositionRoot         ← central wiring · lazy container
  Environment             ← production · development
  LoggingAdapter          ← bridges Logging ↔ Logger
  ResumeRegister          ← bridges Resume into container
  RootCoordinator         ← UIKit tab bar assembly
  RootView                ← SwiftUI entry point
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Resume</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>Owner:       Feature team
Imports:     FeatureContracts · PlatformContracts
Imported by: AppCore (via ResumeRegister only)
Purpose:     video resume feature — v1

Internal layers:
  Domain/          ← zero framework imports
  Application/     ← domain protocols only
  Infrastructure/  ← all frameworks isolated here
  Presentation/
    UIKit/         ← GCD · delegates · KVO
    SwiftUI/       ← @Observable · async/await
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Communication patterns</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Every cross-package communication uses one of three patterns. No other patterns exist.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Pattern 1 — Protocol contract</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Used when AppCore needs functionality from a feature.</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code class="language-swift">// FeatureContracts — the contract
@MainActor
public protocol ResumeFeatureProviding {
    func makeResumeViewController() -&gt; UIViewController
}

// Resume — the conformance
public final class ResumeFeature: ResumeFeatureProviding {
    public func makeResumeViewController() -&gt; UIViewController {
        // Resume builds and returns its root view controller
    }
}

// AppCore — depends on protocol only
let provider = try container.resolve(ResumeFeatureProviding.self)
let vc = provider.makeResumeViewController()
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Pattern 2 — Platform abstraction</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Used when a feature needs a platform capability.</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code class="language-swift">// PlatformContracts — the abstraction
public protocol Logging {
    func log(_ string: String)
}

// Resume — depends on abstraction only
final class AnalyzeTakeUseCase {
    private let logger: any Logging
    init(logger: any Logging) { self.logger = logger }
}

// AppCore — injects the concrete implementation
try container.register(Logging.self) { _ in
    LoggingAdapter(
        logger: DefaultLogger(sinks: [InMemoryLogSink()])
    )
}
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Pattern 3 — Registration bridge</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Used when AppCore needs to wire a feature into the container without importing it directly.</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code class="language-swift">// AppCore/ResumeRegister.swift
// The seam — controlled boundary crossing
// Caseless enum — cannot be instantiated
public enum ResumeRegister: DependencyRegistering {
    public static func register(in container: Container) throws {
        try container.register(ResumeFeatureProviding.self) { _ in
            ResumeFeature()
        }
        try container.register(ResumeSwiftUIFeatureProviding.self) { _ in
            ResumeFeature()
        }
    }
}
</code></pre><blockquote style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><p><code>ResumeRegister</code><span class="Apple-converted-space"> </span>is the seam. The one place the boundary is intentionally crossed — in a controlled, explicit, reviewable way. Every other file in AppCore respects the boundary strictly.</p></blockquote><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Dependency injection</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Design</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Factory-based. No caching. No singleton. No shared state. Each call to<span class="Apple-converted-space"> </span><code>resolve</code><span class="Apple-converted-space"> </span>invokes the registered factory and returns a new instance. Lightweight. No third party.</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code class="language-swift">// Register
try container.register(MyProtocol.self) { _ in
    MyConcreteImpl()
}

// Resolve
let instance = try container.resolve(MyProtocol.self)
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Error types</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code class="language-swift">enum ResolutionError: Error {
    case missingRegistration  // no factory registered for type
    case typeMismatch         // factory returned wrong type
}
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Registration order</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Order matters. Features may resolve platform services during their own<span class="Apple-converted-space"> </span><code>register(in:)</code><span class="Apple-converted-space"> </span>call.</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code class="language-swift">private func makeContainer() -&gt; Container {
    let container = Container()
    do {
        // 1. Environment — needed by everything
        try container.register(Environment.self) { _ in
            self.environment
        }

        // 2. Platform services — needed by features
        try container.register(Logging.self) { _ in
            LoggingAdapter(
                logger: DefaultLogger(
                    sinks: [InMemoryLogSink()]
                )
            )
        }

        // 3. Features — registered last
        try registry.registerAll(in: container)
        return container

    } catch {
        fatalError("Failed to build container: \(error)")
    }
}
</code></pre><blockquote style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><p>Always register platform services before features. Always include the error in fatal error messages. A crash log without the error is useless in production.</p></blockquote><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Logging architecture</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Two-level design. Features get simplicity. Infrastructure gets structure.</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>PlatformContracts.Logging     ← feature-facing
  func log(_ string: String)
  simple · string only
  features import this

Platform.Logger               ← infrastructure-facing
  func log(_ entry: LogEntry)
  structured · extensible
  only AppCore sees this
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">LoggingAdapter</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Bridges the two levels. Lives in<span class="Apple-converted-space"> </span><code>AppCore</code><span class="Apple-converted-space"> </span>— the only package that imports both<span class="Apple-converted-space"> </span><code>PlatformContracts</code><span class="Apple-converted-space"> </span>and<span class="Apple-converted-space"> </span><code>Platform/Logging</code>.</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code class="language-swift">final class LoggingAdapter: Logging {
    private let logger: any Logger

    init(logger: any Logger) {
        self.logger = logger
    }

    func log(_ string: String) {
        logger.log(LogEntry(message: string))
    }
}
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">InMemoryLogSink — the test spy</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">No third party mocking framework needed for logging tests.</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code class="language-swift">// In tests
let sink = InMemoryLogSink()
let logger = DefaultLogger(sinks: [sink])
let adapter = LoggingAdapter(logger: logger)

// After action
#expect(sink.entries.first?.message == "expected message")
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Composition flow</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">UIKit path</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>App launch
  → SceneDelegate
  → CompositionRoot(
        environment: .development,
        registry: FeatureRegistry(registrants: [
            ResumeRegister.self
        ])
    )
  → makeUIKitRoot()
      → container.resolve(ResumeFeatureProviding.self)
      → RootCoordinator(resumeProvider:)
  → coordinator.start()
      → tab bar assembled
      → window.rootViewController = tabBarController
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">SwiftUI path</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>App launch
  → MySkilloSwiftUIApp
  → CompositionRoot(
        environment: .production,
        registry: FeatureRegistry(registrants: [
            ResumeRegister.self
        ])
    )
  → makeSwiftUIRoot()
      → container.resolve(ResumeSwiftUIFeatureProviding.self)
      → RootView(resumeProvider:)
  → UIHostingController(rootView:)
      → window.rootViewController = hostingController
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Environment toggle</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code class="language-swift">public struct Environment: Sendable {
    public let name: String
    public let presentationStack: PresentationStack

    public enum PresentationStack: Sendable {
        case uiKit
        case swiftUI
    }

    public static let production = Environment(
        name: "production",
        presentationStack: .swiftUI
    )

    public static let development = Environment(
        name: "development",
        presentationStack: .uiKit
    )
}
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Presentation strategy</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Both UIKit and SwiftUI paths are fully built in v1. Not a migration. Not a wrapper. Two complete, independent presentation stacks consuming identical domain, application, and infrastructure layers.</p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">What is shared</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>Domain/          entities · value objects · events · protocols
Application/     use cases
Infrastructure/  one implementation — serves both paths
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">What is not shared</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>ViewModels       UIKit: GCD · delegates · KVO · NotificationCenter
                 SwiftUI: @Observable · async/await · AsyncStream

Views            UIKit: UIViewController subclasses
                 SwiftUI: View structs

Coordinators     UIKit: UINavigationController based
                 SwiftUI: NavigationStack based
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Technology map</h3>
Layer | UIKit path | SwiftUI path
-- | -- | --
State | delegates + KVO | @Observable (iOS 17)
Async | GCD + DispatchGroup | async/await + TaskGroup
Events | NotificationCenter | AsyncStream + Combine
Navigation | UINavigationController | NavigationStack
Memory | manual weak references | structured concurrency
Concurrency | completion handlers | async/await

<hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><em>MySkillo — internal documentation — confidential</em><span class="Apple-converted-space"> </span><em>Last updated: June 2026</em></p># MySkillo — Architecture overview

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
- [[Resume feature — internal layers](https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#resume-feature--internal-layers)](#resume-feature--internal-layers)
- [[Adding a new feature](https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#adding-a-new-feature)](#adding-a-new-feature)
- [[Open items — v2](https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#open-items--v2)](#open-items--v2)
- [[Related](https://claude.ai/chat/16e9de15-78ac-45de-9047-6d27f7587aa3#related)](#related)

---

## Philosophy

Two principles govern every architectural decision in this project.

**1. The compiler is the best code reviewer.**

A rule enforced by the compiler cannot be violated under deadline pressure. Swift packages enforce boundaries at compile time — not by convention, not by code review. If a dependency is wrong, the project does not compile.

**2. Convention is not architecture.**

A folder structure with an implied layering rule is not an architecture. It is a suggestion. Every engineer on a team will interpret it differently. Every deadline will erode it. Real architecture makes wrong decisions impossible — not just discouraged.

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

**Import rules per package:**

```
AppCore           → can import anything
FeatureContracts  → can import UIKit · SwiftUI
Resume            → can import FeatureContracts · PlatformContracts
                    CANNOT import AppCore
                    CANNOT import Logging
                    CANNOT import other features
PlatformContracts → can import Foundation only
Logging           → can import PlatformContracts
                    CANNOT be imported by features
```

> If you find yourself adding AppCore as a dependency
> of Resume — stop. That is a dependency rule violation.
> The fix is always a protocol in FeatureContracts.
> Never a direct import.

---

## Package responsibilities

### PlatformContracts

```
Owner:       Platform team
Imports:     Foundation only
Imported by: every feature package
Purpose:     platform-level abstractions features depend on
             never the concrete implementations

Current contracts:
  Logging    ← func log(_ string: String)
```

Features import `PlatformContracts` and depend on the
`Logging` protocol. They never know if log output goes
to the console, a crash reporter, or an analytics service.
Swapping the implementation requires zero feature changes.

---

### Logging

```
Owner:       Platform team
Imports:     Foundation · PlatformContracts
Imported by: AppCore only
Purpose:     concrete logging infrastructure
             never imported by feature packages directly

Types:
  Logger protocol       ← log(_ entry: LogEntry)
  LogSink protocol      ← write(_ entry: LogEntry)
  LogEntry struct       ← message: String
  DefaultLogger class   ← fan-out to [LogSink]
  InMemoryLogSink class ← test spy
```

**Fan-out pattern:**

```
DefaultLogger
  → [LogSink]
      ├── InMemoryLogSink  (tests — currently active)
      ├── ConsoleSink      (v2)
      └── CrashSink        (v2)
```

Adding a new sink never requires touching `DefaultLogger`.
Open/closed principle applied at the infrastructure level.

---

### FeatureContracts

```
Owner:       Architecture
Imports:     UIKit · SwiftUI
Imported by: AppCore + feature packages
Purpose:     boundary contracts between AppCore and features
             AppCore depends on these protocols
             never on feature internals directly

Current contracts:
  ResumeFeatureProviding
    → makeResumeViewController() → UIViewController

  ResumeSwiftUIFeatureProviding
    → makeResumeView() → ResumeView: View
```

`AppCore` depends on these protocols. `Resume` conforms
to them. `AppCore` never imports `Resume` directly.
`Resume` can be replaced, rewritten, or removed without
touching a single line of `AppCore`.

---

### AppCore

```
Owner:       Architecture
Imports:     everything
Imported by: app target only
Purpose:     the only package that knows about all others
             wires everything together at startup
             single composition root
             never imported by features

Types:
  Container               ← factory-based DI
  DependencyRegistering   ← static register(in:) protocol
  FeatureRegistry         ← bulk registration coordinator
  CompositionRoot         ← central wiring · lazy container
  Environment             ← production · development
  LoggingAdapter          ← bridges Logging ↔ Logger
  ResumeRegister          ← bridges Resume into container
  RootCoordinator         ← UIKit tab bar assembly
  RootView                ← SwiftUI entry point
```

---

### Resume

```
Owner:       Feature team
Imports:     FeatureContracts · PlatformContracts
Imported by: AppCore (via ResumeRegister only)
Purpose:     video resume feature — v1

Internal layers:
  Domain/          ← zero framework imports
  Application/     ← domain protocols only
  Infrastructure/  ← all frameworks isolated here
  Presentation/
    UIKit/         ← GCD · delegates · KVO
    SwiftUI/       ← @Observable · async/await
```

---

## Communication patterns

Every cross-package communication uses one of three
patterns. No other patterns exist.

---

### Pattern 1 — Protocol contract

Used when AppCore needs functionality from a feature.

```swift
// FeatureContracts — the contract
@MainActor
public protocol ResumeFeatureProviding {
    func makeResumeViewController() -> UIViewController
}

// Resume — the conformance
public final class ResumeFeature: ResumeFeatureProviding {
    public func makeResumeViewController() -> UIViewController {
        // Resume builds and returns its root view controller
    }
}

// AppCore — depends on protocol only
let provider = try container.resolve(ResumeFeatureProviding.self)
let vc = provider.makeResumeViewController()
```

---

### Pattern 2 — Platform abstraction

Used when a feature needs a platform capability.

```swift
// PlatformContracts — the abstraction
public protocol Logging {
    func log(_ string: String)
}

// Resume — depends on abstraction only
final class AnalyzeTakeUseCase {
    private let logger: any Logging
    init(logger: any Logging) { self.logger = logger }
}

// AppCore — injects the concrete implementation
try container.register(Logging.self) { _ in
    LoggingAdapter(
        logger: DefaultLogger(sinks: [InMemoryLogSink()])
    )
}
```

---

### Pattern 3 — Registration bridge

Used when AppCore needs to wire a feature into
the container without importing it directly.

```swift
// AppCore/ResumeRegister.swift
// The seam — controlled boundary crossing
// Caseless enum — cannot be instantiated
public enum ResumeRegister: DependencyRegistering {
    public static func register(in container: Container) throws {
        try container.register(ResumeFeatureProviding.self) { _ in
            ResumeFeature()
        }
        try container.register(ResumeSwiftUIFeatureProviding.self) { _ in
            ResumeFeature()
        }
    }
}
```

> `ResumeRegister` is the seam. The one place the
> boundary is intentionally crossed — in a controlled,
> explicit, reviewable way. Every other file in AppCore
> respects the boundary strictly.

---

## Dependency injection

### Design

Factory-based. No caching. No singleton. No shared state.
Each call to `resolve` invokes the registered factory
and returns a new instance. Lightweight. No third party.

```swift
// Register
try container.register(MyProtocol.self) { _ in
    MyConcreteImpl()
}

// Resolve
let instance = try container.resolve(MyProtocol.self)
```

### Error types

```swift
enum ResolutionError: Error {
    case missingRegistration  // no factory registered for type
    case typeMismatch         // factory returned wrong type
}
```

### Registration order

Order matters. Features may resolve platform services
during their own `register(in:)` call.

```swift
private func makeContainer() -> Container {
    let container = Container()
    do {
        // 1. Environment — needed by everything
        try container.register(Environment.self) { _ in
            self.environment
        }

        // 2. Platform services — needed by features
        try container.register(Logging.self) { _ in
            LoggingAdapter(
                logger: DefaultLogger(
                    sinks: [InMemoryLogSink()]
                )
            )
        }

        // 3. Features — registered last
        try registry.registerAll(in: container)
        return container

    } catch {
        fatalError("Failed to build container: \(error)")
    }
}
```

> Always register platform services before features.
> Always include the error in fatal error messages.
> A crash log without the error is useless in production.

---

## Logging architecture

Two-level design. Features get simplicity.
Infrastructure gets structure.

```
PlatformContracts.Logging     ← feature-facing
  func log(_ string: String)
  simple · string only
  features import this

Platform.Logger               ← infrastructure-facing
  func log(_ entry: LogEntry)
  structured · extensible
  only AppCore sees this
```

### LoggingAdapter

Bridges the two levels. Lives in `AppCore` — the only
package that imports both `PlatformContracts` and
`Platform/Logging`.

```swift
final class LoggingAdapter: Logging {
    private let logger: any Logger

    init(logger: any Logger) {
        self.logger = logger
    }

    func log(_ string: String) {
        logger.log(LogEntry(message: string))
    }
}
```

### InMemoryLogSink — the test spy

No third party mocking framework needed for logging tests.

```swift
// In tests
let sink = InMemoryLogSink()
let logger = DefaultLogger(sinks: [sink])
let adapter = LoggingAdapter(logger: logger)

// After action
#expect(sink.entries.first?.message == "expected message")
```

---

## Composition flow

### UIKit path

```
App launch
  → SceneDelegate
  → CompositionRoot(
        environment: .development,
        registry: FeatureRegistry(registrants: [
            ResumeRegister.self
        ])
    )
  → makeUIKitRoot()
      → container.resolve(ResumeFeatureProviding.self)
      → RootCoordinator(resumeProvider:)
  → coordinator.start()
      → tab bar assembled
      → window.rootViewController = tabBarController
```

### SwiftUI path

```
App launch
  → MySkilloSwiftUIApp
  → CompositionRoot(
        environment: .production,
        registry: FeatureRegistry(registrants: [
            ResumeRegister.self
        ])
    )
  → makeSwiftUIRoot()
      → container.resolve(ResumeSwiftUIFeatureProviding.self)
      → RootView(resumeProvider:)
  → UIHostingController(rootView:)
      → window.rootViewController = hostingController
```

### Environment toggle

```swift
public struct Environment: Sendable {
    public let name: String
    public let presentationStack: PresentationStack

    public enum PresentationStack: Sendable {
        case uiKit
        case swiftUI
    }

    public static let production = Environment(
        name: "production",
        presentationStack: .swiftUI
    )

    public static let development = Environment(
        name: "development",
        presentationStack: .uiKit
    )
}
```

---

## Presentation strategy

Both UIKit and SwiftUI paths are fully built in v1.
Not a migration. Not a wrapper. Two complete,
independent presentation stacks consuming identical
domain, application, and infrastructure layers.

### What is shared

```
Domain/          entities · value objects · events · protocols
Application/     use cases
Infrastructure/  one implementation — serves both paths
```

### What is not shared

```
ViewModels       UIKit: GCD · delegates · KVO · NotificationCenter
                 SwiftUI: @Observable · async/await · AsyncStream

Views            UIKit: UIViewController subclasses
                 SwiftUI: View structs

Coordinators     UIKit: UINavigationController based
                 SwiftUI: NavigationStack based
```

### Technology map

| Layer | UIKit path | SwiftUI path |
|---|---|---|
| State | delegates + KVO | @Observable (iOS 17) |
| Async | GCD + DispatchGroup | async/await + TaskGroup |
| Events | NotificationCenter | AsyncStream + Combine |
| Navigation | UINavigationController | NavigationStack |
| Memory | manual weak references | structured concurrency |
| Concurrency | completion handlers | async/await |

---

## Resume feature — internal layers

```
Resume/
└── Sources/Resume/
    │
    ├── Domain/                    ← zero framework imports
    │   ├── Entities/
    │   │   ├── Take.swift
    │   │   ├── UserIdentity.swift
    │   │   ├── CoachingReport.swift
    │   │   ├── VideoResume.swift
    │   │   └── DimensionScore.swift
    │   ├── ValueObjects/
    │   │   ├── InterviewScore.swift
    │   │   ├── TakeDuration.swift
    │   │   ├── FillerWordCount.swift
    │   │   ├── WordsPerMinute.swift
    │   │   ├── NonEmptyString.swift
    │   │   ├── VerifiedLocation.swift
    │   │   ├── Coordinate.swift
    │   │   ├── Suggestion.swift
    │   │   ├── TakeStatus.swift
    │   │   ├── DimensionType.swift
    │   │   ├── RecordingSessionState.swift
    │   │   ├── AnalysisPipelineState.swift
    │   │   ├── PacingAssessment.swift
    │   │   ├── RecordingError.swift
    │   │   ├── AnalysisError.swift
    │   │   ├── LocationError.swift
    │   │   └── TakeError.swift
    │   ├── Events/
    │   │   ├── RecordingStarted.swift
    │   │   ├── RecordingCompleted.swift
    │   │   ├── AnalysisStarted.swift
    │   │   ├── AnalysisCompleted.swift
    │   │   └── TakePromoted.swift
    │   └── Protocols/
    │       ├── TakeRepository.swift
    │       ├── UserIdentityRepository.swift
    │       ├── TranscriptAnalyzer.swift
    │       ├── FaceAnalyzer.swift
    │       ├── NLPScorer.swift
    │       ├── PacingAnalyzer.swift
    │       ├── TakeTranscriber.swift
    │       ├── FieldDictationService.swift
    │       └── LocationVerificationService.swift
    │
    ├── Application/               ← domain protocols only
    │   └── UseCases/
    │       ├── Recording/
    │       │   ├── StartRecordingUseCase.swift
    │       │   └── StopRecordingUseCase.swift
    │       ├── Analysis/
    │       │   └── AnalyzeTakeUseCase.swift
    │       ├── Profile/
    │       │   ├── PromoteTakeUseCase.swift
    │       │   ├── DiscardTakeUseCase.swift
    │       │   └── FetchCoachingReportUseCase.swift
    │       └── Identity/
    │           ├── SaveUserIdentityUseCase.swift
    │           └── FetchUserIdentityUseCase.swift
    │
    ├── Infrastructure/            ← all frameworks isolated here
    │   ├── Recording/
    │   │   └── AVFoundationRecorder.swift
    │   ├── Analysis/
    │   │   ├── SpeechRecognizerService.swift
    │   │   ├── VisionFaceAnalyzer.swift
    │   │   ├── RulesBasedNLPScorer.swift
    │   │   └── RulesBasedPacingAnalyzer.swift
    │   ├── Location/
    │   │   └── MapKitLocationVerifier.swift
    │   └── Persistence/
    │       ├── SwiftDataTakeRepository.swift
    │       └── SwiftDataUserIdentityRepository.swift
    │
    └── Presentation/
        ├── UIKit/                 ← GCD · delegates · KVO
        │   ├── Coordinator/
        │   │   └── ResumeUIKitCoordinator.swift
        │   ├── Profile/
        │   │   ├── Profile[View](https://claude.ai/discussions/1)Controller.swift
        │   │   └── ProfileUIKit[View](https://claude.ai/discussions/2)Model.swift
        │   ├── Recorder/
        │   │   ├── Recorder[View](https://claude.ai/discussions/3)Controller.swift
        │   │   └── RecorderUIKit[View](https://claude.ai/discussions/4)Model.swift
        │   ├── ReportCard/
        │   │   ├── ReportCard[View](https://claude.ai/discussions/5)Controller.swift
        │   │   └── ReportCardUIKit[View](https://claude.ai/chat/Ubiquitous-Language)Model.swift
        │   └── Identity/
        │       ├── UserIdentity[View](https://claude.ai/chat/BDD-Scenarios)Controller.swift
        │       └── UserIdentityUIKit[View](https://claude.ai/docs/features/video-resume/PRD-v1.0.md)Model.swift
        └── SwiftUI/               ← @Observable · async/await
            ├── Coordinator/
            │   └── ResumeSwiftUICoordinator.swift
            ├── Profile/
            │   ├── ProfileView.swift
            │   └── ProfileSwiftUIViewModel.swift
            ├── Recorder/
            │   ├── RecorderView.swift
            │   └── RecorderSwiftUIViewModel.swift
            ├── ReportCard/
            │   ├── ReportCardView.swift
            │   └── ReportCardSwiftUIViewModel.swift
            └── Identity/
                ├── UserIdentityView.swift
                └── UserIdentitySwiftUIViewModel.swift
```

---

## Adding a new feature

```
Step 1 — Create new Swift package
         Features/Onboarding

Step 2 — Add contract to FeatureContracts
         OnboardingFeatureProviding.swift
         OnboardingSwiftUIFeatureProviding.swift

Step 3 — Conform in the feature package
         OnboardingFeature: OnboardingFeatureProviding
         OnboardingFeature: OnboardingSwiftUIFeatureProviding

Step 4 — Create registration bridge in AppCore
         OnboardingRegister: DependencyRegistering

Step 5 — Add to FeatureRegistry at startup
         FeatureRegistry(registrants: [
             ResumeRegister.self,
             OnboardingRegister.self
         ])
```

**Files changed in existing packages: one line.**

```swift
// AppCore — only this line changes
FeatureRegistry(registrants: [
    ResumeRegister.self,
    OnboardingRegister.self    // ← add here only
])
```

> Adding a new feature never requires modifying
> existing feature packages.
> Only AppCore wiring and FeatureContracts change.
> This is the open/closed principle at package level.

---

## Open items — v2

| Item | Reason deferred |
|---|---|
| `LogEntry` metadata — level · timestamp · subsystem | v1 observability needs are minimal |
| `ConsoleSink` + `CrashSink` | Production logging is a v2 concern |
| `ResumeSwiftUIFeatureProviding` with concrete View type | Shape defined when SwiftUI Resume is built |
| Additional tab bar features | Not in v1 scope |

---

## Related

| Resource | Link |
|---|---|
| Discussion #1 — Project structure + dependency rule | [View][d1] |
| Discussion #2 — PlatformContracts | [View][d2] |
| Discussion #3 — Logging | [View][d3] |
| Discussion #4 — FeatureContracts | [View][d4] |
| Discussion #5 — AppCore | [View][d5] |
| Wiki — Ubiquitous Language | [View][wiki-ub] |
| Wiki — BDD Scenarios | [View][wiki-bdd] |
| PRD v1.0 | [View][prd] |

[d1]: ../../discussions/1
[d2]: ../../discussions/2
[d3]: ../../discussions/3
[d4]: ../../discussions/4
[d5]: ../../discussions/5
[wiki-ub]: ./Ubiquitous-Language
[wiki-bdd]: ./BDD-Scenarios
[prd]: ../docs/features/video-resume/PRD-v1.0.md

---

*MySkillo — internal documentation — confidential*
*Last updated: June 2026*Wiki — Ubiquitous Language | [View][wiki-ub] |
| Wiki — BDD Scenarios | [View][wiki-bdd] |
| PRD v1.0 | [View][prd] |

[d1]: ../../discussions/1
[d2]: ../../discussions/2
[d3]: ../../discussions/3
[d4]: ../../discussions/4
[d5]: ../../discussions/5
[wiki-ub]: ./Ubiquitous-Language
[wiki-bdd]: ./BDD-Scenarios
[prd]: ../docs/features/video-resume/PRD-v1.0.md

---

*MySkillo — internal documentation — confidential*
*Last updated: June 2026*