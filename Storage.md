# Storage

osNewbie can store player protection data in YAML, SQLite, or MySQL. Select the backend in
`database.yml`.

```yaml
Database:
  Type: "YAML"
```

## YAML

```yaml
Database:
  Type: "YAML"
  YAML:
    Name: "protectedPlayers.yml"
```

Fine for small servers, testing, and single-server setups. It is also the easiest option to inspect or
edit by hand.

## SQLite

```yaml
Database:
  Type: "SQLITE"
  SQLite:
    Name: "protectedPlayers.db"
```

SQLite keeps the database local without requiring a MySQL server.

## MySQL

```yaml
Database:
  Type: "MYSQL"
  MySQL:
    host: "localhost"
    port: 3306
    database: "osNewbie"
    username: "root"
    password: "root123"
    useSSL: false
    allowPublicKeyRetrieval: true
    autoReconnect: true
```

Use MySQL when you want the data in a managed database or need database-level backups. Connections are
pooled with HikariCP.

## Stored data

All three backends store the same per-player values, keyed by UUID.

| Column | Type | Meaning |
| --- | --- | --- |
| `uuid` | text | Player UUID, primary key. |
| `protectionRemainingTime` | integer | Remaining protection, in seconds. `0` means no protection. |
| `spyStatus` | integer | Whether command spy is enabled for this player. |
| `blocksBroken` | integer | Block progress for block-based mode. |

Writes happen when values change, on quit, on the periodic
`generalSettings.activeProtectionSaveInterval` save, and on shutdown. Saves during play are asynchronous
so they never block the main thread.

## Schema migration

Column names moved to camelCase in 1.9.3. On startup the plugin checks the existing table and migrates
in place:

- `protection_remaining_time` is renamed to `protectionRemainingTime`
- `spy_status` is renamed to `spyStatus`
- `blocks_broken` is renamed to `blocksBroken`
- Missing columns are added with their defaults

The migration runs automatically for SQLite and MySQL, and no data is dropped. Back up before updating
anyway, as with any schema change.

The old `blocksPlaced` column was removed along with the block-place tracking it belonged to. Existing
databases keep the unused column; it is simply no longer read or written. Drop it manually if you want
a clean schema.

## Migration notes

- Stop the server before changing storage type.
- Back up the old storage file or database.
- Confirm the selected backend connects on startup.
- Review console logs after switching backends.

Changing `Database.Type` only changes the active backend. Existing records are not copied between
backends; move that data yourself if you need to keep it.
