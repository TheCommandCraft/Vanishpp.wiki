# TAB Plugin Integration

Vanish++ has a native hook for [TAB by NEZNAMY](https://github.com/NEZNAMY/TAB), automatically displaying the vanish prefix in the tab list without any manual placeholder configuration.

## How It Works

When a player vanishes, Vanish++ calls the TAB API directly to set the prefix on that player's tab entry. When they unvanish, the prefix is removed. No configuration in TAB's own config files is required.

## Setup

No setup required. As long as TAB is installed and loaded before Vanish++, the hook activates automatically.

## Multi-Stage Prefix Application

The vanish prefix is applied at 2, 20, and 60 ticks after join. This catches cases where TAB's async pipeline overrides the prefix at different stages after login.

## Fallback — Without TAB

If TAB is not installed, Vanish++ falls back to the Bukkit Scoreboard Team system for the tab prefix.

> **Change the fallback tab prefix:**  
> 📁 `plugins/Vanishpp/config.yml` → `vanish-appearance.tab-prefix: "&7[VANISHED] "`  
> 🔧 In-game: `/vconfig vanish-appearance.tab-prefix "&7[V] "`  
> 🔄 Apply: `/vreload`

## Standard Metadata Fallback

Even without TAB, Vanish++ sets the standard Bukkit `vanished` metadata on vanished players. Most tab plugins (CMI, TAB, custom skripts) automatically detect and respect this metadata.
