# Getting Started

## Requirements

| Component | Required | Notes |
| --- | --- | --- |
| Java 21+ | Yes | The plugin is built for Java 21. |
| Paper, Spigot, or Folia | Yes | Use the server type you already run. |
| PlaceholderAPI | No | Needed only for osNewbie placeholders. |
| WorldGuard | No | Needed only for region restrictions. |
| Vault | No | Needed only when group durations use Vault groups. |

## Installation

1. Download the release jar.
2. Put the jar in the server `plugins` folder.
3. Restart the server.
4. Edit the generated files under `plugins/osNewbie`.
5. Restart again, or run `/osnewbie reload`, after configuration changes.

## Generated files

```text
plugins/osNewbie/
├── config.yml
├── commands.yml
├── database.yml
├── sounds.yml
├── lang/
│   ├── lang_en.yml
│   └── lang_tr.yml
└── Systems/
    ├── blockCommand/blockCommandSystem.yml
    ├── groupDuration/groupDurationSystem.yml
    ├── Particle/particleSystem.yml
    └── Spy/spySystem.yml
```

| File | Purpose |
| --- | --- |
| `config.yml` | Protection type, displays, damage rules, restrictions, system toggles |
| `commands.yml` | Main command, aliases, subcommands, permissions |
| `database.yml` | YAML, SQLite, and MySQL settings |
| `sounds.yml` | Sound names used by commands and protection events |
| `lang/lang_en.yml` | English messages |
| `lang/lang_tr.yml` | Turkish messages |
| `Systems/` | One file per optional system, each with its own settings and messages |

See [Configuration Reference](Configuration-Reference) for what each file controls, and
[Systems](Systems) for the optional systems.

## First boot checklist

- Check that the server runs Java 21 or newer.
- Check that `plugins/osNewbie/config.yml` was generated.
- Choose a storage backend in `database.yml`.
- If installing on an existing production server with active players, verify `generalSettings.protectExistingPlayersOnFirstInstall` is `false` (default) so established players are not granted newbie protection.
- Set `generalSettings.protectionType` to `TIME_BASED` or `BLOCK_BASED`.
- Turn on the systems you want under `Systems` in `config.yml`. They are all off by default.
- If using region restrictions, install WorldGuard before enabling `REGION` entries.
- Run the main command in game to make sure command registration worked.

## Configuration versions and updates

Every generated file carries its own version key:

| File | Version key |
| --- | --- |
| `config.yml` | `configVersion` |
| `commands.yml` | `commandsVersion` |
| `database.yml` | `databaseVersion` |
| `sounds.yml` | `soundVersion` |
| `lang/*.yml` | `langVersion` |
| `Systems/blockCommand/blockCommandSystem.yml` | `blockCommandSystemVersion` |
| `Systems/groupDuration/groupDurationSystem.yml` | `groupDurationSystemVersion` |
| `Systems/Particle/particleSystem.yml` | `particleSystemVersion` |
| `Systems/Spy/spySystem.yml` | `spyNewbieCommandsSystemVersion` |

On startup the plugin compares your file against the one bundled in the jar:

- Keys that exist in the bundled file but not in yours are added in place, with their comments.
- Your own values and comments are never overwritten.
- When the bundled version number is higher than yours, your old file is first copied to
  `plugins/osNewbie/oldFiles/` before the merge, and the version key is updated afterwards.

This means you can usually drop in a new jar without rebuilding your configuration by hand.

## Updating

1. Stop the server.
2. Back up `plugins/osNewbie`.
3. Replace the old jar with the new jar.
4. Start the server and review console output.
5. Check the merged config for new keys, and `oldFiles/` if you want to compare against the previous version.
