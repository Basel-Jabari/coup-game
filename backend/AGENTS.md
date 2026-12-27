# Backend rules

These rules apply to `backend/` and extend the [repository rules](../AGENTS.md). Read the relevant [feature guide](../docs/ai/backend-feature.md) or [data guide](../docs/ai/backend-data.md) for task steps.

Follow the agreed Coup-only scope and security policies in [project context](../docs/project-context.md). Two-step verification uses an authenticator app. Email flows use codes entered on the website. Real-money purchases and payment processing are outside the scope.

## File organization

Use one FastAPI application. `app/` receives requests, `libcoup/` holds the project logic, and the other two folders help them. This is the target layout, not a request to create empty files:

```text
backend/
  src/
    app/
      web.py          # Creates the FastAPI app and maps errors to safe responses.
      urls.py         # Connects all the routers.
      dependencies.py # Shared request checks, such as the current player.
      views/          # Endpoints, one file for each topic, such as auth.py.
    libcoup/
      domain/         # Project logic, one file for each topic, such as auth.py.
      game/           # Pure Coup rules, without the web or the database.
      models/
        tables.py     # Database tables.
        errors.py     # Errors that the API can return.
        auth.py       # Request and response models, one file for each topic.
    libutil/          # Shared helpers, one file for each job, such as settings.py.
    libexternal/      # Clients for outside services, such as email.
  migrations/         # Database changes, once a migration tool is set up.
  tests/              # One file for each topic, such as test_auth.py.
```

Use the same topic name in `views/`, `domain/`, `models/`, and `tests/`, so related files are easy to find.

Keep files small enough to read in one sitting. When a file passes about 300 lines, look for a clear way to split it. Add only the files a working change needs. Do not create a general `utils.py` file; name each helper file after its job. Keep `__init__.py` files light, without starting services or making network calls.

## What each part does

A request goes through these parts in order: view, domain function, database, response.

- **Views** take a request model, call one domain function, and return its response model. They have no queries, business rules, or permission checks.
- **Domain functions** do the work: permissions, ownership, business rules, and database queries. Write each action as one function with a clear name, such as `register_player`. They return a response model, never a database row. Sign-in functions also return the new session token. The view puts it only in the Secure, HttpOnly, SameSite cookie, never in the JSON.
- **Request and response models** describe what enters and leaves the API. Keep them separate from the tables, so a private field, such as a password hash, never reaches a response.
- **Game code** knows only the Coup rules. Pass it the state and the player's action. Tests may control the time and the card order, but the real game always shuffles with the Fisher–Yates method and `secrets.randbelow`.
- **External clients** handle the requests, timeouts, and errors of one outside service. Business rules stay in `domain/`.

Imports go in one direction. `app/` may use every other folder. `libcoup/` may use `libutil/` and `libexternal/`, but never `app/`. `libcoup/game/` uses only the Python standard library. `libutil/` and `libexternal/` never use `app/` or `libcoup/`. If two topics need each other, call the other topic's domain function instead of changing its tables.

## API and business rules

Use type hints on every Python function. Use `snake_case` in Python and `camelCase` in JSON. One shared base model does this change; when sending live messages, turn it on with `by_alias=True`. Give HTTP endpoints clear request/response models, status codes, summaries, and tags. Use Pydantic types and field limits for input shape. Put permissions, room membership, turn order, and other business checks in `domain/` or `game/`. Avoid checking the same field shape again after it was already validated.

Get the current player from a validated server session. For live messages, check the session and any ban again for each message, not only when the connection opens. If a session expires during a match, it still works for that match only. Apply the same permissions and game rules to HTTP and WebSocket actions. Domain functions raise the errors from `models/errors.py`, and `web.py` turns them into safe responses. Do not catch errors in every view. FastAPI's normal validation error repeats what the user typed, so `web.py` must remove those values; they could be a password or a code.

These handlers do not work for errors inside a WebSocket connection. There, one shared message handler catches the error and sends a safe reply. What happens next depends on the problem:

