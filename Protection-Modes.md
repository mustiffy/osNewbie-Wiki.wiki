# Protection Modes

osNewbie has two protection modes. The selected mode decides what ends protection.

```yaml
generalSettings:
  protectionType: TIME_BASED
```

| Value | Protection ends when |
| --- | --- |
| `TIME_BASED` | The duration reaches zero. |
| `BLOCK_BASED` | The player breaks enough blocks to reach the block limit. |

## Time-based mode

Use this when protection should last for a fixed duration.

```yaml
generalSettings:
  protectionType: TIME_BASED
  protectionDuration: "30m"
  defaultProtectionDuration: "1h"
  activeProtectionSaveInterval: "5m"
```

New players receive `protectionDuration` on first join (controlled by `firstJoinDetection` and `protectExistingPlayersOnFirstInstall` in `config.yml`). The give command uses a duration in this mode:

```text
/osnewbie give <playerName> <duration>
```

If no duration is given, the command uses `defaultProtectionDuration` and adds any matching group
duration, then caps the result at 30 days.

Thirty days is also the ceiling for a duration you type yourself, but it behaves differently there:
the command refuses anything longer and prints the duration limit message instead of quietly
shortening it.

While protection is active, the action bar shows the remaining time. Protection ends when the stored
time expires, when the player disables it, or when an admin or another plugin removes it.

Active players are saved asynchronously every `activeProtectionSaveInterval`, so a crash costs at most
one interval of progress.

Use `/osnewbie extend <playerName> <duration>` to add more time to a player who already has active
time-based protection.

In this mode, block break limits and block progress tracking are bypassed.

### AFK pause

```yaml
generalSettings:
  afkSettings:
    Enabled: true
    afkThreshold: "1m"
```

If a protected player has no activity for `afkThreshold`, their protection timer pauses so they cannot
farm protection time while standing still. Movement, interaction, chat, and command usage resume it.

While a player is AFK the normal protection reminder stops, the AFK title is shown, and the configured
AFK music repeats. That sound lives in `sounds.yml`:

```yaml
eventSounds:
  afkMusic: "MUSIC_DISC_WAIT, 0.5, 1.0"
```

`BLOCK_BASED` protection ignores AFK pausing, because block progress only changes when blocks break.

## Block-based mode

Use this when protection should end after early-game block progress instead of a timer.

```yaml
generalSettings:
  protectionType: BLOCK_BASED

blockSystemSettings:
  breakLimit:
    breakLimitValue: 500
    warnCount:
      - 30
      - 100
```

Protection stays active until the player has broken `breakLimitValue` blocks. There is no separate
enable switch for block mode; setting `protectionType: BLOCK_BASED` is what activates `breakLimitValue`.

The give command does not need a duration in this mode:

```text
/osnewbie give <playerName>
```

The command resets the player's block progress and gives protection based on the configured block limit.

Use `/osnewbie extend <playerName> <blocks>` to raise the required block count for a player who already
has active block-based protection.

### Action bar and progress

The action bar uses block progress in this mode and shows:

```text
Block Progress: {brokenBlocks}/{limitBlocks} | Remaining: {remainingBlocks}
```

| Placeholder | Value |
| --- | --- |
| `{brokenBlocks}` | Blocks the player has broken so far. |
| `{limitBlocks}` | Total blocks required (`breakLimitValue`). |
| `{remainingBlocks}` | Blocks still needed (`limit - broken`). |

The check command also shows block progress instead of remaining time, and the join title shows how
many blocks the player needs to break instead of a duration.

### Warnings

`warnCount` controls when block progress warnings are sent.

```yaml
warnCount:
  - 30
  - 100
  - 450-499
```

Single values warn on that exact block count. Ranges warn on every count inside the range.

## Protection displays

Time-based and block-based protection can both use the action bar and boss bar.

| Display | Time-based value | Block-based value |
| --- | --- | --- |
| Action bar | Remaining time | Broken, limit, and remaining blocks |
| Boss bar | `{remainingTime}` | `{remainingBlocks}` |

```yaml
generalSettings:
  actionBarSettings:
    useActionBar: true
    actionBarRefreshInterval: "1s"
    usePacketInterception: true

  bossBarSettings:
    useBossBar: true
    bossBarTitleSettings:
      timeBasedTitle: "&#A7FF4ENewbie protection is activated! &fRemaining: &#A7FF4E{remainingTime}"
      blockBasedTitle: "&#A7FF4ENewbie protection is activated! &fBlocks left: &#A7FF4E{remainingBlocks}"
    bossBarColor: GREEN
    bossBarStyle: SOLID
```

With `usePacketInterception` enabled, osNewbie stops other plugins from overwriting its action bar
reminder while protection is active.

| Setting | Accepted values |
| --- | --- |
| `bossBarColor` | `BLUE`, `GREEN`, `PINK`, `PURPLE`, `RED`, `WHITE`, `YELLOW` |
| `bossBarStyle` | `SOLID`, `SEGMENTED_6`, `SEGMENTED_10`, `SEGMENTED_12`, `SEGMENTED_20` |

## Pausing and disabling

| Action | Result |
| --- | --- |
| AFK pause | Automatic, time-based only, resumes on activity. |
| `pauseNewbieTimer` / `resumeNewbieTimer` (API) | Manual pause and resume of an active timer. |
| `/osnewbie disable` | The player ends their own protection. |
| `/osnewbie disableplayer <playerName>` | An admin ends another player's protection. |

The self-disable command can require a confirmation countdown:

```yaml
disableTimer:
  Enabled: true
  disableTime: "5s"
```

## Stored values

| Value | Used for |
| --- | --- |
| `protectionRemainingTime` | The active or paused protection timer. |
| `blocksBroken` | Block progress for block-based mode and block limits. |
| `spyStatus` | Whether the player has command spy enabled. |

Block progress is loaded when the player joins and saved when it changes or when the player leaves.
See [Storage](Storage) for the full schema.
