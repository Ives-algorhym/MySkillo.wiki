## Decision log

### Decided

| # | Decision |
|---|---|
| 1 | Profile media container → Direction A. Camera badge + bottom sheet switcher. Photo never auto-replaced by video. |
| 2 | Empty state → initials avatar (deterministic color hash) + soft "Record your intro" CTA. |
| 3 | Video export → raw `.mov` in v1. Branded composite formally deferred to v2. |
| 4 | ML pipeline → rules-based NLP scorer for v1. Create ML classifier deferred to v2. |
| 5 | Pipeline execution → sequential post-recording. `AVFoundation` during recording only. `Vision` + `Speech` after. |
| 6 | Speech locale → `en-US` hardcoded. UI disclaimer added. Locale picker deferred to v2. |
| 7 | Vision sampling → 2 fps. Reliable gaze score, acceptable latency on iPhone 12. |
| 8 | Keyword list → PM owns content tiers (junior / mid / senior). Engineer owns matching logic. Due Day 2. |

---

### Deferred to v2

| # | Item |
|---|---|
| 1 | Branded video export composite (`AVMutableComposition` + branding overlay) |
| 2 | Core ML NLP classifier (requires labelled training data) |
| 3 | Speech locale picker for non-US English speakers |

---

### Open risks

> [!WARNING]
> Rules-based scorer rewards framework name-dropping over depth. UI must communicate "directional coaching" — not definitive scoring.

> [!WARNING]
> Sequential pipeline latency on iPhone 12 not fully benchmarked. If analysis exceeds 30s, progress UI must communicate wait time explicitly — not just a spinner.

---

### Next steps

| Owner | Action | Due |
|---|---|---|
| PM | Keyword tier list (junior / mid / senior signals) | Day 2 EOD |
| Designer | Revised Figma frames (Direction A + empty state + raw export) | Day 2 morning |
| Engineer Lead | Full pipeline latency benchmark on iPhone 12 + ADR draft | Day 2 EOD |
| Engineer | Keyword matcher scaffold with placeholder list | Day 2 EOD |

---

### Linked issues

- #48 — AVFoundation capture session setup
- #49 — SFSpeechRecognizer pipeline
- #50 — Vision face landmark sampling
- #51 — Rules-based NLP scorer
- #52 — Report card UI
- #53 — Share sheet + thumbnail extraction

---

> [!IMPORTANT]
> Discussion resolved. Day 2 blockers: Figma frames (@Designer) + keyword tier list (@PM) + iPhone 12 benchmark (@Engineer-Lead)