### T
> Every term used in code, tests, PRD, and GitHub issues
> must map exactly to the definitions below. No synonyms. No abbreviations.

---

### Core entities

| Term | Definition |
|---|---|
| `Take` | A single recording attempt. Has a duration, a local file URL, a status, and optionally a `CoachingReport`. Immutable once analysis is complete. |
| `VideoResume` | The user's designated active `Take` shown on their profile card. A user has zero or one `VideoResume` at any time. Promoted from a `Take` explicitly by the user. |
| `CoachingReport` | The complete analysis result produced from a single `Take`. Composed of multiple `DimensionScore`s and a list of `Suggestion`s. Belongs to exactly one `Take`. |
| `RecordingSession` | The live capture context. Exists only while recording is happening. Not persisted — ephemeral. Produces a `Take` when stopped. |

---

### Value objects

| Term | Definition |
|---|---|
| `InterviewScore` | A bounded integer 0–100. Cannot be negative. Cannot exceed 100. Never a raw `Int`. |
| `DimensionScore` | A named `InterviewScore`. Name is a `DimensionType` enum — never a `String`. |
| `DimensionType` | `technicalDepth` · `eyeContact` · `pacing` · `structure` · `fillerWords` |
| `FillerWordCount` | A non-negative integer. Cannot be negative. Never a raw `Int`. |
| `WordsPerMinute` | A positive integer. Ideal range 130–160 is a domain rule, not a UI rule. |
| `Suggestion` | A plain-language coaching instruction derived from the lowest scoring `DimensionType`. Maximum 3 per `CoachingReport`. |
| `TakeDuration` | A time interval bounded 0–90 seconds. Cannot exceed 90 seconds — enforced by type, not by caller. |
| `VerifiedLocation` | — a value object produced only after MKLocalSearch confirms
    the typed string maps to a real place
  — cannot be constructed from an unverified string
  — has displayName (String) and coordinate (CLLocationCoordinate2D). |
    
---

### Domain events

| Event | Meaning |
|---|---|
| `RecordingStarted` | User began a `Take` |
| `RecordingCompleted` | User stopped recording — `Take` file saved |
| `AnalysisStarted` | `CoachingReport` pipeline began |
| `AnalysisCompleted` | `CoachingReport` is ready |
| `TakePromoted` | A `Take` became the active `VideoResume` |

---

### Domain actions → use cases

| Action | Meaning |
|---|---|
| `StartRecording` | Begins a `RecordingSession` |
| `StopRecording` | Ends `RecordingSession`, produces a `Take` |
| `AnalyzeTake` | Runs pipeline, produces a `CoachingReport` |
| `PromoteTake` | Sets a `Take` as the active `VideoResume` |
| `DiscardTake` | Deletes a `Take` and its file |

---

### Forbidden synonyms

| Never say | Always say |
|---|---|
| `video` | `Take` (when referring to a recording attempt) |
| `result` | `CoachingReport` |
| `score` | `InterviewScore` or `DimensionScore` — never raw `Int` |
| `analyze` | `AnalyzeTake` (the use case) |
| `publish` | `PromoteTake` |
| `recording` | `RecordingSession` (when live) or `Take` (when saved) |
| `feedback` | `Suggestion` |

---

> **Rule:** if a term is not in this table, it does not exist in the domain layer.
> Propose new terms via a PR comment before using them in code.