- **Refused action or unexpected error:** keep the connection open, so one wrong move does not remove the player from the match.
- **Session that has ended:** close the connection, for example after a sign-out, a ban, or a session that expired outside a match. Do this right away, not at the next message. Otherwise a connection that only listens would still get live updates. If the session expired during a match, close the connection when that match ends.

Do not run blocking code directly inside `async def`, because it stops every other match while it runs. Use `await` with async clients, or move blocking work, such as Argon2id hashing, to a worker thread.

The server owns game results, prices, inventory, balances, and rewards. Return only the game information the current player may see. A full internal game state must never become a public response by default.

Store passwords only as Argon2id hashes. Protect requests that change data against CSRF, and check the origin of every WebSocket connection. Limit requests, messages, connections, and message size.

A match audit records every event with the current cards, including hidden ones. Keep it locked until the match ends, even for administrators, and record each time one is opened. Keep hidden cards out of the match history and the technical log. Record successful and failed sign-ins, but never passwords, session tokens, or email, app, or backup codes. The fields, limits, and match-ending rules are in [project context](../docs/project-context.md).

## Code style

Black formats all Python code, so every file looks the same. Add these settings to `backend/pyproject.toml` together with the first backend code, and pin one Black version:

```toml
[tool.black]
line-length = 120
target-version = ["py313"]
skip-string-normalization = true
skip-magic-trailing-comma = true
```

- Run `black .` in `backend/` before each commit. Do not reformat code that the task does not touch.
- The PR that adds the backend checks to CI must run `black --check .` in `backend/`, with the same Black version. Put it in the `Validate repository` job. GitHub requires this job before a merge, so code with the wrong format cannot pass.
- Black does not check the rules below, so the writer and the reviewer check them:
  - Use single quotes for strings, and `"""` for docstrings.
  - Write modern types, such as `list[str]` and `str | None`, for every argument and return value.
  - Put imports at the top of the file, in three groups: standard library, installed packages, and our own code.
  - Name functions and columns in `snake_case`, classes in `PascalCase`, and constants in `UPPER_CASE`. Start a function name with a verb, such as `get_player`.
  - Use keyword arguments when a call has several values.
- Write SQL in the [shared SQL style](../docs/ai/backend-data.md#write-sql-in-one-style).

## Data and tests

Give each request or live message one database transaction. It saves everything, or nothing if an error happens. Domain functions receive the database session and never commit by themselves. The only exceptions are the last two rules below. They use one shared helper that saves in a separate transaction.

- **HTTP:** save before the response is sent, so a player never sees "done" for something that was not saved. If a FastAPI dependency with `yield` saves the data, it needs `Depends(..., scope="function")`.
- **WebSocket:** open a new session for each message, not one for the whole connection.
- **After saving:** send emails and live updates, and change the live match state, only when the save succeeded.
- **Actions in one match:** handle them one at a time, from checking the rules until the new state is saved and the live match state is updated. This includes timers, disconnections, and cancelled matches. Otherwise two quick moves could both pass the same check. If the live state cannot be updated after the save, accept no more moves and close the match. If its final result is already saved, keep that result. If not, end the match as a server failure.
- **Password and code tries:** check the limit and add the try in one atomic step, and save it before checking the password or code. Then many guesses sent at once cannot all pass the limit, and the count stays saved when the sign-in fails.
- **Refused requests:** their records, such as a failed sign-in, must stay saved after the error. Save them after the main transaction is undone.

Schema changes need a matching migration once the database layer is introduced. Use parameterized queries and batch related reads.

Backend tests belong under `backend/tests/`, outside application code. Tests across the frontend/API boundary belong under `integration/tests/`; shared API formats belong under `integration/contracts/`. Write tests as plain functions, such as `test_register_rejects_weak_password`.

Test game rules without a web server or database. For database behavior, use isolated test data and verify rollback and relevant MySQL constraints. External clients use explicit test replacements; production code must not import tests or switch silently to fake success.
