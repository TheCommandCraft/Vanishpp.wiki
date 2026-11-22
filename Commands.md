# Commands

All commands support tab-completion. Players without the required permission receive a vanilla-style "Unknown command" response to prevent plugin discovery.

---

## `/vanish`
**Usage:** `/vanish [player] [reason]`  
**Aliases:** `/v`, `/sv`
**Permission:** `vanishpp.vanish` | `vanishpp.vanish.others` *(for targeting others)*

Toggles vanish state for yourself or another player. When vanished:
- A fake quit message is broadcast to normal players
- You become invisible, intangible, and undetectable
- Flight is enabled automatically (configurable)

When unvanishing:
- A fake join message is broadcast
- All vanish effects are removed

An optional `[reason]` is recorded in the audit log and shown to staff via hover or `/vhistory`.

**Bulk vanish** (needs `vanishpp.vanish.bulk`):
```
/vanish all [reason]      — vanish every online player who isn't vanished yet
/vanish world [reason]    — vanish every player in the world you're standing in
```

**Version info:** `/vanish version` or `/vanish info` shows the same as [`/vinfo`](#vinfo).

---

## `/vrules`
**Usage:** `/vrules [player] <rule> [true|false] [seconds]`  
**Aliases:** `/vanishrules`, `/vsettings`
**Permission:** `vanishpp.rules` | `vanishpp.rules.others` *(for targeting others)*

Configures per-player vanish behavior rules. Omit `[seconds]` for a permanent change; include it for a timed rule that reverts automatically. See [[Personal Rules (VRules)]] for the full list.

**Presets:**
```
/vrules preset save <name>     — save current rules as a named preset
/vrules preset load <name>     — apply a saved preset
/vrules preset list            — list saved presets
/vrules preset delete <name>   — delete a preset
```

**Examples:**
```
/vrules can_break_blocks true
/vrules Notch mob_targeting true 60
/vrules preset save patrol
```

---

## `/vanishscoreboard`
**Aliases:** `/vsb`
**Permission:** `vanishpp.scoreboard`

Toggles the vanish sidebar scoreboard on or off. See [[Vanish Scoreboard]] for full details.

---

## `/vlist`
**Aliases:** `/vanishlist`
**Permission:** `vanishpp.list`

Shows an interactive list of all currently vanished players. Each name is clickable — hovering shows the player's vanish level and world, clicking runs `/vanish <player>` to unvanish them instantly.

---

## `/vspec`
**Usage:** `/vspec <player|stop>`  
**Permission:** `vanishpp.spectator` and `vanishpp.vanish`

Quick-spectate a specific player. Teleports you to them in Spectator mode. Use `/vspec stop` to return to your previous location and gamemode.

```
/vspec Notch        — begin spectating Notch
/vspec stop         — return to previous location and gamemode
```

---

## `/vfollow`
**Usage:** `/vfollow <player|stop>`  
**Permission:** `vanishpp.spectator`

Lock your camera to silently follow another player. A HUD indicator shows the active target. Stops automatically if the target disconnects. You must be vanished to use this command.

```
/vfollow Notch      — begin following Notch
/vfollow stop       — release camera lock
```

---

## `/vhistory`
**Usage:** `/vhistory [player]`  
**Permission:** `vanishpp.history`

Displays the vanish/unvanish audit log — timestamps, executor, and reason. Without a player argument shows server-wide history.

---

## `/vautovanish`
**Usage:** `/vautovanish [player] [on|off]`  
**Aliases:** `/vav`
**Permission:** `vanishpp.vanish` (`vanishpp.vanish.others` for other players)

Toggles automatic vanish on join for a player, or sets it with `on`/`off`. When enabled, the player is vanished the instant they connect. Persisted in storage — survives restarts and server switches.

*Since 1.2.0,* if you left visible and auto-vanish put you back in vanish, a short notice tells you why when you join. Its buttons unvanish you, turn auto-vanish off, or hide the notice for good (`/vack auto_vanish`).

---

## `/vstats`
**Usage:** `/vstats [player]`  
**Permission:** `vanishpp.stats`

Shows vanish time statistics: total vanish time, session count, and longest session. Omit the player argument to see your own stats.

---

## `/vadmin`
**Permission:** `vanishpp.admin`

Opens the in-game dashboard GUI showing all currently vanished players, their active rules, vanish duration, and quick-action buttons.

---

## `/vwand`
**Permission:** `vanishpp.wand`

Gives a Blaze Rod vanish wand. Right-clicking with it toggles your vanish state. Feature can be disabled in `config.yml`.

---

## `/vzone`
**Usage:** `/vzone <create|delete|list|reload>`  
**Permission:** `vanishpp.zone`

Manage no-vanish zones — radius-based areas where vanishing/unvanishing is blocked (or forced).

```
/vzone create <name> [radius]   — create a zone at your location
/vzone delete <name>            — remove a zone
/vzone list                     — list all configured zones
/vzone reload                   — reload zones from config
```

---

## `/vincognito`
**Usage:** `/vincognito [player] [fakename]`  
**Permission:** `vanishpp.incognito`

Enable fake name mode for a player while vanished. Their display name and tab list entry are replaced with `[fakename]`. Omit the fake name to disable.

```
/vincognito TCC Notch           — TCC appears as "Notch"
/vincognito TCC                 — disable incognito for TCC
```

---

## `/vconfig`
**Usage:** `/vconfig <section> ... <option> [value]` or `/vconfig gui`  
**Aliases:** `/vanishconfig`
**Permission:** `vanishpp.config`

Edit any `config.yml` setting directly in-game. Changes apply immediately without a reload.

*Since 1.2.1,* each argument is one level of the config, and Tab only offers the options of the current level, so you can browse the settings: `/vconfig ` → `hooks` → `simple-voice-chat` → `enabled` → `true`/`false`. A section on its own (`/vconfig hooks simple-voice-chat`) lists its options, and an option without a value shows its current value. The dotted form (`/vconfig hooks.simple-voice-chat.enabled false`) still works and is the only form on older versions.

Text values may contain spaces; put them in quotes to keep leading or trailing spaces. Storage settings and `permissions.layered-permissions-enabled` ask for confirmation with a clickable button (or add `--confirm`). Passwords, webhook URLs and authorization values are never suggested by Tab.

**Examples:**
```
/vconfig invisibility-features god-mode true
/vconfig vanish-appearance tab-prefix "&c[ADMIN] "
/vconfig hooks simple-voice-chat vanished-can-hear-others true
/vconfig gui
```

---

## `/vperms`
**Usage:** `/vperms <player> <permission> <set|remove|get>`  
**Permission:** `vanishpp.manageperms`

Manage Vanish++ permissions for players without needing a separate permission plugin. Stored in `permissions.yml`.

**Examples:**
```
/vperms Notch vanishpp.vanish set
/vperms Notch vanishpp.fly remove
/vperms Notch vanishpp.see get
```

---

## `/vreload`
**Aliases:** `/vanishreload`
**Permission:** `vanishpp.reload`

Reloads `config.yml`, `scoreboards.yml`, and all language files. Also resyncs all currently vanished players' effects and reinitializes the storage backend (so storage type changes take effect without a restart).

---

## `/vhelp`
**Usage:** `/vhelp [command]`  
**Aliases:** `/vanishhelp`
**Permission:** `vanishpp.help`

Opens the interactive in-game help menu. Pass a command name for detailed help on that specific command. *Since 1.2.1,* the menu has a [Wiki] button, and each command's help page has one that opens that command's wiki page.

---

## `/vignore`
**Usage:** `/vignore [player]`  
**Aliases:** `/vanishignore`
**Permission:** `vanishpp.ignorewarning` | `vanishpp.ignorewarning.others`

Permanently silences the ProtocolLib missing warning shown on startup and join.

---

## `/vinfo`
**Aliases:** `/vanish version`, `/vanish info`
**Permission:** `vanishpp.vanish`

Shows the running Vanish++ version, whether an update is available (with a click-to-download link to the exact Modrinth version) and where to get help. Players without the permission get the normal "Unknown command" message, so the plugin stays hidden.

---

## `/vchangelog`
**Permission:** `vanishpp.changelog`

Shows a short in-game summary of recent changes. The full changelog is on [GitHub](https://github.com/TheCommandCraft/Vanishpp/blob/main/CHANGELOG.md) and Modrinth.

---

## `/vdowngrade`
**Usage:** `/vdowngrade <info|allow|reset [confirm]>`  
**Permission:** `vanishpp.admin`

Only for MySQL/PostgreSQL storage, and only needed after a **downgrade**. If the database was last used by a newer Vanish++ version, all database writes are paused so the older version can't damage the newer data, and staff get a warning.
- `info` - shows which version last wrote the data and what's stored
- `allow` - lets this older version write to the database anyway
- `reset confirm` - **deletes all** Vanish++ data in the database and starts fresh

The safest fix is usually to update Vanish++ back to the newer version instead.

---

## `/vack`
**Usage:** `/vack <type>`  
Internal. Used by the clickable buttons in some notifications to hide them, for example `/vack auto_vanish` for the auto-vanish join notice. You don't need to run it yourself.

---

## `/vchat`
**Usage:** `/vchat confirm`  
**Aliases:** `/vanishchat`
**Permission:** `vanishpp.chat`

Confirms and sends a pending chat message when `prevent-accidental-chat` is enabled. See [[Vanish Basics#Chat Confirmation]].
