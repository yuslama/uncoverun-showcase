# My role in uncoverun

Individual ten-day challenge. I was product owner, researcher, requirement author and solo AI-assisted developer. All ten observed PRs were authored by my account and merged into dev.

| Area | My contribution | Boundary |
| --- | --- | --- |
| Discovery | Investigated trip-cost feasibility, audited my own season and explored alternative approaches | Personal and secondary research, not external participant validation |
| Product definition | Wrote requirements and pivoted toward race lifecycle, catalog, reminders and local-first data | Pricing/ML, widget and Live Activity not shipped |
| Development | UI, data models, persistence, search/filters, reminders, calendar and map/weather/location integration | AI-assisted implementation; third-party data and frameworks not my invention |
| Verification | User story → assertions, catalog/lifecycle/persistence/reminder suites and targeted accessibility | Historical test claims only; two disabled date-sensitive cases |
| Delivery | Catalog/detail integration, location and map handoff, historical TestFlight preparation | No current public invite or build verification |

Selected PR history: integrated the 149-record milestone, expanded organizer contact/actions, restored map preview and venue handoff, added GPS-based city filter and recent locations, added accessibility improvements, temporarily disabled expired fixtures, then changed the Maps handoff to a venue POI rather than initiating turn-by-turn routing.

## AI-assisted workflow

I wrote and revised the specification and used coding assistants for implementation, debugging and learning. I mapped user stories to expected state behavior. My reflection acknowledged earlier overdependence on generated code; I am learning to reason about implementations and explain each dependency, constraint and failure path. I own the decisions and repository changes, not a claim that every line was manual or that I independently mastered the entire stack.

[← Back to project overview](../README.md)
