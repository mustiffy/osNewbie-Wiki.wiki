# Configuration Reference

This page explains what each generated file controls. The generated files themselves are still the
source for exact defaults.

## `config.yml`

| Path | Description |
| --- | --- |
| `updateChecker` | Enables update checks. |
| `pluginLanguage` | Selects the language file, such as `en` or `tr`. |
| `generalSettings.firstJoinDetection` | First join detection strategy: `BUKKIT` (recommended) or `DATABASE`. |
| `generalSettings.protectExistingPlayersOnFirstInstall` | Whether veteran players connecting for the first time after plugin install receive protection (`false` recommended for existing servers). |
| `generalSettings.protectionType` | `TIME_BASED` ends by duration. `BLOCK_BASED` ends by block progress. |
| `generalSettings.protectionDuration` | Protection given to new players on first join. |
| `generalSettings.defaultProtectionDuration` | Duration used by the give command when none is supplied. |
| `generalSettings.activeProtectionSaveInterval` | Periodic async save interval for active protected players. |
| `generalSettings.afkSettings` | AFK pause settings for time-based protection. |
| `generalSettings.actionBarSettings` | Action bar status, refresh interval, packet interception. |
| `generalSettings.bossBarSettings` | Boss bar status, title formats, color, style. |
| `generalSettings.protectSettings` | Damage, item pickup, and chat behavior. |
| `disableTimer` | Confirmation countdown for the self-disable command. |
| `blockSystemSettings` | Block limit value and progress warnings. |
| `restrictionSettings` | World and region restriction entries. |
| `Systems` | Master switch and per-system toggles. |
| `configVersion` | File version integer (currently `2`), used by the automated config updater. |

Durations accept values such as `30s`, `5m`, `1h`, `1d`, and combinations like `1m 15s`.

### General settings

```yaml
generalSettings:
  # First join detection mode: BUKKIT or DATABASE
  # BUKKIT: Checks Bukkit's vanilla player data (firstPlayed timestamp and hasPlayedBefore). Recommended for most servers.
  # DATABASE: Checks whether an osNewbie profile exists in the database. Useful for networks or seasonal setups.
  firstJoinDetection: BUKKIT

  # Protect existing players on first plugin install
  # false (Recommended for established servers): Existing players who log in for the first time after installing osNewbie will NOT receive protection.
  # true: All players without previous osNewbie records will receive protection on join (ideal for brand new servers or fresh wipes).
  protectExistingPlayersOnFirstInstall: false

  protectionType: TIME_BASED
  defaultProtectionDuration: "1h"
  protectionDuration: "30m"
  activeProtectionSaveInterval: "5m"
```

See [Protection Modes](Protection-Modes) for how the two modes behave.

### AFK settings

```yaml
generalSettings:
  afkSettings:
    Enabled: true
    afkThreshold: "1m"
```

AFK pausing applies to `TIME_BASED` protection only.

### Action bar settings

```yaml
generalSettings:
  actionBarSettings:
    useActionBar: true
    actionBarRefreshInterval: "1s"
    usePacketInterception: true
```

`usePacketInterception` keeps other plugins from overwriting the osNewbie action bar while protection is
active.

### Boss bar settings

```yaml
generalSettings:
  bossBarSettings:
    useBossBar: true
    bossBarTitleSettings:
      timeBasedTitle: "&#A7FF4ENewbie protection is activated! &fRemaining: &#A7FF4E{remainingTime}"
      blockBasedTitle: "&#A7FF4ENewbie protection is activated! &fBlocks left: &#A7FF4E{remainingBlocks}"
    bossBarColor: GREEN
    bossBarStyle: SOLID
```

### Protect settings

```yaml
generalSettings:
  protectSettings:
    protectByPlayers: true
    protectByMobs: true
    preventItemPickup: true
    chatDisable: false
    blockedDamageCauses:
      Enabled: true
      causeType: "B"
      whitelistCauses: []
      blacklistCauses:
        - VOID
        - WORLD_BORDER
        - SUICIDE
        - KILL
        - CUSTOM
```

See [Restrictions](Restrictions) for what each option covers.

### Disable timer

```yaml
disableTimer:
  Enabled: true
  disableTime: "5s"
```

When enabled, a player disabling their own protection must confirm within the countdown.

### Systems

```yaml
Systems:
  Enabled: true
  particleSystem: false
  blockCommandSystem: false
  spyNewbieCommandsSystem: false
  groupDurationSystem: false
```

Detailed settings live in `Systems/`, one file per system. See [Systems](Systems).

## `commands.yml`

This file controls command registration, aliases, usage strings, localized names, and permission
defaults. It also holds:

```yaml
generalCommandSettings:
  smartHelpMessage: true
```

See [Commands and Permissions](Commands-and-Permissions).

## `database.yml`

