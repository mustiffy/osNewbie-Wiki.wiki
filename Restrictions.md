# Restrictions

Restrictions control what a protected player can do or where they can go. They cover damage sources,
worlds, and WorldGuard regions.

## Damage and interaction

```yaml
generalSettings:
  protectSettings:
    protectByPlayers: true
    protectByMobs: true
    preventItemPickup: true
    chatDisable: false
```

| Setting | Effect while protection is active |
| --- | --- |
| `protectByPlayers` | Blocks PvP damage in both directions. |
| `protectByMobs` | Blocks mob damage and stops mobs targeting the player. |
| `preventItemPickup` | Stops the player picking up items another protected player dropped. |
| `chatDisable` | Stops the player sending chat messages. |

`protectByPlayers` works both ways. Other players cannot hit a protected player, and a protected
player cannot hit anyone either, so protection cannot be used as a free first strike. Each side gets
its own message:

| Situation | Message key |
| --- | --- |
| Someone attacks a protected player | `restrictionMessages.cannotBeAttacked` |
| A protected player attacks someone | `restrictionMessages.cannotAttack` |

Both are rate limited, so a player holding down attack does not flood their own chat.

`protectByMobs` does more than cancel the damage: hostile mobs that pick a protected player as their
target have that target cleared, so they lose interest instead of following the player around swinging
at an invulnerable body.

### Item ownership

`preventItemPickup` is an ownership rule rather than a blanket ban. When a protected player drops an
item, the plugin remembers who dropped it. Another protected player is then stopped from picking that
item up, and gets the pickup warning message and title instead.

A protected player can still pick up their own drops, mob drops, blocks they broke, and anything
dropped by a player who is not protected. Ownership is dropped once the item is collected or despawns,
and it follows the stack when two item entities merge.

The point is to stop an invulnerable player from walking into a fight between others and taking the
loot.

> [!NOTE]
> **UniverseSpigot & Paper Item Pickup Note (1.9.6+):** In osNewbie 1.9.6+, item ownership is tracked exclusively via Persistent Data Container (PDC) and `Item#setThrower(UUID)`. The engine-level `Item#setOwner(UUID)` call was removed, preventing modern Paper and UniverseSpigot servers from locking items to a single player. Furthermore, when `preventItemPickup: false` is configured, all drop and pickup event listeners immediately exit, keeping item behavior 100% vanilla.

### Explosions

Explosion damage (`BLOCK_EXPLOSION` and `ENTITY_EXPLOSION`) is blocked whenever **either**
`protectByPlayers` or `protectByMobs` is enabled. It is treated as combat damage, since both a creeper
and another player's TNT arrive the same way.

This means explosions are not controlled by `blockedDamageCauses` below. Listing them in
`blacklistCauses` will not let them through; turn off both protection toggles if you genuinely want
protected players to take explosion damage.

### Environmental damage causes

`protectByPlayers` and `protectByMobs` only cover entity damage. Everything else (lava, fall, fire,
drowning, and so on) is controlled separately:

```yaml
generalSettings:
  protectSettings:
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

| `causeType` | Meaning |
| --- | --- |
| `W` | Whitelist. Only the causes listed in `whitelistCauses` are blocked; everything else damages normally. |
| `B` | Blacklist. Every cause is blocked except the ones listed in `blacklistCauses`. |

In `B` mode the listed causes still hurt the player. The defaults let `VOID`, `WORLD_BORDER`,
`SUICIDE`, `KILL`, and `CUSTOM` through, so protection cannot be used to survive the void or to dodge
`/kill`. Any cause that is not listed, including `UNKNOWN`, is blocked.

Values are Bukkit `EntityDamageEvent.DamageCause` names.

## World restrictions

Use `Type: "WORLD"` and add the Bukkit world names to `Values`.

```yaml
restrictionSettings:
  Enabled: true
  settings:
    - Name: "The End"
      Type: "WORLD"
      Values:
        - "world_the_end"
```

World names must match the real Bukkit world name.

## Region restrictions

Region restrictions require WorldGuard.

```yaml
restrictionSettings:
  Enabled: true
  settings:
    - Name: "Spawn Region"
      Type: "REGION"
      Values:
        - "spawn"
```

Region IDs must match the WorldGuard region ID. If WorldGuard is not installed, world restrictions
still work but region checks do not.

## How restrictions are enforced

A restricted area is checked on every route into it:

| Route | Result |
| --- | --- |
| Walking | The move is cancelled at the border. |
| Teleporting | The teleport is cancelled. |
| Riding a boat, minecart, or horse | The vehicle is pulled back to where it came from and stopped. |

Vehicles are handled separately because a moving vehicle carries the player without firing a normal
move event, which would otherwise let a protected player ride straight into a restricted region.

A player who is already inside a restricted area when protection starts is not thrown out. The checks
only stop them crossing into one.

## Feedback

Each restriction entry can show a different title, subtitle, and sound for each protection mode.

```yaml
restrictionSettings:
  settings:
    - Name: "The End"
      Type: "WORLD"
      Values:
        - "world_the_end"
      titleSettings:
        timeBasedSettings:
          valueTitle: "&#D6ADFF⚠ Restricted Area"
          valueSubtitle: "&#B676F6You cannot enter this world. &#D6ADFFRemaining: {remainingTime}"
          valueSound: "ENTITY_VILLAGER_NO"
        blockBasedSettings:
          valueTitle: "&#D6ADFF⚠ Restricted Area"
          valueSubtitle: "&#B676F6You cannot enter this world. &#D6ADFFBlocks left: {remainingBlocks}"
          valueSound: "ENTITY_VILLAGER_NO"
```

Use `{remainingTime}` for `TIME_BASED` mode and `{remainingBlocks}` for `BLOCK_BASED` mode.

## Command restrictions

Blocking commands is handled by its own system, with blacklist and whitelist modes.
See [Systems](Systems#command-blocking).

## API

The API can add or remove blocked worlds and regions at runtime:

```java
INewbieManager manager = NewbieAPI.getProvider();

manager.addBlockedWorld("world_the_end");
manager.removeBlockedWorld("world_the_end");

manager.addBlockedRegion("spawn");
manager.removeBlockedRegion("spawn");
```

See [Developer API](Developer-API).
