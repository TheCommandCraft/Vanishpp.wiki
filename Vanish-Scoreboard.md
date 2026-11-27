# Vanish Scoreboard

A fully configurable sidebar shown automatically to vanished players with real-time server and player information.

> 📁 Layout configured in: `plugins/Vanishpp/scoreboards.yml`  
> 📁 On/off switch in: `plugins/Vanishpp/config.yml`  
> 🔄 Reload with `/vreload` - no restart needed.

---

## Toggling

```
/vanishscoreboard   (alias: /vsb)
```

**Permission:** `vanishpp.scoreboard`

---

## Enabling / Disabling

> **Master switch:**  
> 📁 `plugins/Vanishpp/config.yml` → `scoreboard.enabled: false`  
> 🔧 In-game: `/vconfig scoreboard.enabled false`

> **Auto-show on vanish:**  
> 📁 `plugins/Vanishpp/config.yml` → `scoreboard.auto-show-on-vanish: false`  
> 🔧 In-game: `/vconfig scoreboard.auto-show-on-vanish false`  
> Turning the scoreboard off with `/vsb` is remembered: it stays off on later vanishes (and on other servers with MySQL storage) until you turn it on again with `/vsb`.

---

## Changing the Title

> 📁 `plugins/Vanishpp/scoreboards.yml` → `title: "&8[ &7Vanish&f++ &8]"`  
> Edit the value and run `/vreload`.

---

## Changing Lines

> 📁 `plugins/Vanishpp/scoreboards.yml` → `lines:`  
> Add, remove, or reorder lines freely. Use any built-in placeholder or PlaceholderAPI placeholder.  
> Run `/vreload` to apply.

---

## Update Speed

> **Timer refresh rate (non-position values):**  
> 📁 `plugins/Vanishpp/scoreboards.yml` → `update-interval: 1` *(ticks - 20 = 1 second)*

> **Real-time coordinate updates on movement:**  
> 📁 `plugins/Vanishpp/scoreboards.yml` → `movement-update: true` *(requires ProtocolLib)*

> **Minimum time between movement refreshes:**  
> 📁 `plugins/Vanishpp/scoreboards.yml` → `movement-cooldown: 100` *(milliseconds - 80–150ms recommended)*

---

## Timezone

> 📁 `plugins/Vanishpp/scoreboards.yml` → `timezone: "Europe/Berlin"`  
> Use any IANA timezone ID, or `"default"` to follow the server's system timezone.

---

## Built-in Placeholders

### Coordinates & World
| Placeholder | Description |
| :--- | :--- |
| `%x%` `%y%` `%z%` | Block coordinates |
| `%direction%` | Compass direction (N/NE/E/SE/S/SW/W/NW) |
| `%biome%` | Current biome name |
| `%world%` | World name |

### Player
| Placeholder | Description |
| :--- | :--- |
| `%player%` | Username |
| `%displayname%` | Display name / nickname |
| `%ping%` | Latency in ms |
| `%gamemode%` | Current gamemode |
| `%health%` / `%max_health%` | HP values |
| `%food%` | Food level (0–20) |
| `%armor%` | Armor points (0–20) |
| `%level%` / `%vanish_level%` | Vanish level |

### Server
| Placeholder | Description |
| :--- | :--- |
| `%tps%` | TPS with color coding |
| `%tps_raw%` | TPS plain number |
| `%online%` / `%max_players%` | Player counts |
| `%vanished_count%` | Currently vanished players |
| `%memory_used%` / `%memory_max%` | JVM memory |
| `%entities%` / `%chunks%` | World entity/chunk counts |

### Time
| Placeholder | Description |
| :--- | :--- |
| `%time%` | Current time (HH:mm) |
| `%date%` | Current date (dd/MM/yyyy) |

PlaceholderAPI placeholders also work in any line if PAPI is installed.

---

## Column Auto-Alignment

Lines containing `|` are automatically padded so the separator aligns on every line - no manual spacing needed.