```yaml
Database:
  Type: "YAML"
```

| Type | Description |
| --- | --- |
| `YAML` | Simple local file storage. |
| `SQLITE` | Local SQLite database file. |
| `MYSQL` | Remote or local MySQL database. |

See [Storage](Storage).

## `sounds.yml`

This file holds the sound played by each command and protection event, in `SOUND_NAME, volume, pitch`
form, grouped into three sections:

```yaml
commandSounds:
  giveCommand: "ENTITY_EXPERIENCE_ORB_PICKUP, 1.0, 1.0"

eventSounds:
  joinSound: "ENTITY_PLAYER_LEVELUP, 1.0, 1.0"
  protectionExpired: "ENTITY_ENDERMAN_TELEPORT, 1.0, 0.5"
  afkMusic: "MUSIC_DISC_WAIT, 0.5, 1.0"

errorSounds:
  errorSound: "BLOCK_NOTE_BLOCK_HAT, 1.0, 1.0"
```

| Section | Covers |
| --- | --- |
| `commandSounds` | Feedback for each subcommand |
| `eventSounds` | Join, warnings, blocked actions, pause and resume, expiry, AFK music |
| `errorSounds` | The sound played when a command fails |

Sound names are Bukkit sound names. The plugin resolves them per server version, so a name missing on
your version falls back rather than erroring.

## `Systems/`

| File | Covers |
| --- | --- |
| `Systems/blockCommand/blockCommandSystem.yml` | Blocked commands, block mode, alias matching, packet layer |
| `Systems/Spy/spySystem.yml` | Command spy output and hidden commands |
| `Systems/groupDuration/groupDurationSystem.yml` | Extra protection time per permission group |
| `Systems/Particle/particleSystem.yml` | Particle type, size, refresh rate, MSPT guard |

Each file carries its own messages and its own version key. See [Systems](Systems).

## Language files

Language files live under `lang/`.

| File | Locale |
| --- | --- |
| `lang/lang_en.yml` | English |
| `lang/lang_tr.yml` | Turkish |

Select the active file with `pluginLanguage` in `config.yml`.

Each file has four top-level keys:

| Key | Contains |
| --- | --- |
| `Prefix` | The value inserted wherever a message uses `{prefix}` |
| `PlaceholderAPI` | Text returned by the osNewbie placeholders |
| `Messages` | Every message the plugin sends |
| `timeFormat` | Words used when a duration is written out |

### Duration wording

Durations shown to players are built from `timeFormat`, so they can be translated:

```yaml
timeFormat:
  formatSettings:
    days: " days"
    hours: " hours"
    minutes: " minutes"
    seconds: " seconds"
```

Keep the leading space if you want one between the number and the word.

### Message structure

All messages live under the top-level `Messages` key. The key stays capitalized; the sections
underneath use camelCase.

| Section | What it contains |
| --- | --- |
| `generalMessages` | Permission errors, player-not-found, invalid input, help text, plugin info |
| `commandSpy` | Command-spy toggle and log messages |
| `protectionMessages` | Protection given, expired, paused, resumed, disabled, confirmation countdown |
| `notProtected` | Messages sent when a player has no active protection |
| `blockSystem` | Block progress display, action bar, warning and limit messages |
| `restrictionMessages` | PvP blocked, item pickup blocked, chat blocked |
| `giveCommand` | Confirmation message after giving protection |
| `listCommand` | List header, active/inactive entries, hover text |
| `titleMessages` | Title and subtitle messages by event, including the block-based join variant |

System messages are not in these files. They live next to their system under `Systems/`.

### Message placeholders

Placeholders in message values use camelCase inside `{}`.

| Placeholder | Used in |
| --- | --- |
| `{prefix}` | Any message; inserts the configured `Prefix` value |
| `{remainingTime}` | Time remaining in time-based messages |
| `{playerName}` | Target player name in admin and status messages |
| `{groupName}` | Permission group name in group-duration messages |
| `{errorMessage}` | Database or reload error detail |
| `{brokenBlocks}` | Block progress numerator in block system messages |
| `{limitBlocks}` | Block limit denominator in block system messages |
| `{remainingBlocks}` | Blocks still needed before protection ends |
| `{command}` | Command name in spy messages |
| `{allCommand}` | Full command line in spy messages |
| `{pluginVersion}` | Plugin version string in info output |
| `{pluginAuthor}` | Author name in info output |
| `{pluginDiscord}` | Discord link in info output |
| `{isUpToDate}` | Update status label in info output |

### Color codes

Messages accept both legacy `&` codes and `&#RRGGBB` hex colors.

## Reloading

`/osnewbie reload` re-reads `config.yml`, the language files, `sounds.yml`, the database settings, and
every system file. Command names and aliases come from `commands.yml` at registration time, so those
need a server restart.
