# Video Resume + Core ML Interview Coach

**Product Requirements Document**
MySkillo · iOS App · Feature v1.0

---

| Field | Detail |
|---|---|
| Status | In Discovery |
| Version | PRD v1.0 |
| Date | June 1, 2026 |
| Target release | 6-day MVP (July 14 demo) |
| Platform | iOS 17+ · iPhone only |
| Author | PM |
| Reviewers | Designer, Engineer Lead, Engineer |

---

## 1. Problem

iOS engineers at the mid-to-senior level consistently underperform on the "Tell me about yourself" interview question — not from lack of experience, but from lack of structured, iOS-specific practice.

> **User research signal (n=62, beta cohort)**
> - 78% feel underprepared for behavioral questions vs. technical ones
> - 64% have never recorded themselves answering this question
> - 91% would use an AI coach if feedback was iOS-specific
> - Average answer length in beta: **2m 14s** (target: 75–90s)

---

## 2. Goal

Transform the static MySkillo profile card into an intelligent, coached video resume experience exclusively for iOS engineers. All ML inference on-device. No data leaves the device by default.

---

## 3. What we're building (MVP scope)

### Profile media container
- Circular container supporting static photo and recorded video thumbnail
- Video state: silent autoplay loop; tap to play with audio
- Camera badge indicator distinguishing photo vs. video state
- User explicitly designates primary media — photo is never auto-replaced by video

### Video recorder
- Front camera, portrait orientation, locked
- Prompted question: *"Tell me about yourself — as an iOS Engineer"*
- Enforced 60–90 second constraint with visual countdown ring
- Live face-framing oval guide overlay
- Multi-take: record → preview → re-record or accept
- Background blur toggle (A12+ devices via `AVCaptureSession` depth data)
- Full reduced motion support via `UIAccessibility.isReduceMotionEnabled`

### Core ML coaching engine (post-recording, on-device)
- Speech-to-text via `SFSpeechRecognizer` (on-device)
- NLP classifier: technical vocab density, STAR-P structure, filler words, confidence language
- Vision framework: eye contact, expression stability, head movement
- Pacing: WPM, pause patterns, volume consistency
- iOS-specific scoring: frameworks mentioned, architecture patterns, impact language

### Coach report card
- Overall interview readiness score (0–100)
- Dimension breakdown with progress bars
- Top 3 actionable suggestions in recruiter voice
- Take history with score progression chart

---

## 4. Out of scope (v1)

- Cloud-based ML or server-side inference
- Live interview simulation or real-time feedback during recording
- Any user persona other than iOS engineers
- Android, iPad, or web
- Branded video export composite (raw export only in v1)
- Social sharing or public profile links

---

## 5. Success metrics / KPIs

| Metric | Target | Measurement |
|---|---|---|
| Takes per session | ≥ 3 takes | Session analytics event |
| Score improvement (take 1 → 3) | ≥ 15 points | Core ML score delta |
| Answer length hit rate | 75–90s sweet spot | AVFoundation duration |
| Video profile completion | ≥ 40% of active users | Profile state analytics |
| Export / share conversion | ≥ 15% of completers | Share sheet event |

---

## 6. Timeline (6-day MVP)

| Day | Milestone | Owner |
|---|---|---|
| Day 1 | Design explorations + technical spike (AVFoundation + Core ML feasibility) | Designer + Eng |
| Day 2 | Design sign-off + ADR merged | Designer + Eng Lead |
| Days 3–4 | Core recording flow built and internally testable | Engineering |
| Day 5 | Core ML pipeline integrated + report card UI complete | Engineering |
| Day 6 | QA, polish, TestFlight build for demo | All |

---

## 7. Technical constraints

- iOS 17+ minimum deployment target
- All Core ML inference on-device — privacy non-negotiable
- `AVFoundation` + `Vision` + `SFSpeechRecognizer` must run within acceptable memory budget on iPhone 12 (oldest supported device TBD by spike)
- App binary size impact of Core ML model must be assessed before committing to in-house training vs. pre-trained base model
- Must pass WCAG AA accessibility standards including full VoiceOver and Dynamic Type support
- `NSCameraUsageDescription` and `NSMicrophoneUsageDescription` must include privacy-forward, specific copy

---

## 8. Open questions

| # | Question | Owner | Due |
|---|---|---|---|
| Q1 | Empty state: default avatar with initials or record prompt? | PM + Designer | Day 1 |
| Q2 | Video export: raw file or branded composite card? | PM + Eng Lead | Day 1 |
| Q3 | Core ML NLP classifier: Create ML in-house vs. pre-trained base model? | Eng Lead + Engineer | Day 1 spike |
| Q4 | Memory footprint risk running AVFoundation + Vision + Speech simultaneously on iPhone 12? | Eng Lead | Day 1 spike |
| Q5 | Privacy/legal review required before build starts? | PM | Day 1 |
| Q6 | `SFSpeechRecognizer` accuracy for non-native English speakers — fallback plan? | Engineer | Day 2 |

---

## 9. Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Core ML model not accurate enough in timeline | Medium | High | Rules-based fallback for v1 if model quality is insufficient |
| App Store Review rejection for recording feature | Low | High | Review guidelines audit before build starts; privacy-forward copy |
| Memory pressure on older devices | Medium | Medium | Spike on iPhone 12 Day 1; define min spec before committing |
| `SFSpeechRecognizer` accuracy variance | Medium | Medium | Document known limitations; flag in UX as "best effort" |

---

## 10. Sign-off

| Role | Status | Date |
|---|---|---|
| PM | ✅ Approved | June 1, 2026 |
| Designer | ⏳ Pending review | — |
| Engineer Lead | ⏳ Pending review | — |
| Engineer | ⏳ Pending review | — |

---

*This document is confidential and intended for internal use only. MySkillo © 2026.*
