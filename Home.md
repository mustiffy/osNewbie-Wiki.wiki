# osNewbie Wiki

Documentation for [osNewbie](https://www.spigotmc.org/resources/120435/) by Origin Studios, a Minecraft plugin that protects new
players for a limited time, or until they reach a block-based limit. While protection is active it can
block PvP, mob damage, environmental damage, chat, item pickup, commands, worlds, and WorldGuard regions.

The plugin README is only a project overview. This wiki holds the full documentation: setup,
configuration, API usage, and server-owner checks.

Documented plugin version: **1.9.6**

## Pages

| Page | Use it for |
| --- | --- |
| [Getting Started](Getting-Started) | Requirements, installation, generated files, updating |
| [Protection Modes](Protection-Modes) | Time-based and block-based behavior |
| [Restrictions](Restrictions) | Blocked worlds, regions, and damage causes |
| [Commands and Permissions](Commands-and-Permissions) | Commands, aliases, permission defaults |
| [Configuration Reference](Configuration-Reference) | Every file and the settings inside it |
| [Systems](Systems) | Particles, command blocking, command spy, group durations |
| [Storage](Storage) | YAML, SQLite, MySQL, and the stored schema |
| [Placeholders and Hooks](Placeholders-and-Hooks) | PlaceholderAPI, WorldGuard, Vault, Folia |
| [Developer API](Developer-API) | Maven dependency, manager methods, events |
| [Troubleshooting](Troubleshooting) | Common setup and runtime issues |

## Supported platforms

| Requirement | Notes |
| --- | --- |
| Java | Java 21 or newer |
| Server | Paper, Spigot, or Folia |
| Optional hooks | PlaceholderAPI, WorldGuard, Vault |

## Main features

- Time-based and block-based newbie protection
- PvP, mob damage, explosion, and configurable environmental damage protection
- Mob targeting cleared while protection is active
- Chat, item pickup, world, and region restrictions, enforced on foot, by teleport, and in vehicles
- Command blocking with blacklist or whitelist mode, alias matching, and packet-level enforcement
- Command spy for watching what protected players run
- Action bar, boss bar, title, sound, and particle feedback
- Packet-level action bar protection
- AFK pause support for time-based protection
- Permission group based protection durations
- Pause, resume, and extend support for active protection
- YAML, SQLite, and MySQL storage with automatic schema migration
- Configurable command names, aliases, usage text, and permission defaults
- Public API and Bukkit events for integrations

## Support

When asking for help, include the osNewbie version, server software and version, Java version, storage
type, the relevant config section, and the full console error if one was printed.

Discord: https://discord.gg/tGxZXzTdzg
