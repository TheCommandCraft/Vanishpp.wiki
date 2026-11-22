# TAB Plugin Integration

Vanish++ works with [TAB by NEZNAMY](https://github.com/NEZNAMY/TAB) without any setup, and it doesn't need TAB for anything.

## How It Works *(since 1.2.1)*

Vanish++ never changes TAB's prefixes or anyone's team. Staff who can see a vanished player get the vanish prefixes **in front of** whatever TAB shows:

| Where | What staff see | Everyone else |
| :--- | :--- | :--- |
| Above the head | `[V] ` + TAB's nametag prefix, color and suffix | The vanished player isn't there at all |
| Tab list | `[VANISHED] ` + TAB's tab name (prefix, name, suffix) | The vanished player isn't listed |

When the player unvanishes, staff see TAB's normal prefixes again. If TAB changes a prefix while the player is vanished (a rank change, an animation), the vanish prefix stays in front of the new one.

This is done in the packets each staff member receives, so it works the same for TAB, LuckPerms-based formats, EssentialsX nicknames, `/team` prefixes or any other plugin that uses teams or tab names, and it works with or without ProtocolLib. It needs Paper (not Spigot).

> **Change the prefixes:**  
> 📁 `plugins/Vanishpp/config.yml` → `vanish-appearance.tab-prefix` and `vanish-appearance.nametag-prefix`  
> 🔧 In-game: `/vconfig vanish-appearance tab-prefix "&7[V] "`  
> Leave a prefix empty to turn it off.

## Incognito names

With TAB installed, an incognito alias (`/vincognito`) is shown through TAB's API, so it isn't overwritten by TAB.

## Before 1.2.1

Older versions set the vanish prefix through TAB's API, which **replaced** TAB's own prefix (for example a rank) while the player was vanished, and put vanished players in a separate scoreboard team, which took them off their own team. Update to keep both.

## Standard Metadata

Vanish++ sets the standard Bukkit `vanished` metadata on vanished players. Most tab plugins (CMI, TAB, custom scripts) detect and respect it.
