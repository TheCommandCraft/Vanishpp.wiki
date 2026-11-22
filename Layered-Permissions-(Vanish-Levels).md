# Layered Permissions (Vanish Levels)

Vanish++ supports a vanish level system that controls which staff can see each other while vanished.

## How It Works

Every vanished player has a **vanish level** (default: 1). A player can only see another vanished player if their **see level** is equal to or greater than the target's **vanish level**.

| Vanisher Level | Can be seen by see level... |
| :--- | :--- |
| 1 | 1+ |
| 5 | 5+ |
| 10 | 10+ |

This lets you create tiers - for example, senior admins vanish at level 10 and are invisible to junior mods vanishing at level 1.

Since 1.2.0 the same rule covers everything that could give a higher-level player away: join and vanish notices, vanished chat, the tab list, `/vlist`, `/vhistory`, placeholders and voice chat.

## Enabling / Disabling

> 📁 `plugins/Vanishpp/config.yml` → `permissions.layered-permissions-enabled: true`  
> 🔧 In-game: `/vconfig permissions.layered-permissions-enabled false`  
> 🔄 Apply: `/vreload`

Set to `false` to disable the system - all vanished players are visible to all staff with `vanishpp.see`.

## Defaults

> **Set the default vanish level for all players:**  
> 📁 `plugins/Vanishpp/config.yml` → `permissions.default-vanish-level: 1`  
> 🔧 In-game: `/vconfig permissions.default-vanish-level 1`  
> 🔄 Apply: `/vreload`

> **Set the default see level:**  
> 📁 `plugins/Vanishpp/config.yml` → `permissions.default-see-level: 1`  
> 🔧 In-game: `/vconfig permissions.default-see-level 1`  
> 🔄 Apply: `/vreload`

> **Set the maximum allowed level:**  
> 📁 `plugins/Vanishpp/config.yml` → `permissions.max-level: 100`  
> 🔧 In-game: `/vconfig permissions.max-level 100`  
> 🔄 Apply: `/vreload`

## Setting a Player's Level

Use `/vperms` or your permission plugin to assign level-specific permissions:

```
vanishpp.level.<number>        # Sets vanish level
vanishpp.see.level.<number>    # Sets see level
```

**Example:** A player with `vanishpp.level.10` vanishes at level 10. A player with `vanishpp.see.level.10` can see level-10 vanished players.

```
/vperms Notch vanishpp.level.10 set
/vperms Notch vanishpp.see.level.10 set
```

## Scoreboard Display

The `%level%` and `%vanish_level%` placeholders in the [[Vanish Scoreboard]] show the player's current vanish level.
