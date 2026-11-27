# Configuration Reference

All settings live in `plugins/Vanishpp/config.yml`. Edit them in-game with [`/vconfig`](Commands#vconfig), for example `/vconfig hooks simple-voice-chat enabled false` (one argument per level; Tab shows the options of each level), or edit the file and reload with `/vreload`.

---

## language

```yaml
language: en-us
```

Which language file to use for all messages, GUI text and scoreboard labels. Ships with `en-us` and `zh-cn`. See [[Languages]].

`config-version` (below it) is used for automatic migrations. Don't change it.

---

## messages

```yaml
messages:
  fake-join: ""         # Fake join message shown when unvanishing. Empty = native translation.
  fake-quit: ""         # Fake quit message shown when vanishing. Empty = native translation.
  staff-notify:
    enabled: true       # Notify staff when a player's vanish state changes.
```

---

## vanish-appearance

```yaml
vanish-appearance:
  tab-prefix: "&7[VANISHED] "     # Staff only, in front of the player's own tab name. Empty = off.
  nametag-prefix: "&7[V] "        # Staff only, in front of the player's own nametag prefix. Empty = off.
  action-bar:
    enabled: true
    text: "&bYou are currently VANISHED"
  adjust-server-list: true        # Exclude vanished players from the server list count.
  staff-glow: true                # Glowing outline for vanished players (staff only, requires ProtocolLib).
```

---

## vanish-gamemodes

```yaml
vanish-gamemodes:
  enabled: true            # Master switch for the Spectator Quick-Switch feature.
  default-spectator: true  # Switch to spectator mode automatically when vanishing.
```

---

## flight-control

```yaml
flight-control:
  vanish-enable-fly: true       # Enable flight automatically on vanish.
  unvanish-disable-fly: true    # Disable flight automatically on unvanish.
                                # Set false if players have rank-based fly permissions.
```

---

## chat-format

```yaml
chat-format:
  vanished-player-format: "%prefix%&7%player%: %message%"
```

How vanished players appear in chat to those who can see them. Supports `%prefix%`, `%player%`, `%message%`.

---

## invisibility-features

```yaml
invisibility-features:
  god-mode: true                  # Invincible while vanished.
  prevent-potion-effects: true    # Block splash/lingering potions from hitting vanished players.
  night-vision: true              # Auto night vision while vanished.
  disable-mob-targeting: true     # Mobs cannot target vanished players.
  disable-hunger: true            # No hunger loss while vanished.
  silent-chests: true             # Open containers silently.
  ignore-projectiles: true        # Projectiles pass through vanished players.
  prevent-raid-trigger: true      # Cannot trigger village raids.
  prevent-sculk-sensors: true     # Cannot activate sculk sensors.
  prevent-trample: true           # Cannot trample farmland or turtle eggs.
  hide-from-tab-complete: true    # Removed from tab-completion (requires ProtocolLib).
  prevent-sleeping: true          # Cannot sleep in beds while vanished.
  prevent-entity-interact: true   # Cannot ride horses or interact with entities.
  prevent-accidental-chat: true   # Chat messages require /vchat confirm.
  invsee-shift-click: true        # Shift-right-click a player to view their inventory (needs vanishpp.invsee).
```

---

## vanish-effects

```yaml
vanish-effects:
  hide-from-server-list: true      # Remove from server list player sample.
  hide-real-quit-messages: true    # Suppress the real quit message on vanish.
  hide-real-join-messages: true    # Suppress the real join message on unvanish.
  broadcast-fake-quit: true        # Send fake quit message when vanishing.
  broadcast-fake-join: true        # Send fake join message when unvanishing.
  disable-block-triggering: true   # Prevent pressure plates and buttons triggering.
```

---

## hide-announcements

```yaml
hide-announcements:
  death-messages: true          # Hide death messages for vanished players.
  advancements: true            # Hide advancement announcements for vanished players.
  hide-from-plugin-list: true   # Hide Vanish++ from /plugins for non-staff.
```

---

## default-rules

Default values for [[Personal Rules (VRules)]] applied to all players without individual overrides.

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

---

## hooks

```yaml
hooks:
  simple-voice-chat:
    enabled: auto                    # Only players who can see a vanished player hear them. auto: on when SVC is installed (1.2.2+).
    vanished-can-hear-others: false  # 1.2.1+: vanished players also hear visible players.
  essentials:
    simulate-join-leave: false    # Use EssentialsX custom join/quit messages.
```

See [[Simple Voice Chat]]. `isolate-vanished-players` was removed in 1.2.1: isolation is always on while the hook is enabled.

---

## storage

See [[Storage]] for full setup instructions.

```yaml
storage:
  type: "YAML"      # YAML, MYSQL, or POSTGRESQL
  mysql:
    host: "localhost"
    port: 3306
    database: "vanishpp"
    username: "root"
    password: ""
    use-ssl: false
    pool-size: 10
  redis:
    enabled: false
    host: "localhost"
    port: 6379
    password: ""
```

---

## scoreboard

```yaml
scoreboard:
  enabled: true
  auto-show-on-vanish: true
```

See [[Scoreboard Configuration]] for layout and placeholders.

---

## update-checker

```yaml
update-checker:
  enabled: true
  notify-mode: "PERMISSION"   # PERMISSION or LIST
  notify-list: []
  show-beta: true             # also notify about beta versions
  show-alpha: true            # also notify about alpha versions
  notify-level: "feature"     # 1.2.0+: feature, security or critical
```

See [[Update Checker]]. The old `modrinth-id` option was removed in 1.1.9.1, the checker now always uses the project's fixed Modrinth ID.

---

## proxy

*(1.2.0+)* Only for Paper servers behind a Velocity proxy. See [[Proxy Plugin Compatibility#velocity-setup]].

```yaml
proxy:
  enabled: false     # true on every backend behind Velocity; restart Paper after changing it
  server-name: ""    # optional backend name; otherwise the server IP and port are used
```

---

## bossbar

```yaml
bossbar:
  enabled: true
  title: "&7[Vanished]"
  color: "BLUE"     # BLUE, GREEN, PINK, PURPLE, RED, WHITE, YELLOW
  style: "SOLID"    # SOLID, SEGMENTED_6, SEGMENTED_10, SEGMENTED_12, SEGMENTED_20
```

A bossbar shown only to the vanished player as a reminder that they're vanished.

---

## webhook

```yaml
webhook:
  enabled: false
  urls: []
  payload-template: '{"player":"{player}","action":"{action}","reason":"{reason}","server":"{server}","timestamp":"{timestamp}"}'
  auth-header: ""
```

Sends an HTTP POST to every URL in `urls` when someone vanishes or unvanishes. Variables: `{player}`, `{uuid}`, `{action}`, `{reason}`, `{server}`, `{timestamp}`. `auth-header` is sent as the `Authorization` header if set (for example `Bearer mytoken`).

---

## vanish-wand

```yaml
vanish-wand:
  enabled: true
  material: "BLAZE_ROD"
  display-name: "&6✦ Vanish Wand"
```

The item given by `/vwand`. Right-clicking it toggles vanish.

---

## incognito

```yaml
incognito:
  fake-names: ["Steve", "Alex", ...]
```

Names picked at random by `/vincognito` when no name is given. Each must be a valid Minecraft name (16 characters max).

---

## vanish-history

```yaml
vanish-history:
  enabled: true        # record vanish/unvanish events for /vhistory
  retention-days: 30   # delete older entries; 0 keeps them forever
```

Old entries are cleaned up in the background every minute.

## Removed options

`afk-auto-vanish`, `anti-combat-vanish`, `vanish-rate-limit`, `timed-vanish`, `staff-sounds` and `world-rules` never did anything and were removed in 1.2.0. `hooks.simple-voice-chat.isolate-vanished-players` was removed in 1.2.1. Vanish++ removes it from your config automatically; the others can be deleted by hand.

---

## commands

```yaml
commands:
  take-over-conflicts: true
```

| Key | Default | Description |
| :--- | :--- | :--- |
| `take-over-conflicts` | `true` | *Since 1.2.2.* When another plugin (DeluxeHub, EssentialsX, CMI) registered `/vanish`, `/v` or another Vanish++ command first, Vanish++ takes it back once every plugin has loaded and logs which plugin had it. The other plugin's command stays reachable as `/<plugin>:<command>`. `false` leaves them alone. |

---

## permissions

```yaml
permissions:
  layered-permissions-enabled: true
  default-vanish-level: 1
  default-see-level: 1
  max-level: 100
```

See [[Layered Permissions (Vanish Levels)]].
