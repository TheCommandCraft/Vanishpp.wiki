# Personal Rules (VRules)

Personal rules let each vanished player fine-tune exactly what they can and cannot do while vanished. Rules are stored per-player and persist across sessions.

## Usage

```
/vrules <rule> [true|false]
/vrules <player> <rule> [true|false]   (requires vanishpp.rules.others)
```

Running `/vrules` with no arguments opens the interactive rule menu showing all current values with toggle buttons.

---

## Rules Reference

### `can_break_blocks`
**Default:** `false`

Whether the player can break blocks while vanished. When `false`, attempting to break a block is cancelled and a warning is shown (if `show_notifications` is enabled).

---

### `can_place_blocks`
**Default:** `false`

Whether the player can place blocks while vanished.

---

### `can_interact`
**Default:** `true`

Whether the player can interact with the world — opening chests, pressing buttons, pulling levers, trading with villagers, etc. Setting this to `false` blocks all right-click interactions with blocks and entities.

---

### `can_hit_entities`
**Default:** `false`

Whether the player can deal damage to players or mobs while vanished. When `false`, all attacks are cancelled.

---

### `can_pickup_items`
**Default:** `false`

Whether the player can pick up dropped items. When `false`, items pass through the player without being collected.

---

### `can_drop_items`
**Default:** `false`

Whether the player can drop items from their inventory while vanished.

---

### `can_chat`
**Default:** `false`

Whether the player can send chat messages while vanished. When `false`, messages are intercepted and the player is prompted to confirm with `/vchat confirm`. This works alongside `prevent-accidental-chat` in `config.yml`.

---

### `can_trigger_physical`
**Default:** `false`

Whether the player triggers physical block interactions — pressure plates, tripwires, farmland trampling, turtle egg crushing. When `false`, the player walks over all of these without any effect.

---

### `can_throw`
**Default:** `false`

Whether the player can throw projectiles or use ranged weapons — snowballs, eggs, ender pearls, splash/lingering potions, bows, crossbows. When `false`, all throwing and shooting is blocked.

---

### `mob_targeting`
**Default:** `false`

Whether mobs can target and attack the vanished player. When `false`, mobs that attempt to target the player immediately lose them. Mobs that were already targeting the player before vanish also lose their target instantly.

---

### `spectator_gamemode`
**Default:** `true`

Whether the player can use the [[Spectator Quick-Switch]] feature (double-tap Shift to enter/exit Spectator mode while vanished). Requires `vanishpp.spectator`.

---

### `show_notifications`
**Default:** `true`

Whether the player receives action-bar warning messages when a blocked action is attempted (e.g., "Action Blocked: Cannot break blocks while vanished"). Set to `false` to suppress these warnings.

---

## Default Values

Default rule values for all players are set in `config.yml` under `default-rules`. Individual player overrides are stored in the database and take precedence.

```yaml
default-rules:
  can_break_blocks: false
  can_place_blocks: false
  can_hit_entities: false
  can_pickup_items: false
  can_drop_items: false
  can_trigger_physical: false
  can_interact: true
  can_throw: false
  can_chat: false
  mob_targeting: false
  show_notifications: true
  spectator_gamemode: true
```
