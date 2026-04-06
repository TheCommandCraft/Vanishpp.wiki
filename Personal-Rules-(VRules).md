# Personal Rules (VRules)

Personal rules let each vanished player fine-tune exactly what they can and cannot do while vanished. Rules persist across sessions.

## Usage

```
/vrules <rule> [true|false]
/vrules <player> <rule> [true|false]   (requires vanishpp.rules.others)
```

Running `/vrules` with no arguments opens the interactive menu with toggle buttons.

> **To change the default value of any rule for all players:**  
> 📁 `plugins/Vanishpp/config.yml` → `default-rules.<rule_name>`  
> 🔧 In-game: `/vconfig default-rules.can_break_blocks true`  
> 🔄 Apply: `/vreload`  
> Individual player overrides (set via `/vrules`) always take precedence over defaults.

---

## Rules Reference

### `can_break_blocks`
Whether the player can break blocks while vanished.

| | |
| :--- | :--- |
| **Default** | `false` |
| **Change default** | 📁 `config.yml` → `default-rules.can_break_blocks: true` |
| **Per-player** | `/vrules can_break_blocks true` |

---

### `can_place_blocks`
Whether the player can place blocks while vanished.

| | |
| :--- | :--- |
| **Default** | `false` |
| **Change default** | 📁 `config.yml` → `default-rules.can_place_blocks: true` |
| **Per-player** | `/vrules can_place_blocks true` |

---

### `can_interact`
Whether the player can interact with the world - chests, buttons, levers, villager trading.

| | |
| :--- | :--- |
| **Default** | `true` |
| **Change default** | 📁 `config.yml` → `default-rules.can_interact: false` |
| **Per-player** | `/vrules can_interact false` |

---

### `can_hit_entities`
Whether the player can deal damage to players or mobs.

| | |
| :--- | :--- |
| **Default** | `false` |
| **Change default** | 📁 `config.yml` → `default-rules.can_hit_entities: true` |
| **Per-player** | `/vrules can_hit_entities true` |

---

### `can_pickup_items`
Whether the player can pick up dropped items.

| | |
| :--- | :--- |
| **Default** | `false` |
| **Change default** | 📁 `config.yml` → `default-rules.can_pickup_items: true` |
| **Per-player** | `/vrules can_pickup_items true` |

---

### `can_drop_items`
Whether the player can drop items from their inventory.

| | |
| :--- | :--- |
| **Default** | `false` |
| **Change default** | 📁 `config.yml` → `default-rules.can_drop_items: true` |
| **Per-player** | `/vrules can_drop_items true` |

---

### `can_chat`
Whether the player can send chat messages without confirmation. When `false`, messages are held until confirmed with `/vchat confirm`.

| | |
| :--- | :--- |
| **Default** | `false` |
| **Change default** | 📁 `config.yml` → `default-rules.can_chat: true` |
| **Per-player** | `/vrules can_chat true` |

---

### `can_trigger_physical`
Whether the player triggers pressure plates, tripwires, farmland trampling, and turtle eggs.

| | |
| :--- | :--- |
| **Default** | `false` |
| **Change default** | 📁 `config.yml` → `default-rules.can_trigger_physical: true` |
| **Per-player** | `/vrules can_trigger_physical true` |

---

### `can_throw`
Whether the player can throw projectiles or use ranged weapons - snowballs, eggs, ender pearls, potions, bows, crossbows.

| | |
| :--- | :--- |
| **Default** | `false` |
| **Change default** | 📁 `config.yml` → `default-rules.can_throw: true` |
| **Per-player** | `/vrules can_throw true` |

---

### `mob_targeting`
Whether mobs can target and attack the vanished player. When `false`, mobs instantly lose the player as a target.

| | |
| :--- | :--- |
| **Default** | `false` |
| **Change default** | 📁 `config.yml` → `default-rules.mob_targeting: true` |
| **Per-player** | `/vrules mob_targeting true` |

---

### `spectator_gamemode`
Whether the player can use the Spectator Quick-Switch (double-tap Shift). Requires `vanishpp.spectator`.

| | |
| :--- | :--- |
| **Default** | `true` |
| **Change default** | 📁 `config.yml` → `default-rules.spectator_gamemode: false` |
| **Per-player** | `/vrules spectator_gamemode false` |
| **Disable globally** | 📁 `config.yml` → `vanish-gamemodes.enabled: false` |

---

### `show_notifications`
Whether the player sees action-bar warnings when a blocked action is attempted.

| | |
| :--- | :--- |
| **Default** | `true` |
| **Change default** | 📁 `config.yml` → `default-rules.show_notifications: false` |
| **Per-player** | `/vrules show_notifications false` |
