# uncoverun

**Discover Indonesian road races, commit before registration closes, and track your running season.**

uncoverun is a native iOS race calendar and personal lifecycle tracker for recreational runners in Indonesia. I was the sole product owner and AI-assisted iOS builder during a ten-day individual Apple Developer Academy challenge.

**Solo project · Product discovery + native iOS engineering · Historical TestFlight MVP**

No public TestFlight invite or permission-cleared current screenshot is available for this showcase. The diagram is a technical illustration, not an app screen.

![uncoverun high-level system architecture](assets/diagrams/architecture.svg)

## From trip planner to race tracker

As a recreational runner, I initially explored travel and accommodation cost estimates for destination races. Data-access and integration constraints exceeded the ten-day scope; I also realized my own problem was remembering which races I wanted to enter and when I needed to act. My season audit covered eight personal race situations, not eight users.

I dropped live pricing and trip planning in favor of a curated race catalog, a three-state lifecycle and local registration reminders. That allowed a native MVP without a backend or unauthorized live data dependency.

## What I built

- Browse and search bundled races, with location/date/category filters and registration countdowns.
- Track Wishlist → Registered → Completed, with optional finish-time entry.
- Save calendar events through the system editor and schedule local reminders when authorized.
- View detail, maps and weather context where available; use GPS-based nearby city filtering.

The app does not register users, verify their participation or monitor remaining race slots.

## My contribution

I owned the research, scope pivot, product requirements, state design, implementation, tests and TestFlight preparation. All ten observed PRs were authored by my account and merged into dev. I used coding assistants extensively to build and learn, translating user stories into checkable behavior rather than claiming unaided authorship.

**Swift · SwiftUI · SwiftData · Swift Testing · UserNotifications · EventKit · MapKit · CoreLocation · WeatherKit**

[Architecture and state logic](docs/architecture.md) · [My contribution and verification](docs/contributions.md)

## Delivery and learning

- Original MVP milestone: **149 race records**. Reviewed dev: **155 unique race IDs**. Neither count proves current availability or the exact shipped build.
- A historical PR and presentation reported **183 passing tests** at one milestone. Two fixed-date fixture tests were subsequently disabled; this is not a current passing-test count. A previous audit observed a successful Xcode Cloud status for the exact dev commit, not fresh test execution.
- Own-use testing exposed the gap between a published registration deadline and actual slot availability. Races may sell out early. I deferred fragile monitoring/crowdsourcing rather than promise current availability.

| Decision | Rationale and trade-off |
| --- | --- |
| Bundled stable-ID catalog | Fast browsing without a backend; requires permission-cleared, timely updates. |
| SwiftData for mutable tracking only | Keeps user state separate from reference data; IDs must remain stable. |
| Time-injected reminder planner | Deterministic scheduling tests; OS permission and stale data still affect usefulness. |
| Native system integrations | Calendar, map, GPS and weather extend context without building each service; subject to permission, entitlement and forecast constraints. |

[Discovery, scope decisions and next steps](docs/product-decisions.md)

[Requirements and acceptance checks](docs/requirements.md)

**About this repository:** Documentation-only showcase of a private solo project. Source, race data and third-party posters are not included. No clone/build instructions apply here.
