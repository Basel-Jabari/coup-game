# Backend data and schema changes

Use this guide when adding or changing a query, transaction, table, index, or migration. Follow the [backend rules](../../backend/AGENTS.md). MySQL is planned, but its library and migration tool are not installed yet. Use the chosen project tools when that setup is added.

## Place models and queries

- Keep tables in `backend/src/libcoup/models/tables.py` and queries in the domain function that needs them. Keep the shared database setup in `backend/src/libutil/database.py`.
- Keep request and response models in `backend/src/libcoup/models/<topic>.py`. Return only the fields the caller is allowed to see, rather than sending database objects directly.
- Reuse the existing database setup. Do not add a second engine or a global request session.
- Bind query values as parameters. Choose dynamic column or sort names from a fixed list in code. Batch related reads instead of making one query for every row.
- Add constraints and indexes that support the actual access pattern. Use unique constraints for actions that must only happen once.

## Write SQL in one style

Black does not change text inside quotes, so it cannot check SQL. The writer and the reviewer check this style. The example uses SQLAlchemy; keep the same layout if the project chooses another library.

```python
rows = db.execute(
    text('''
        SELECT
            p.player_id,
            p.username,
            COUNT(mp.match_id) AS win_count
        FROM players p
        JOIN match_players mp USING (player_id)
        WHERE p.is_active = 1
            AND mp.final_place = 1
        GROUP BY p.player_id, p.username
        HAVING COUNT(mp.match_id) >= :min_wins
        ORDER BY win_count DESC
        LIMIT :limit
    '''),
    {'min_wins': min_wins, 'limit': limit},
)
```

