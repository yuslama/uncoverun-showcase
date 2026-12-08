# Requirements example | Local race lifecycle

Public reconstruction of my revised solo MVP scope and user-story-to-assertion approach.

**User problem:** A recreational runner discovers events across multiple sources and needs a personal record of intent and registration deadlines.

**Core scope:** Curated bundled race data, tracking state, calendar, date-based reminders and filtering. No live pricing, booking, account, cloud sync or guaranteed availability.

| Given | When | Then | Verification |
| --- | --- | --- | --- |
| Race exists in bundled catalog | User saves it | A tracked record references stable race ID and appears in Wishlist | State + persistence |
| User has marked an upcoming race Registered | Lifecycle collection renders | It appears in Registered, ordered by race date | Pure grouping/sort |
| Stored race is registered and race date has passed | Collection computes effective state | It appears Completed; optional finish time persists separately | Injected-date state test |
| Wishlist and future close/open dates exist | Reminder plan is generated | Future opening/closing reminder events are computed; past events excluded | Pure planner |
| User disables reminders or permission unavailable | Scheduler is invoked | No unsupported delivery claim; permission state handled | Scheduler/permission scenario |

**Proposed measures:** external runners' ability to discover/save/track a race and understand reminder/availability semantics; subsequent actual registration actions, data freshness and false reminders before investing in a live feed. Two historical date-dependent tests were disabled: fix time injection before current test-count claims.

[← Back to project overview](../README.md)
