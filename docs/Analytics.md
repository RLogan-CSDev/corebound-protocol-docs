# [Game Title] — Analytics Plan

> **Last Updated:** YYYY-MM-DD | **Owner:** [Your Name]
> **Status:** Planned / Instrumented / Live

*This document defines **what questions you want answered**, **what data you collect to answer them**, and **how you handle that data responsibly**. It connects playtest and player data to design decisions in [GDD.md](GDD.md) and tuning work in [BALANCING.md](BALANCING.md). Technical implementation details belong in [TECH_DESIGN.md](TECH_DESIGN.md).*

---

## Table of Contents

1. [Purpose & Principles](#1-purpose--principles)
2. [Key Questions](#2-key-questions)
3. [Data Sources](#3-data-sources)
4. [Metrics Framework](#4-metrics-framework)
5. [Event Tracking Plan](#5-event-tracking-plan)
6. [Funnels & Retention](#6-funnels--retention)
7. [Telemetry Architecture](#7-telemetry-architecture)
8. [Privacy, Consent & Compliance](#8-privacy-consent--compliance)
9. [Data Quality & Validation](#9-data-quality--validation)
10. [Playtest Data Collection](#10-playtest-data-collection)
11. [Dashboards & Reports](#11-dashboards--reports)
12. [Analysis Log](#12-analysis-log)
13. [Experiments / A-B Tests](#13-experiments--a-b-tests)
14. [Decisions Driven by Data](#14-decisions-driven-by-data)
15. [Revision History](#15-revision-history)

---

## 1. Purpose & Principles

- **Purpose:** [e.g., Find where players get stuck, quit, or find the game too easy/hard]
- **Principles:**
  1. Only collect data tied to a question in Section 2.
  2. Collect the minimum data needed; avoid personal data entirely where possible.
  3. Be transparent with players about what is collected and why.
  4. Analytics must never degrade performance or break gameplay.
  5. Telemetry is optional or anonymous by design (state your choice in Section 8).

---

## 2. Key Questions

*Every metric and event should trace back to one of these.*

| ID | Question | Why It Matters | Metrics That Answer It | Decision It Informs |
|----|----------|----------------|------------------------|---------------------|
| Q1 | Where do new players quit? | Onboarding quality | Tutorial completion rate, time-to-first-quit | Tutorial redesign |
| Q2 | Is difficulty appropriate? | Frustration vs. boredom | Death/fail rate per area | Balance changes |
| Q3 | Are features being used? | Cut or invest decisions | Feature usage rate | Roadmap priority |
| Q4 | | | | |

---

## 3. Data Sources

| Source | What It Gives You | Access | Notes |
|--------|-------------------|--------|-------|
| In-game telemetry (own) | Gameplay events | [Self-hosted / third-party] | |
| Steamworks sales & wishlist reports | Wishlists, sales, regional data | Steamworks dashboard | |
| Steam store page stats | Visits, conversion | Steamworks | |
| Steam reviews | Qualitative feedback, sentiment | Steam | |
| Playtest surveys | Structured feedback | [Form tool] | |
| Crash / error reports | Stability | [ ] | |
| Community channels | Feedback, bug reports | [Discord etc.] | |

---

## 4. Metrics Framework

### 4.1 Business / Marketing Metrics
| Metric | Definition | Source | Target | Review Cadence |
|--------|------------|--------|--------|----------------|
| Wishlists | Total wishlists | Steamworks | | Weekly |
| Wishlist conversion | Purchases ÷ wishlists | Steamworks | | Post-launch |
| Units sold / revenue | | Steamworks | | |
| Refund rate | Refunds ÷ units | Steamworks | | |
| Review score | % positive | Steam | | |

### 4.2 Engagement Metrics
| Metric | Definition | Source | Target |
|--------|------------|--------|--------|
| Average session length | | Telemetry | |
| Sessions per player | | Telemetry | |
| Median total playtime | | Steam / telemetry | |
| Completion rate | Players who finish ÷ players who start | Telemetry | |
| Day-1 / Day-7 return rate | | Telemetry | |

### 4.3 Gameplay / Design Metrics
| Metric | Definition | Source | Healthy Range | Linked Balance Item |
|--------|------------|--------|---------------|---------------------|
| Fail rate per level | Deaths ÷ attempts | Telemetry | | BALANCING §X |
| Time to complete level | | Telemetry | | |
| Resource earn/spend ratio | | Telemetry | | |
| Option/ability pick rate | | Telemetry | | |

### 4.4 Technical Metrics
| Metric | Definition | Source | Target |
|--------|------------|--------|--------|
| Crash rate | Crashes per 100 sessions | Crash reports | |
| Average / 1% low FPS | | Telemetry | |
| Load time | | Telemetry | |
| Hardware distribution | | Telemetry / Steam survey | |

---

## 5. Event Tracking Plan

*This is the contract between design and code. Define each event before implementing it.*

### 5.1 Naming Conventions
- **Format:** `snake_case`, verb_noun (e.g., `level_completed`)
- **Required properties on every event:** `event_name`, `timestamp_utc`, `session_id`, `build_version`, `anonymous_player_id`
- **Types:** string / int / float / bool / enum (list values)

### 5.2 Event Catalog
| Event | Trigger | Properties | Answers Question | Frequency Estimate | Status |
|-------|---------|------------|------------------|--------------------|--------|
| `session_started` | Game launched | platform, os, gpu_class, locale | Q3 | 1 per session | Planned |
| `session_ended` | Game exited | duration_sec, exit_reason | Q1 | 1 per session | Planned |
| `tutorial_step_completed` | Step finished | step_id, time_sec | Q1 | Low | Planned |
| `level_started` | Level begins | level_id, attempt_number | Q2 | Medium | Planned |
| `level_failed` | Player fails | level_id, cause, time_sec | Q2 | Medium | Planned |
| `level_completed` | Level cleared | level_id, time_sec, attempts | Q2 | Medium | Planned |
| `setting_changed` | Option changed | setting_id, old, new | Q3 | Low | Planned |

### 5.3 Event Versioning
[How you handle changing an event's properties over time, e.g., add a `schema_version` property and keep a changelog.]

---

## 6. Funnels & Retention

### 6.1 Onboarding Funnel
| Step | Event | Players | % of Previous | Drop-off Notes |
|------|-------|---------|---------------|----------------|
| 1 | Game launched | | | |
| 2 | Tutorial started | | | |
| 3 | Tutorial completed | | | |
| 4 | First level completed | | | |

### 6.2 Progression Funnel
[Per level or milestone: reached, completed, abandoned]

### 6.3 Retention Cohorts
| Cohort (first-play week) | Players | D1 | D7 | D30 |
|--------------------------|---------|----|----|-----|
| | | | | |

---

## 7. Telemetry Architecture

*High-level only.*

- **Collection Approach:** [Local log files for playtests / third-party SDK / self-hosted endpoint / none until post-launch]
- **Transport:** [Batching, retry, offline queue]
- **Storage:** [Database / spreadsheet / data warehouse]
- **Processing:** [Scripts, notebooks, SQL queries]
- **Performance Budget:** [e.g., <1% CPU, <50 KB per session, never blocks the main thread]
- **Failure Behavior:** [Silent drop; never crash or hitch the game]
- **Toggles:** [Opt-in/opt-out setting, debug flag for local-only logging]

---

## 8. Privacy, Consent & Compliance

- **Collection Model:** [None / Anonymous / Pseudonymous]
- **Personal Data Collected:** [Ideally "None"; list anything otherwise]
- **Player ID Approach:** [Randomly generated ID, not tied to Steam ID or hardware]
- **Consent:** [Opt-in prompt / opt-out toggle / disclosure on first launch]
- **Disclosure:** [Privacy policy location; Steam store page mention]
- **Retention Period:** [How long raw data is kept]
- **Regulations Considered:** [GDPR, CCPA, COPPA/age considerations]
- **Data Deletion Process:** [How a player could request deletion]
- **Security:** [Transport encryption, access control to stored data]

*Note: Have the privacy policy and consent approach reviewed by a qualified professional before enabling live telemetry for paying customers.*

---

## 9. Data Quality & Validation

- **Schema Validation:** [Reject malformed events]
- **Debug Verification:** [In-game overlay or log showing events as they fire]
- **Test Checklist Before Each Release:**
  - [ ] All planned events fire exactly once when expected
  - [ ] Property values are in expected ranges
  - [ ] Build version is stamped correctly
  - [ ] Telemetry off/opt-out actually stops collection
- **Known Data Gaps / Biases:** [e.g., Only opt-in players are measured; playtesters differ from the general audience]

---

## 10. Playtest Data Collection

### 10.1 Playtest Plan Template
| Field | Value |
|-------|-------|
| Playtest ID | PT-001 |
| Date | YYYY-MM-DD |
| Build | |
| Number of testers | |
| Tester profile | |
| Focus questions | (link to Section 2) |
| Method | Observed / Remote / Unobserved build |

### 10.2 Survey Template
- On a scale of 1–5, how clear was [tutorial/goal]?
- On a scale of 1–5, how fair was the difficulty?
- What was the most frustrating moment?
- What was the most enjoyable moment?
- Would you play again / recommend it? Why?
- Open comments:

### 10.3 Observation Notes Template
| Time | Player Action | Reaction / Confusion | Severity | Follow-up |
|------|---------------|----------------------|----------|-----------|
| | | | | |

---

## 11. Dashboards & Reports

| Dashboard / Report | Audience | Tool | Contents | Refresh |
|--------------------|----------|------|----------|---------|
| Health overview | Me | [Spreadsheet / Grafana / notebook] | Crash rate, FPS, sessions | Daily post-launch |
| Progression funnel | Me | | Funnel from §6 | Weekly |
| Balance report | Me | | Fail rates, economy, pick rates | Per build |

*Place sample screenshots or exports in `docs/analytics/`.*

---

## 12. Analysis Log

*One entry per analysis. This shows the full loop from question to decision.*

### AN-001: [Title]
- **Date:** YYYY-MM-DD
- **Question (§2 ID):** 
- **Data Used:** [sources, date range, sample size]
- **Method:** [query, calculation, visualization]
- **Findings:** 
- **Confidence / Caveats:** [sample size, bias]
- **Action Taken:** [link to BALANCING.md entry, ROADMAP item, or GDD change]

---

## 13. Experiments / A-B Tests

### EXP-001: [Title]
- **Hypothesis:** If we [change], then [metric] will [improve] because [reason].
- **Variants:** A (control): / B (change):
- **Primary Metric:** 
- **Guardrail Metrics:** [things that must not get worse]
- **Sample Size Needed:** 
- **Duration:** 
- **Result:** 
- **Decision:** Ship / Reject / Iterate

---

## 14. Decisions Driven by Data

| Date | Data Insight | Decision | Doc Updated | Result After Change |
|------|--------------|----------|-------------|---------------------|
| | | | | |

---

## 15. Revision History

| Date | Change | Reason |
|------|--------|--------|
| YYYY-MM-DD | Initial analytics plan | |
