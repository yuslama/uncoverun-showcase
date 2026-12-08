# Product decision record

## Discovery and pivot

The original idea was travel pricing for destination races. Research found partner/data access constraints inconsistent with the ten-day solo challenge and insufficient evidence to responsibly estimate prices. I considered nearby accommodation context, then removed it from core scope.

My personal season audit (four completed races, three registered/upcoming and one awaiting registration) showed that each race state implies a different next action. This motivated the hypothesis of local race information + lifecycle + deadline awareness. It is not eight users or proof of market exclusivity.

| Prioritized | Deferred or cut | Why |
| --- | --- | --- |
| Catalog, filters, race details, lifecycle and reminders | Live trip pricing, travel API, ML | Avoid speculative access and missing training data |
| Personal tracking and calendar | Accounts, cloud sync, social and registration | Achievable and coherent individual scope |
| Maps/weather/city filter after core | Widget and Live Activity | Add context where feasible without overloading core workflow |

## Self-use limitation

The published registration deadline and actual remaining slots differ. I observed early closures through self-use and organizer/public information checks. Website monitoring would be fragile and access-sensitive; community reporting requires participation. Both were deferred. The app has no live slot feed.

A prototype heuristic review also flagged mixed English/Indonesian labels/date content; this is not an external usability score or proof of a measured fix.

## Next steps (proposed)

- External runner validation: task completion, reminder comprehension and actual registration behavior.
- Permission-cleared updates, truthful freshness labels and stable catalog IDs.
- Deterministic fixture dates, re-enable disabled tests, rerun clean CI.
- Assess reminder value over a race season and repeat use before pricing/monetization experiments.

Historical TestFlight MVP; no external adoption, revenue, participant success rate or availability guarantee measured.

[← Back to project overview](../README.md)
