# Backend data and schema changes

Use this guide when adding or changing a query, transaction, table, index, or migration. Follow the [backend rules](../../backend/AGENTS.md). MySQL is planned, but its library and migration tool are not installed yet. Use the chosen project tools when that setup is added.

## Place models and queries

- Keep tables in `backend/src/libcoup/models/tables.py` and queries in the domain function that needs them. Keep the shared database setup in `backend/src/libutil/database.py`.
- Keep request and response models in `backend/src/libcoup/models/<topic>.py`. Return only the fields the caller is allowed to see, rather than sending database objects directly.
- Reuse the existing database setup. Do not add a second engine or a global request session.
- Bind query values as parameters. Choose dynamic column or sort names from a fixed list in code. Batch related reads instead of making one query for every row.
- Add constraints and indexes that support the actual access pattern. Use unique constraints for actions that must only happen once.

## Keep writes complete

1. Find the domain function that owns the full action. The shared database setup opens one transaction for it, and saves everything or nothing.
2. Pass the same session to every function that takes part. They do not commit or open a second hidden transaction. The [backend rules](../../backend/AGENTS.md#data-and-tests) explain when to save. They also list the only two exceptions: counting password and code tries, and records of refused requests.
3. Check how another request could change the same data. Use the chosen database's locking, version, or uniqueness support where needed. Keep authorization and business checks valid at the time of the write.
4. For repeated Coup actions, rewards, or virtual-currency purchases, use a stable operation ID and an enforced uniqueness rule. A retry must not apply the same operation twice. The prototype uses test Gems; real-money purchases and payment processing are outside the [agreed scope](../project-context.md).
5. Keep slow external calls outside held database locks where possible. If a workflow spans an external service and the database, explain how it recovers from a failed step before implementing it.

## Change the schema with the code

- Set up a supported migration tool with the first persistent schema. Store schema history under `backend/migrations/`.
- Include the model change, migration, fixtures, and affected code in the same PR. Add a new migration rather than editing one that was already applied.
- Check the previous schema, existing data, null/default values, and the order of changes. Give the rollback path, or explain why a data change cannot be safely reversed.
- Test an upgrade on an isolated database. Test rollback when it is supported. Do not apply a migration to a real shared environment as part of a local check.

## Verify the result

Keep database tests under `backend/tests/` with isolated data. Check real behavior: constraints, rollback after a failed step, repeated requests, and conflicts that affect the change. Use MySQL for claims about MySQL behavior; a mock or another database does not prove those properties.

Run the backend checks that exist and report any service needed to run them. Update the affected docs and API contract when the data change affects users or the frontend. Follow the [PR guide](pull-requests.md) and describe any migration work needed before release.