- **Quotes:** use `'''` for a query with more than one line. Start the SQL on the next line, 4 spaces deeper than the line that opens the quotes. Put the closing quotes on their own line. A short query can stay on one line in single quotes. Use double quotes only when the SQL itself contains single quotes.
- **Keywords:** write SQL words in capital letters, including `AS` and `IN`. Write table and column names in `snake_case`. Do not end a query with a semicolon.
- **Lines:** start each main part, such as `SELECT`, `FROM`, `JOIN`, `WHERE`, `GROUP BY`, `ORDER BY`, and `LIMIT`, on a new line. With three or more columns, put each one on its own line, with the comma at the end.
- **Conditions:** put each `AND` or `OR` at the start of a new line, 4 spaces deeper than `WHERE`.
- **Joins:** write `JOIN`, not `INNER JOIN`, with its condition on the same line. Use `USING (player_id)` when both columns have the same name, and `ON` when they do not.
- **Short names:** give a table a short name without `AS`, such as `players p`. Use `AS` to rename a column.
- **Values:** use named parameters, such as `:player_id`. Never put a value into SQL with an f-string, `%`, or `.format()`, because this allows SQL injection. For a list, use `IN :player_ids` with `bindparam('player_ids', expanding=True)`.
- **Names to avoid:** MySQL reserves words such as `match` and `rank`. Use names such as `matches` and `final_place`.
- **Queries in loops:** do not run one query for each row. Read all the rows with one query. The only exception is [locking a few rows in order](#lock-rows-safely).

## Keep writes complete

1. Find the domain function that owns the full action. The shared database setup opens one transaction for it, and saves everything or nothing.
2. Pass the same session to every function that takes part. They do not commit or open a second hidden transaction. The [backend rules](../../backend/AGENTS.md#data-and-tests) explain when to save. They also list the only two exceptions: counting password and code tries, and records of refused requests.
3. Check how another request could change the same data. Use the chosen database's locking, version, or uniqueness support where needed. Keep authorization and business checks valid at the time of the write.
4. For repeated Coup actions, rewards, or virtual-currency purchases, use a stable operation ID and an enforced uniqueness rule. A retry must not apply the same operation twice. The prototype uses test Gems; real-money purchases and payment processing are outside the [agreed scope](../project-context.md).
5. Keep slow external calls outside held database locks where possible. If a workflow spans an external service and the database, explain how it recovers from a failed step before implementing it.

## Avoid common MySQL mistakes

These points are about MySQL with InnoDB. The table and column names are examples.

### Choose columns

- **Text:** use `utf8mb4`. Its default comparison ignores capital letters and accents, so `Card_Shark` and `card_shark` are equal. That suits player names, but not random values.
- **Sessions and codes:** store a SHA-256 hash of the session identifier in a `BINARY(32)` column, so every byte counts. Email and backup codes need a keyed hash (HMAC-SHA256), with the secret key kept outside the database. A plain hash of a short code is weak: someone with a copy of the database could try every possible code.
- **Gold and Gems:** use whole-number columns with `NOT NULL`, never `FLOAT` or `DOUBLE`. Add `CHECK` constraints, so a balance or a price can never be below zero. A negative price would give the player Gold.
- **Time:** use `DATETIME(6)` and always save UTC. MySQL does not store the time zone in this type.
- **Indexes:** put the columns compared with `=` first, then the column used for sorting or a range. Run `EXPLAIN` on a new query that will read a large table. Each index makes writes slower, so do not add one without a query that needs it.

### Lock rows safely

By default, a normal `SELECT` can show an older version of a row while another request changes it. Do not read a balance this way and then decide if the player can pay. Check and change it in one step:

```python
result = db.execute(
    text('''
        UPDATE players
        SET gold = gold - :price
        WHERE player_id = :player_id
            AND gold >= :price
    '''),
    {'price': price, 'player_id': player_id},
)
if result.rowcount != 1:
    raise NotEnoughGoldError
```

Take the price from the database, not from the request. Save the purchase and the record of the balance change in the same transaction.

- **Read first, then change:** if the code must read a row before it decides, use `SELECT ... FOR UPDATE`. Other requests that want to change or lock that row wait until the transaction ends.
- **Same order:** when an action locks several rows, lock them one after another in the same order everywhere, such as from the smallest `player_id`. Otherwise two requests can wait for each other. This is a deadlock. Locking a few rows this way is the only exception to the rule about queries in loops.
- **Few rows:** find the rows to lock by their primary key or another unique key when possible. Without a suitable index, MySQL can lock every row in the table. A range, such as `player_id > 10`, can also stop other requests from adding rows.
- **Skipping rows:** never use `SKIP LOCKED` for balances or purchases, because it hides the rows that another request is using.

### Use each code once

Two requests can send the same email code at the same time. Keep one row for each account and purpose, with a unique key on both columns. A new code replaces the old one in that row, so an old code never works again. Then lock the row, check it, and delete it, in the same transaction as the change it allows:

```python
row = db.execute(
    text('''
        SELECT
            code_hash,
            expires_at,
            new_email
        FROM email_codes
        WHERE player_id = :player_id
            AND purpose = :purpose
        FOR UPDATE
    '''),
    {'player_id': player_id, 'purpose': purpose},
).one_or_none()

now = get_utc_now()  # Read the time after the lock, because waiting for it can take a while.
if row is None or row.expires_at <= now or not hmac.compare_digest(row.code_hash, code_hash):
    raise InvalidCodeError

db.execute(
    text('DELETE FROM email_codes WHERE player_id = :player_id AND purpose = :purpose'),
    {'player_id': player_id, 'purpose': purpose},
)
```

- **Two requests:** the second one waits for the lock. Then it finds no row, so it fails. If the change fails, the rollback brings the code back.
- **New email address:** save the address with its code, as `new_email` in the example. Change the account to that saved address, never to one from the request. Otherwise a player could confirm an address that never received the code.
- **Backup code:** lock its row and check it in the same way, then replace the old hash with the new one.

### Try again after a lock problem

MySQL can stop a transaction because of a deadlock (error 1213) or a long wait for a lock (error 1205). By default, after 1205 it undoes only the last statement, so always roll back the whole transaction yourself. Then run the action again, only a few times.

Use one shared helper that opens the transaction and calls the domain function. A FastAPI dependency with `yield` cannot do this, because it cannot run the endpoint again. For each new try:

- Use a new database session, and check the player's session, ban, and permissions again. They may have changed.
- Do not count a password or code try again. It was already saved in its own transaction.
- Send emails and live updates only after the save succeeds.

### Set up connections and migrations

- **Old connections:** MySQL closes a connection that is idle for too long, 8 hours by default. In SQLAlchemy, set `pool_pre_ping=True` and a `pool_recycle` shorter than that limit.
- **Private values in errors:** a database error in SQLAlchemy can show the values that were sent, such as an email or a hash. Set `hide_parameters=True`, and keep `echo` and the MySQL general query log off outside local tests with made-up data. MySQL's own message can still contain a value, such as an email that already exists, so log the error code instead of the full message.
- **Migrations:** MySQL saves each table change, such as `ALTER TABLE`, right away. A rollback cannot undo it, so a migration that fails halfway leaves the first changes in place. Keep each migration small, with one table change when possible.

Sources: the [MySQL manual](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-transaction-model.html) on locks, [errors](https://dev.mysql.com/doc/refman/8.4/en/innodb-error-handling.html), and [table changes](https://dev.mysql.com/doc/refman/8.4/en/implicit-commit.html), and the [SQLAlchemy guide for MySQL](https://docs.sqlalchemy.org/en/20/dialects/mysql.html). The list of topics started from the MySQL skill in [ECC](https://github.com/affaan-m/ECC) (MIT license).

## Change the schema with the code

- Set up a supported migration tool with the first persistent schema. Store schema history under `backend/migrations/`.
- Include the model change, migration, fixtures, and affected code in the same PR. Add a new migration rather than editing one that was already applied.
- Check the previous schema, existing data, null/default values, and the order of changes. Give the rollback path, or explain why a data change cannot be safely reversed.
- Test an upgrade on an isolated database. Test rollback when it is supported. Do not apply a migration to a real shared environment as part of a local check.
- Never change real data by hand. Follow the rules for [direct access to the database](../project-context.md#direct-access-to-the-database).

## Verify the result

Keep database tests under `backend/tests/` with isolated data. Check real behavior: constraints, rollback after a failed step, repeated requests, and conflicts that affect the change. Use MySQL for claims about MySQL behavior; a mock or another database does not prove those properties.

Run the backend checks that exist and report any service needed to run them. Update the affected docs and API contract when the data change affects users or the frontend. Follow the [PR guide](pull-requests.md) and describe any migration work needed before release.
