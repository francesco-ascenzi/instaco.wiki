Instaco uses SQLite with a simple schema defined in `db/schemas/tables.sql`.

Tables:

- `followers`
- `new_followers`
- `followings`

All tables share the same structure:

- `username` TEXT PRIMARY KEY
- `ig_from` INTEGER NOT NULL
- `created_at` INTEGER NOT NULL
- `updated_at` INTEGER NOT NULL

Purpose of each table:

- `followers`: stores the follower set from the previous run.
- `new_followers`: stores the follower set from the current import.
- `followings`: stores the current followings export.

The database is initialized and schema is created automatically on startup in `src/db/connection.ts`. The application uses WAL journaling and normal synchronous mode for SQLite.

Export queries are defined in `src/db/templates.ts`, including:

- `whoUnfollowedMe` - accounts present in `followers` but missing from `followings` or `new_followers` depending on the query logic
- `whoUnfollowsFromPrevFollowed` - previous follower-state diff report