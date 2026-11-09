# Troubleshooting

## Plugin does not start

Check:

- Java is 21 or newer.
- The jar is in the server `plugins` folder.
- The console does not show YAML syntax errors.
- The database connects. A failed database init disables the plugin on purpose.

## A system does nothing

Every system is off by default and has two switches:

```yaml
Systems:
  Enabled: true
  blockCommandSystem: true
```

Check both. `Systems.Enabled: false` disables every system regardless of the individual toggles. Then
check the system's own file under `Systems/`.

## A blocked command still runs

Work through these in order:

1. Is `Systems.Enabled` and `blockCommandSystem` set to `true`?
2. Does the player actually have active protection? The system only applies while protection is running.
3. Does the player hold `bypassPermission`? Operators hold every permission by default.
4. Is the command spelled the way the server registers it? `/tpa` and `/essentials:tpa` are the same
   command, and `matchAliases: true` covers both plus every alias.
5. If the permission was granted or revoked while the player was online, have them rejoin or run
   `/osnewbie reload`. Bypass is cached per session.

If the player is told the command is blocked and it still runs, another plugin is un-cancelling the
event. Leave `usePacketInterception: true` so the command is dropped before any plugin can see it.

See [Systems](Systems#command-blocking).

## Whitelist mode locked players out

In `WHITELIST` mode every command that is not listed is blocked, including auth commands. Add the ones
your players need:

```yaml
blockMode: WHITELIST
blockedCommand:
  - "/login"
  - "/register"
  - "/spawn"
```

Admins holding `bypassPermission` are unaffected, so you can still fix the list if you lock yourself
out.

## Region restrictions do not work

Check:

- WorldGuard is installed and enabled.
- The restriction entry uses `Type: "REGION"`.
- The region ID in `Values` matches the WorldGuard region ID.
- `restrictionSettings.Enabled` is `true`.

## World restrictions do not work

Check:

- The world name in `Values` matches the actual Bukkit world name.
- The restriction entry uses `Type: "WORLD"`.
- `restrictionSettings.Enabled` is `true`.

## Protected players still take damage

`protectByPlayers` and `protectByMobs` only cover entity damage. Environmental causes are controlled by
`blockedDamageCauses`. In the default `B` (blacklist) mode, everything listed in `blacklistCauses` still
hurts the player. Remove a cause from that list to block it.

See [Restrictions](Restrictions#environmental-damage-causes).

## Explosion damage will not turn back on

Explosions are tied to the combat toggles, not to `blockedDamageCauses`. Adding `BLOCK_EXPLOSION` or
`ENTITY_EXPLOSION` to `blacklistCauses` has no effect while either `protectByPlayers` or
`protectByMobs` is enabled.

See [Restrictions](Restrictions#explosions).

## Players ride into restricted areas

Vehicle movement is checked, and the vehicle is pushed back at the border. If it is not happening,
confirm `restrictionSettings.Enabled` is `true` and that the entry matches the world or region the
player is entering.

Note that a player already standing inside a restricted area when protection starts is not removed from
it. The checks only stop them crossing in.

## The action bar keeps getting overwritten

Enable packet interception:

```yaml
generalSettings:
  actionBarSettings:
    usePacketInterception: true
```

## Commands have the wrong names

Check `commands.yml`:

- `commandName` controls the main command label.
- `commandAliases` controls aliases.
- `subCommandName` controls the default subcommand name.
- `subCommandNameLocaleNames` controls locale-specific names.

Restart the server after changing command names or aliases. A reload is not enough, because commands
register at startup.

## Config changes did not apply

`/osnewbie reload` re-reads `config.yml`, language files, `sounds.yml`, database settings, and the system
files. Command registration is the exception and needs a restart.

If a new key is missing from your file entirely, check the console on startup: the updater reports what
it merged, and your previous file is copied to `plugins/osNewbie/oldFiles/` when the version changes.

## Storage does not connect

For MySQL:

- Check host, port, database, username, and password.
- Check that the database server accepts remote connections if it is not local.
- Check whether `useSSL` and `allowPublicKeyRetrieval` match your MySQL setup.

For SQLite and YAML:

- Check that the server can write to the `plugins/osNewbie` folder.
- Check that no external process locks the database or data file.

## Particles hurt performance

Raise `refreshRate` and lower `particleAmount` first. `maximumMSPT` already skips particles while the
server is running slow, so lowering it makes the system back off sooner.

## Players cannot pick up items dropped by others (Paper / UniverseSpigot)

In older versions prior to 1.9.6, osNewbie called Bukkit's native `Item#setOwner(UUID)`. On Paper and UniverseSpigot 26+, this sets Mojang's native NBT `Owner` tag, permanently locking the item to the thrower even if `preventItemPickup` was set to `false`.

Update to **osNewbie 1.9.6 or newer**. In 1.9.6+, the native `setOwner` lock has been completely removed in favor of PDC metadata, and setting `preventItemPickup: false` completely bypasses osNewbie item listeners.

## Existing players received protection on first install (or did not receive it)

osNewbie 1.9.6 introduced two configuration settings under `generalSettings` in `config.yml`:

- `protectExistingPlayersOnFirstInstall`: Set to `false` (default) on existing production servers so established players logging in for the first time after plugin installation do not receive newbie protection. Set to `true` if you recently wiped your server and want all players to receive protection.
- `firstJoinDetection`: Set to `BUKKIT` (default) to check vanilla player data and first login timestamps, or `DATABASE` to check whether an osNewbie record exists in your database.

## What to include in a bug report

- osNewbie version
- Server software and version
- Java version
- Storage type
- Relevant config section
- Full console error
- Steps to reproduce
