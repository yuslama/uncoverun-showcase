# uncoverun architecture

![System architecture](../assets/diagrams/architecture.svg)

## Local-first data flow

- **Reference layer:** Bundled race catalog JSON and separate detail data are read-only; stable race identifiers join the records. No live feed refreshes availability. Reviewed dev has 155 unique race IDs.
- **UI:** Native SwiftUI navigation and view models for Uncover, My Races and Search; filtering, countdown and sorting derive from state and dates.
- **User state:** SwiftData holds tracked race IDs, lifecycle and optional finish times. The collection joins this to the catalog. IDs must survive updates; unmatched IDs can be omitted from display.
- **Reminder planning:** Pure planner accepts race, lifecycle, injected time and calendar, computing future events for UserNotifications. Tap routing opens the race detail by ID. Authorization and OS behavior govern actual delivery.
- **Native integrations:** EventKit presents a system calendar editor for user-confirmed saves. MapKit/Maps handoff opens venue information. CoreLocation performs one-shot city matching, not radius ranking. WeatherKit depends on coordinates, forecast window and configuration.

~~~mermaid
stateDiagram-v2
    [*] --> Wishlist: Save race
    Wishlist --> Registered: Mark registered
    Registered --> Completed: Race date passes (effective display)
    Registered --> Wishlist: Change tracking state
    Completed --> Completed: Add optional finish time
    Wishlist --> [*]: Remove tracking
~~~

Completion is an effective UI state, not verified race participation. Registration deadlines are not live organizer inventory.

| State | Reminder plan |
| --- | --- |
| Wishlist, registration open or upcoming | Future registration opening and 7/3/1-day closing reminders |
| Registered, or wishlist after registration closes | Future 7/3/1-day race-day reminders |
| Completed | None |

## Tests and debt

Swift Testing suites cover catalog decoding/unique IDs, lifecycle buckets and sorting, state transitions, persistence across recreated containers, countdown/reminder planning, filters, calendars and permission behavior. A historical PR reported 183 passing tests. Later two hard-coded-date cases were disabled when the dates expired. Inject relative/deterministic time and re-enable before asserting a new full-test count. No fresh run was performed.

No accounts, backend, cloud sync, live inventory, booking, trip pricing, trained ML or registration automation. Widget deferred; Live Activity cut. Catalog permissions and freshness remain open.

[← Back to project overview](../README.md)
