# Vanish Scoreboard

The vanish scoreboard is a fully configurable sidebar shown automatically to vanished players. It provides real-time server and player information without leaving the game.

## Toggling

```
/vscoreboard   (alias: /vsb)
```

Requires `vanishpp.scoreboard`. The scoreboard can also be toggled with this command while already vanished.

### Auto-Show

By default the scoreboard appears automatically when you vanish and hides when you unvanish. Configure this in `config.yml`:

```yaml
scoreboard:
  enabled: true
  auto-show-on-vanish: true
```

Set `auto-show-on-vanish: false` if you prefer to toggle it manually. Players with `vanishpp.scoreboard.bypass` never get the auto-show behavior (useful for servers with their own scoreboard plugin).

---

## Configuration

Scoreboard layout is configured in `scoreboards.yml`. Reload with `/vreload` — no restart needed.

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

update-interval: 1       # ticks between refreshes (20 = 1 second)
movement-update: true    # update coordinates instantly on movement (requires ProtocolLib)
movement-cooldown: 100   # minimum ms between movement-triggered refreshes
timezone: "default"      # IANA timezone ID, e.g. "Europe/Berlin", or "default" for system
```

### Column Auto-Alignment

Lines containing a `|` separator are automatically padded so the separator aligns on every line — regardless of label length. No manual spacing needed.

### Score Number Hiding

The numbers normally shown on the right side of the sidebar are hidden using Paper's `NumberFormat.blank()` API for a clean look.

---

## Built-in Placeholders

### Coordinates & World

| Placeholder | Description |
| :--- | :--- |
| `%x%` | Block X coordinate |
| `%y%` | Block Y coordinate |
| `%z%` | Block Z coordinate |
| `%direction%` | Compass direction (N / NE / E / SE / S / SW / W / NW) |
| `%biome%` | Current biome name |
| `%world%` | World name |

### Player

| Placeholder | Description |
| :--- | :--- |
| `%player%` | Username |
| `%displayname%` | Display name (e.g. nickname) |
| `%ping%` | Latency in ms |
| `%gamemode%` | Survival / Creative / Adventure / Spectator |
| `%health%` | Current HP |
| `%max_health%` | Maximum HP |
| `%food%` | Food level (0–20) |
| `%armor%` | Armor points (0–20) |
| `%level%` | Vanish level |
| `%vanish_level%` | Vanish level (alias) |

### Server

| Placeholder | Description |
| :--- | :--- |
| `%tps%` | TPS with color (green ≥18 / yellow ≥15 / red below) |
| `%tps_raw%` | TPS plain number |
| `%online%` | Online player count |
| `%max_players%` | Server max player slots |
| `%vanished_count%` | Number of currently vanished players |
| `%memory_used%` | JVM used memory (e.g. 512MB) |
| `%memory_max%` | JVM max memory |
| `%entities%` | Entity count in your current world |
| `%chunks%` | Loaded chunk count in your current world |

### Time

| Placeholder | Description |
| :--- | :--- |
| `%time%` | Current time (HH:mm) |
| `%date%` | Current date (dd/MM/yyyy) |

PlaceholderAPI placeholders (e.g. `%player_health%`) are also supported if PlaceholderAPI is installed.

---

## Real-Time Coordinate Updates

When `movement-update: true` and ProtocolLib is installed, coordinates update the instant you move — not on the next tick. This works by listening to outgoing movement packets. The `movement-cooldown` setting (in ms) prevents excessive refreshes.

If ProtocolLib is not available, coordinates update on the normal `update-interval` timer instead.
