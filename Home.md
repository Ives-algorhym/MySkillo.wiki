ADR 001: Dependency Injection and Composition Root

Status

Accepted

Context

The MySkills iOS project contains two application targets:
	•	MySkillsUIKitApp
	•	MySkillsSwiftUIApp

Both applications share the same domain logic, platform services, and feature modules.
The project aims to simulate a production-scale architecture with:
	•	Modular features (Swift Package Manager)
	•	Clean Architecture boundaries
	•	Testable and maintainable code
	•	The ability to scale as if multiple developers will contribute

To support this structure, the application requires a dependency management strategy that:
	•	Centralizes dependency creation
	•	Allows feature modules to register their own dependencies
	•	Keeps application targets thin
	•	Supports mocking and testing
	•	Works across both UIKit and SwiftUI entry points

Third-party dependency injection frameworks were considered but rejected because the project aims to demonstrate architectural understanding using native Swift constructs.

⸻

Decision

The project will implement a lightweight Dependency Injection container with a Composition Root.

Key components:

AppContainer

A minimal dependency container responsible for:
	•	Registering dependency factories
	•	Resolving dependencies
	•	Supporting overrides for testing

Example responsibilities:
register(Type.self, factory:)
resolve(Type.self) throws

⸻

Dependency Registration Protocol

Feature modules can self-register dependencies using a protocol:
protocol DependencyRegistering {
    static func register(in container: AppContainer)
}

Each feature module implements this to register its own services.

⸻

Feature Registration Pattern

A centralized registry invokes all module registrations:
FeatureRegistry.registerAll(in: container)

This allows:
	•	Feature modules to remain independent
	•	The app target to avoid knowing internal feature dependencies

Features typically register:
	•	repositories
	•	use cases
	•	UI builders

⸻

AppEnvironment

An environment object provides configuration such as:
	•	API base URL
	•	logging level
	•	analytics configuration
	•	build configuration (production / staging / testing)

The environment is created during app startup and passed to the container.

⸻

Composition Root

The CompositionRoot is responsible for assembling the entire application.

Responsibilities:
	1.	Create AppEnvironment
	2.	Create AppContainer
	3.	Register core platform dependencies
	4.	Register feature modules
	5.	Produce the root UI

Two entry points are exposed:
makeUIKitRoot() -> UIViewController
makeSwiftUIRoot() -> some View

This allows both app targets to share the same dependency graph while differing only in UI composition.

⸻

Consequences

Benefits
	•	Shared dependency graph across UIKit and SwiftUI apps
	•	Feature modules remain independent and self-contained
	•	Application targets remain thin
	•	Dependencies are easily replaceable in tests
	•	No third-party frameworks required

Trade-offs
	•	Runtime errors can occur if dependencies are not registered
	•	Developers must avoid resolving dependencies deep inside the app to prevent a Service Locator anti-pattern
	•	Requires discipline to keep dependency resolution inside the Composition Root or feature builders

⸻

Alternatives Considered

Manual Dependency Injection

Passing dependencies through initializers without a container.

Pros
	•	Maximum compile-time safety
	•	Explicit dependencies

Cons
	•	Becomes verbose in modular systems
	•	Harder to assemble large dependency graphs

⸻

Third-party DI frameworks (Swinject, Resolver, Needle)

Pros
	•	Mature implementations
	•	Additional features (scopes, graphs)

Cons
	•	Adds unnecessary complexity for a portfolio project
	•	Reduces demonstration of architectural fundamentals

⸻

Implementation Strategy

Development will follow Test-Driven Development (TDD):
	1.	Implement AppContainer with register/resolve behavior
	2.	Add dependency registration protocol
	3.	Implement feature registration
	4.	Introduce AppEnvironment
	5.	Implement CompositionRoot for both app targets

Each step is validated through unit tests using Swift Testing.
