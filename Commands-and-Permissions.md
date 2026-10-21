# Commands and Permissions

The default command is `/osnewbie`. Names, aliases, usage text, and permissions are all configurable in
`commands.yml`.

## Main command

```yaml
Commands:
  osnewbie:
    commandName: "osnewbie"
    commandDescription: "Main osNewbie command"
    commandUsage: "/osnewbie <subcommand>"
    commandPermission:
      Enabled: true
      Permission: "osnewbie.use"
      permissionDescription: "Allows using the main osNewbie command"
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
| `/osnewbie help` | Shows the help menu. | `osnewbie.help` |
| `/osnewbie disable` | Disables your own protection. | `osnewbie.disable` |
| `/osnewbie disableplayer <playerName>` | Disables another player's protection. | `osnewbie.disableplayer` |
| `/osnewbie info` | Shows your own protection status. | `osnewbie.info` |
| `/osnewbie check <playerName>` | Checks another player's protection status. | `osnewbie.check` |
| `/osnewbie give <playerName> <duration>` | Gives time-based protection. | `osnewbie.give` |
| `/osnewbie give <playerName>` | Gives block-based protection when `protectionType` is `BLOCK_BASED`. | `osnewbie.give` |
| `/osnewbie extend <playerName> <duration>` | Extends an active time-based timer. | `osnewbie.extend` |
| `/osnewbie extend <playerName> <blocks>` | Extends an active block-based limit. | `osnewbie.extend` |
| `/osnewbie list` | Lists players with protection data. | `osnewbie.list` |
| `/osnewbie spy` | Toggles protected-player command spy. | `osnewbie.command.spy` |
| `/osnewbie reload` | Reloads plugin settings. | `osnewbie.reload` |

## Permission defaults

| Permission | Default | Grants |
| --- | --- | --- |
| `osnewbie.use` | `TRUE` | Using the main command |
| `osnewbie.help` | `TRUE` | Help menu |
| `osnewbie.disable` | `TRUE` | Disabling your own protection |
| `osnewbie.info` | `TRUE` | Viewing your own protection |
| `osnewbie.disableplayer` | `OP` | Disabling another player's protection |
| `osnewbie.check` | `OP` | Checking another player |
| `osnewbie.give` | `OP` | Giving protection |
| `osnewbie.extend` | `OP` | Extending active protection |
| `osnewbie.list` | `OP` | Listing protected players |
| `osnewbie.command.spy` | `OP` | Toggling command spy |
| `osnewbie.reload` | `OP` | Reloading the plugin |

Separate from the command permissions, the command blocking system has its own bypass node. It is not
registered here; you set the node name yourself in the system file:

| Permission | Default | Grants |
| --- | --- | --- |
| `osnewbie.blockcommand.bypass` | Configurable | Ignoring blocked commands while protected |

See [Systems](Systems#bypass-permission).

## Give command

`TIME_BASED` uses `/osnewbie give <playerName> <duration>`. If no duration is given, the plugin uses
`generalSettings.defaultProtectionDuration` plus any matching group duration, capped at 30 days. A
duration you type yourself is rejected outright when it is longer than 30 days.

`BLOCK_BASED` uses `/osnewbie give <playerName>`. The block limit comes from the block protection
settings, and the player's block progress is reset.

## Extend command

`TIME_BASED` uses `/osnewbie extend <playerName> <duration>`. The duration is added to the player's
currently active remaining time.

`BLOCK_BASED` uses `/osnewbie extend <playerName> <blocks>`. The amount is added to the active limit, so
the player must break more blocks before protection expires.

Extend only works on players who already have active protection. Use `give` to create fresh protection.

`extend` has separate usage text per mode:

```yaml
extend:
  subCommandUsage: "/osnewbie extend <playerName> <duration>"
  blockBasedSubCommandUsage: "/osnewbie extend <playerName> <blocks>"
```

## Localized command names

Subcommands can define locale-specific names and usage text:

```yaml
subCommands:
  give:
    subCommandName: "give"
    subCommandNameLocaleNames:
      tr_tr: "ver"
    subCommandUsage: "/osnewbie give <playerName> <duration>"
```

## Smart help

```yaml
generalCommandSettings:
  smartHelpMessage: true
```

When enabled, `/osnewbie help` only lists the subcommands the sender actually has permission to use, so
players do not see admin commands. Set it to `false` to always print the full help.

## Renaming commands

`commands.yml` controls registration, so a rename takes a server restart rather than a reload. Keep
each command section complete when renaming keys, and restart after changing names or aliases.
