# Scoreboard Configuration

The scoreboard layout is defined in `plugins/Vanishpp/scoreboards.yml`.

> 📁 Edit: `plugins/Vanishpp/scoreboards.yml`  
> 🔄 Apply: `/vreload`

See [[Vanish Scoreboard]] for the full placeholder reference and feature explanation.

## Full Default Configuration

```yaml
title: "&8[ &7Vanish&f++ &8]"

lines:
  - "&8&m                     "
  - " &7World  &8| &f%world%"
  - " &7TPS    &8| %tps%"
  - " &7Online &8| &f%online%&8/&f%max_players%  &7(&f%vanished_count% &7hidden&8)"
  - "&8&m                     "
  - " &7X &f%x%  &7Y &f%y%  &7Z &f%z%"
  - " &7Dir    &8| &f%direction%"
  - " &7Biome  &8| &f%biome%"
  - "&8&m                     "
  - " &7Ping   &8| &f%ping%&7ms"
  - " &7Health &8| &f%health%&8/&7%max_health%"
  - " &7Food   &8| &f%food%&8/&720"
  - " &7Armor  &8| &f%armor%"
  - "&8&m                     "
  - " &7Time   &8| &f%time%  &7%date%"

update-interval: 1
movement-update: true
movement-cooldown: 100
timezone: "default"
```

## Settings

> **Change the update interval (ticks):**  
> 📁 `plugins/Vanishpp/scoreboards.yml` → `update-interval: 1`  
> 🔄 Apply: `/vreload`

> **Enable/disable movement-triggered updates:**  
> 📁 `plugins/Vanishpp/scoreboards.yml` → `movement-update: true`  
> 🔄 Apply: `/vreload`

> **Set the movement update cooldown (milliseconds):**  
> 📁 `plugins/Vanishpp/scoreboards.yml` → `movement-cooldown: 100`  
> 🔄 Apply: `/vreload`

> **Set the timezone for `%time%` and `%date%`:**  
> 📁 `plugins/Vanishpp/scoreboards.yml` → `timezone: "Europe/Berlin"`  
> 🔄 Apply: `/vreload`

## Tips

- Use `&8&m                     ` for a strikethrough divider line
- Lines with `|` are auto-padded for alignment - no manual spacing needed
- Use `&` color codes or MiniMessage tags
- PlaceholderAPI placeholders work in any line if PAPI is installed
- `timezone` accepts any IANA timezone ID: `UTC`, `America/New_York`, `Europe/Berlin`, `Asia/Tokyo`, etc.
- `movement-cooldown` of 80–150ms is a good balance between responsiveness and CPU load
