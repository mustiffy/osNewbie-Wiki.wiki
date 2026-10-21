# Systems

Optional features live in their own files under `plugins/osNewbie/Systems/`. Each one is switched on
from `config.yml` and configured in its own file.

```yaml
Systems:
  Enabled: true

  particleSystem: false
  blockCommandSystem: false
  spyNewbieCommandsSystem: false
  groupDurationSystem: false
```

`Systems.Enabled` is the master switch. Setting it to `false` disables every system regardless of the
individual toggles. All systems are off by default.

| Toggle | File |
| --- | --- |
| `particleSystem` | `Systems/Particle/particleSystem.yml` |
| `blockCommandSystem` | `Systems/blockCommand/blockCommandSystem.yml` |
| `spyNewbieCommandsSystem` | `Systems/Spy/spySystem.yml` |
| `groupDurationSystem` | `Systems/groupDuration/groupDurationSystem.yml` |

Each file has its own version key and its own message section. Messages are kept next to their system
rather than in the language files.

## Command blocking

This system stops protected players from running commands you do not want them to have while their
protection is active.

```yaml
blockCommandSystemSettings:
  blockMode: BLACKLIST

  blockedCommand:
    - "/spawn"
    - "/tpa"

  bypassPermission: "osnewbie.blockcommand.bypass"
  matchAliases: true
  usePacketInterception: true

blockCommandSystemMessages:
  commandBlocked: "{prefix}&fYou cannot use this &#A7FF4Ecommand &fwhile under newbie protection!"
```

### Block mode

`blockMode` decides how `blockedCommand` is read.

| Mode | Behavior |
| --- | --- |
| `BLACKLIST` | The commands in the list are blocked. Everything else is allowed. |
| `WHITELIST` | Only the commands in the list are allowed. Everything else is blocked. |

The same list is used in both modes. An unrecognised value falls back to `BLACKLIST` and logs a warning.

`WHITELIST` is strict. Remember to list every command your players genuinely need while protected,
including auth commands such as `/login` and `/register`, otherwise those are blocked too.

### Alias and prefix matching

```yaml
matchAliases: true
```

With this enabled, one entry covers every way the server exposes that command:

| Typed | Matched against `"/tpa"` |
| --- | --- |
| `/tpa` | Yes, exact name. |
| `/TPA` | Yes, matching is case insensitive. |
| `/tpa Notch` | Yes, only the first word is compared. |
| `/essentials:tpa` | Yes, the plugin prefix is stripped before comparing. |
| `/tpask`, `/call` | Yes, when the server registered them as aliases of the same command. |

Aliases are read from the server command map, so they always reflect what is actually registered.
Because other plugins register their commands after osNewbie starts, the alias list is rebuilt shortly
after the server finishes loading, and again on every reload.

Commands whose real name begins with a slash, such as WorldEdit's `//wand`, keep working: only one
leading slash is removed.

Turning `matchAliases` off compares only the exact names in the list.

### Bypass permission

```yaml
bypassPermission: "osnewbie.blockcommand.bypass"
```

Players holding this permission are never affected by the system. Set it to `""` to disable the bypass
entirely. Operators hold every permission, so they bypass by default unless you clear this value.

The permission is resolved when the player joins and when `/osnewbie reload` runs, not on every command.
If you grant the permission to somebody already online, have them rejoin or run a reload.

### Packet interception

```yaml
usePacketInterception: true
```

Cancelling the Bukkit command event is only a request. Another plugin can un-cancel it at a later
priority, or run the command itself before the cancellation is seen, which ends with a player being
told a command is blocked and running it anyway.

With packet interception enabled, a blocked command is dropped on the network thread before the server
parses it, so no plugin further up the chain ever sees it.

This does not cost MSPT. The check runs on the network thread rather than the main thread, and the
per-packet work is a single cached lookup. A dropped command is also work the main thread no longer
has to do.

Packets carrying chat signature data are deliberately left alone and handled by the normal event
listener instead, so this cannot break 1.19+ chat validation. That listener stays active in every case
and is hardened on its own: it cancels before other plugins run, then re-applies the block afterwards
if something un-cancelled it.

Turning this off leaves only the event listener.

### Blocked commands and command spy

A command blocked at the packet layer never reaches the Bukkit event, so it is reported to the
[command spy](#command-spy) directly and staff still see the attempt.

## Command spy

Staff can watch the commands protected players run.

```yaml
spyNewbieCommandsSystemSettings:
  notShowInCmdSpy:
    - "/login"
    - "/register"
```

`notShowInCmdSpy` hides sensitive commands from the spy output. Auth commands belong here so passwords
never appear in staff chat.

Toggle spy with `/osnewbie spy`, which needs `osnewbie.command.spy`. The setting is stored per player and
restored on join.

Spy output is rate limited per player, so a spammed command cannot flood staff chat.

```yaml
spyNewbieCommandsSystemMessages:
  spyMessage: "&8[&fSpy&8] &#A7FF4E{playerName}&f: &#A7FF4E{command} &#626262&o(&#4EFF6F{allCommand}&#626262&o)"
```

| Placeholder | Value |
| --- | --- |
| `{playerName}` | The protected player who ran the command. |
| `{command}` | The command name only. |
| `{allCommand}` | The full command line including arguments. |

## Group durations

This system gives extra protection time based on permission groups.

```yaml
groupDurationSystemSettings:
  groupList:
    default:
      groupDuration: "5m"
      groupPermission: "osnewbie.default"

groupDurationSystemMessages:
  groupEnabled: "{prefix}&#A7FF4E{groupName} &folarak, &#A7FF4E{remainingTime} &fek koruma aldınız."
```

Each entry pairs a permission with a duration. When a player receives protection, the first group whose
permission they hold adds its duration on top. Add one block per rank:

```yaml
groupList:
  vip:
    groupDuration: "15m"
    groupPermission: "osnewbie.vip"
  mvp:
    groupDuration: "30m"
    groupPermission: "osnewbie.mvp"
```

Order matters, since the first matching group wins. Put the highest rank first if a player can hold
more than one. The total protection value is capped at 30 days.

Group durations apply to time-based protection.

## Particles

The particle system draws an effect around protected players.

```yaml
particleSystemSettings:
  particleType: "ENCHANTMENT_TABLE"
  particleCircles: 1
  particleAmount: 100
  particleScale:
    X: 1.0
    Y: 1.0
    Z: 1.0
  refreshRate: 40
  maximumMSPT: 50.0
```

| Setting | Description |
| --- | --- |
| `particleType` | Bukkit particle name. |
| `particleCircles` | How many rings are drawn around the player. |
| `particleAmount` | Particles per draw. |
| `particleScale` | Ring size on each axis. |
| `refreshRate` | Ticks between redraws. Higher is cheaper. |
| `maximumMSPT` | Particles are skipped while the server is slower than this. |

If the effect stutters on a busy server, raise `refreshRate` and lower `particleAmount` before you
touch `maximumMSPT`.
