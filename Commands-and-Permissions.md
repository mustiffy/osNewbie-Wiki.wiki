# Commands and Permissions

The default command is `/anewbie`. Names, aliases, usage text, and permissions are all configurable in
`commands.yml`.

## Main command

```yaml
Commands:
  anewbie:
    commandName: "anewbie"
    commandDescription: "Main aNewbie command"
    commandUsage: "/anewbie <subcommand>"
    commandPermission:
      Enabled: true
      Permission: "anewbie.use"
      permissionDescription: "Allows using the main aNewbie command"
      defaultValue: "TRUE"
    commandAliases:
      - "newbie"
      - "new"
      - "koruma"
      - "protection"
      - "p"
      - "k"
```

Keep aliases short, and avoid giving the same alias to more than one plugin.

## Subcommands

| Command | Description | Default permission |
| --- | --- | --- |
| `/anewbie help` | Shows the help menu. | `anewbie.help` |
| `/anewbie disable` | Disables your own protection. | `anewbie.disable` |
| `/anewbie disableplayer <playerName>` | Disables another player's protection. | `anewbie.disableplayer` |
| `/anewbie info` | Shows your own protection status. | `anewbie.info` |
| `/anewbie check <playerName>` | Checks another player's protection status. | `anewbie.check` |
| `/anewbie give <playerName> <duration>` | Gives time-based protection. | `anewbie.give` |
| `/anewbie give <playerName>` | Gives block-based protection when `protectionType` is `BLOCK_BASED`. | `anewbie.give` |
| `/anewbie extend <playerName> <duration>` | Extends an active time-based timer. | `anewbie.extend` |
| `/anewbie extend <playerName> <blocks>` | Extends an active block-based limit. | `anewbie.extend` |
| `/anewbie list` | Lists players with protection data. | `anewbie.list` |
| `/anewbie spy` | Toggles protected-player command spy. | `anewbie.command.spy` |
| `/anewbie reload` | Reloads plugin settings. | `anewbie.reload` |

## Permission defaults

| Permission | Default | Grants |
| --- | --- | --- |
| `anewbie.use` | `TRUE` | Using the main command |
| `anewbie.help` | `TRUE` | Help menu |
| `anewbie.disable` | `TRUE` | Disabling your own protection |
| `anewbie.info` | `TRUE` | Viewing your own protection |
| `anewbie.disableplayer` | `OP` | Disabling another player's protection |
| `anewbie.check` | `OP` | Checking another player |
| `anewbie.give` | `OP` | Giving protection |
| `anewbie.extend` | `OP` | Extending active protection |
| `anewbie.list` | `OP` | Listing protected players |
| `anewbie.command.spy` | `OP` | Toggling command spy |
| `anewbie.reload` | `OP` | Reloading the plugin |

Separate from the command permissions, the command blocking system has its own bypass node. It is not
registered here; you set the node name yourself in the system file:

| Permission | Default | Grants |
| --- | --- | --- |
| `anewbie.blockcommand.bypass` | Configurable | Ignoring blocked commands while protected |

See [Systems](Systems#bypass-permission).

## Give command

`TIME_BASED` uses `/anewbie give <playerName> <duration>`. If no duration is given, the plugin uses
`generalSettings.defaultProtectionDuration` plus any matching group duration, capped at 30 days. A
duration you type yourself is rejected outright when it is longer than 30 days.

`BLOCK_BASED` uses `/anewbie give <playerName>`. The block limit comes from the block protection
settings, and the player's block progress is reset.

## Extend command

`TIME_BASED` uses `/anewbie extend <playerName> <duration>`. The duration is added to the player's
currently active remaining time.

`BLOCK_BASED` uses `/anewbie extend <playerName> <blocks>`. The amount is added to the active limit, so
the player must break more blocks before protection expires.

Extend only works on players who already have active protection. Use `give` to create fresh protection.

`extend` has separate usage text per mode:

```yaml
extend:
  subCommandUsage: "/anewbie extend <playerName> <duration>"
  blockBasedSubCommandUsage: "/anewbie extend <playerName> <blocks>"
```

## Localized command names

Subcommands can define locale-specific names and usage text:

```yaml
subCommands:
  give:
    subCommandName: "give"
    subCommandNameLocaleNames:
      tr_tr: "ver"
    subCommandUsage: "/anewbie give <playerName> <duration>"
```

## Smart help

```yaml
generalCommandSettings:
  smartHelpMessage: true
```

When enabled, `/anewbie help` only lists the subcommands the sender actually has permission to use, so
players do not see admin commands. Set it to `false` to always print the full help.

## Renaming commands

`commands.yml` controls registration, so a rename takes a server restart rather than a reload. Keep
each command section complete when renaming keys, and restart after changing names or aliases.
