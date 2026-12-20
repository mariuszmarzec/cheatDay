# CheatDay documentation

CheatDay is a diet and weight-progress application with a gamified reward model.
The client uses Android UI patterns and a Store/intent-based MVI approach; the
backend API is maintained separately in [fiteo](https://github.com/mariuszmarzec/fiteo).

## Start here

- [Repository README](../README.md) — setup, build variants, architecture and test overview.
- [Testing scenarios](../TESTING_SCENARIOS.md) — documented test scenarios.
- [Architecture diagram](../images/architecture.png) — visual overview embedded by the README.
- [QuickMVI](https://github.com/mariuszmarzec/QuickMVI) — the state-management implementation used by this project.
- [Backend implementation](https://github.com/mariuszmarzec/fiteo) — API source and generated API documentation.

## Development notes

Use the setup instructions in the root README as the source of truth for
`local.properties` and build variants. Keep local secrets and signing material
outside version control. When a client flow or API expectation changes, check
both this repository and the backend contract.

## Documentation maintenance

Update the README when setup, build variants, or user-facing behavior changes.
Update testing scenarios when expected application behavior changes. Update
this index when documentation pages are added, moved, or removed.
