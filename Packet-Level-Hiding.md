# Packet-Level Hiding

Vanish++ hooks into the server's network layer via ProtocolLib to intercept and suppress packets that would reveal a vanished player's existence. This is what separates it from basic vanish plugins.

> All features on this page require **ProtocolLib 5.3.0+**.

---

## Tab-Completion Scrubbing

When a normal player types a command and presses Tab, the server sends a list of matching player names. Vanish++ intercepts this packet and removes all vanished player names before it reaches the client.

This applies to:
- Chat tab-completion
- Vanilla command arguments (e.g. `/tell <tab>`)
- Plugin command arguments

Controlled by: `invisibility-features.hide-from-tab-complete: true`

---

## Server List Player Count

When a player hovers over the server in their multiplayer list, the server sends the current player count. Vanish++ adjusts this count to exclude vanished players.

If you are the only online player and you are vanished, the server shows **0 / 20** rather than **1 / 20**.

Controlled by: `vanish-appearance.adjust-server-list: true` and `vanish-effects.hide-from-server-list: true`

---

## Staff Glow Indicator

Vanished players render with a glowing outline visible **only to staff** with `vanishpp.see`. The glow metadata is injected per-packet for each staff player individually — non-staff clients never receive it.

Controlled by: `vanish-appearance.staff-glow: true`

---

## Staff Tab List View

Players with `vanishpp.see` see vanished players in the tab list as **gray, italicized** entries. Normal players see no entry at all.

---

## Packet Suppression

Vanish++ blocks the following outgoing packets for unauthorized clients:

| Packet | Purpose |
| :--- | :--- |
| `PLAYER_INFO` / `PLAYER_INFO_UPDATE` | Tab list presence |
| `SPAWN_ENTITY` / `NAMED_ENTITY_SPAWN` | Entity spawning on client |
| `ENTITY_METADATA` | Entity state (prevents glow leaking) |
| `ENTITY_EQUIPMENT` | Armor/item visibility |
| `ANIMATION` | Arm swing animations |
| `ENTITY_EFFECT` | Potion effect particles |
| `ENTITY_VELOCITY` | Movement vectors |
| `REL_ENTITY_MOVE` | Relative position updates |
| `ENTITY_LOOK` | Rotation updates |
| `ENTITY_TELEPORT` | Teleport packets |
| `ENTITY_HEAD_ROTATION` | Head tracking |
| `COLLECT` | Item pickup events (scrubs vanished names) |
| `SET_PASSENGERS` | Mount/unmount events |
| `SCOREBOARD_TEAM` | Team packets (removes vanished names) |

---

## Fake Join / Quit Messages

Rather than sending a real disconnect or connect packet, Vanish++ broadcasts a **fake translation packet** using the server's built-in join/quit translation keys. This means:

- German players see the message in German
- English players see it in English
- It is byte-for-byte identical to a real join/quit message

The real join/quit is suppressed before it reaches players. Controlled by:

```yaml
vanish-effects:
  hide-real-quit-messages: true
  hide-real-join-messages: true
  broadcast-fake-quit: true
  broadcast-fake-join: true
```

Custom fake messages can be set in `config.yml` under `messages.fake-join` and `messages.fake-quit`. Leave empty to use the server's native translation.
