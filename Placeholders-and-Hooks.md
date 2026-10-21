# Placeholders and Hooks

## PlaceholderAPI

PlaceholderAPI is optional. Install it if a scoreboard, tab list, chat plugin, or another plugin needs
osNewbie values.

| Placeholder | Output |
| --- | --- |
| `%osnewbie_remaining_protection_time%` | Remaining protection time, or the configured expired text. |
| `%osnewbie_protection_is_active%` | Configured active/inactive protection text. |
| `%osnewbie_protection_type%` | `TIME_BASED` or `BLOCK_BASED`. |
| `%osnewbie_blocks_broken%` | Blocks the player has broken. |
| `%osnewbie_blocks_needed%` | Total blocks required to end protection. |
| `%osnewbie_blocks_remaining%` | Blocks still needed to end protection. |
| `%osnewbie_block_progress%` | Block progress in `broken/needed` form. |

The text returned by the first two comes from `PlaceholderAPI.placeholderSettings` in the active
language file, so you can localize it.

The block placeholders return values in both protection modes, but they are only meaningful while
`protectionType` is `BLOCK_BASED`.

## WorldGuard

WorldGuard is required for `REGION` restrictions.

```yaml
restrictionSettings:
  Enabled: true
  settings:
    - Name: "Spawn Region"
      Type: "REGION"
      Values:
        - "spawn"
```

Without WorldGuard, world restrictions still work; region checks do not. Install WorldGuard before
enabling `REGION` entries.

## Vault

Vault is used for group duration setups when your permission plugin exposes groups through Vault.
Enable the group duration system and define your ranks:

```yaml
Systems:
  groupDurationSystem: true
```

See [Systems](Systems#group-durations).

## Folia

osNewbie supports Folia. Scheduling goes through a platform-aware scheduler, so region-based threading
is handled internally.

If your own plugin calls osNewbie, keep using Bukkit/Folia-safe scheduling on your side, especially from
async code or region-specific code.
