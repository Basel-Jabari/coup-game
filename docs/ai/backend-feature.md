# Add or change a backend feature

Use this guide for a FastAPI endpoint, a room/game message, or a backend use case. Start with the [backend rules](../../backend/AGENTS.md). The backend is still planned; inspect the current files and installed tools before choosing commands or adding dependencies.

## Place the change

1. Find the topic that owns the change, with its existing contracts and tests. Reuse its files instead of adding a second place for the same business rule.
2. Identify the behavior, caller, permissions, inputs, outputs, and important failure cases. Follow the agreed [Coup project context](../project-context.md). Ask only when missing information would lead to a different implementation.
3. Map the required files before editing. Use the table below, and skip the parts the change does not need. A pure game rule does not need an endpoint or a database table.

| Responsibility | Location |
| --- | --- |
| Endpoint | `backend/src/app/views/<topic>.py`, connected in `backend/src/app/urls.py` |
| Request and response models | `backend/src/libcoup/models/<topic>.py` |
| Project logic, permission checks, and queries | `backend/src/libcoup/domain/<topic>.py` |
| Errors that the API can return | `backend/src/libcoup/models/errors.py` |
| Database tables | `backend/src/libcoup/models/tables.py` |
| Pure Coup rules | `backend/src/libcoup/game/` |
| Outside service client | `backend/src/libexternal/<service>.py` |

## Build the behavior

- Agree on the API or message format in `integration/contracts/`. Mark drafts as proposals. Update both sides when a shared format changes.
- Define input and output schemas separately from database models. Put simple constraints in types and field limits. Keep private fields out of public schemas.
- Put business checks in the domain function or the Coup game logic. Check the real caller, room membership, ownership, and legal state changes where the action needs them. Endpoints, live messages, and background work must reach the same rules.
- Keep views small. Connect the router once, give each endpoint a summary and a tag, and raise typed errors from the domain function. Do not put queries or game decisions in views.
- Reuse the domain functions for WebSocket actions. Define what is public, what is visible only to one player, and how stale or repeated messages are handled.
- If data is involved, follow the [data guide](backend-data.md). Keep a complete action atomic so a failed step does not leave half the update saved.
- For an external call, use a dedicated client with typed inputs/outputs, an explicit timeout, and safe error mapping. Retry only when repeating the call is safe. Provide an explicit test replacement through the project's dependency setup.
- Log meaningful actions and failures without passwords, session tokens, or email, app, or backup codes. The match audit is the only log that may contain hidden cards, and it stays locked until the match ends. [Project context](../project-context.md) lists each log, its fields, and who can read it.

## Verify and document

- Add relevant backend tests under `backend/tests/`, in a file named after the topic. Cover the result, denied access, invalid state, and meaningful edge cases. Test a response's fields as well as its status.
- Test the pure Coup game logic with controlled state and randomness. When turns or results can arrive twice or at the same time, check that the behavior remains correct.
- Add or update integration tests when a public API/message or the frontend boundary changes. Use `integration/mocks/` for shared synthetic examples.
- Run the configured checks for the affected area. Backend commands and coverage rules must be added with the runtime; do not claim a test runner or a coverage target already exists.
- Update the relevant project docs and contracts with behavior, file locations, and remaining limits. Prepare the PR using the [PR guide](pull-requests.md).
