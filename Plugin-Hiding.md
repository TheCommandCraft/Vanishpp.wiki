# Plugin Hiding

Vanish++ hides itself from `/plugins` (and `/pl`) for non-staff players.

## Behavior

- **Normal players** see a filtered plugin list with Vanish++ absent. Since 1.2.0 it looks exactly like the server's own `/plugins`: same groups (Paper and Bukkit plugins), order, colors and hover texts, and the counts are lowered by one
- **OPs and staff** see the full list plus a delayed interactive notification, with a button to temporarily unhide or permanently dismiss it via `/vack`

## Enabling / Disabling

> 📁 `plugins/Vanishpp/config.yml` → `hide-announcements.hide-from-plugin-list: false`  
> 🔧 In-game: `/vconfig hide-announcements.hide-from-plugin-list false`  
> 🔄 Apply: `/vreload`
