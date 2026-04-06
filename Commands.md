# Commands

All commands support tab-completion. Players without the required permission receive a vanilla-style "Unknown command" response to prevent plugin discovery.

---

## `/vanish [player]`
**Aliases:** `/v`, `/sv`
**Permission:** `vanishpp.vanish` | `vanishpp.vanish.others` *(for targeting others)*

Toggles vanish state for yourself or another player. When vanished:
- A fake quit message is broadcast to normal players
- You become invisible, intangible, and undetectable
- Flight is enabled automatically (configurable)

When unvanishing:
- A fake join message is broadcast
- All vanish effects are removed

---

## `/vrules [player] <rule> [true|false]`
**Aliases:** `/vanishrules`, `/vsettings`
**Permission:** `vanishpp.rules` | `vanishpp.rules.others` *(for targeting others)*

Configures per-player vanish behavior rules. See [[Personal Rules (VRules)]] for the full list of rules and their effects.

**Examples:**
```
/vrules can_break_blocks true
/vrules Notch mob_targeting true
```

---

## `/vscoreboard`
**Aliases:** `/vsb`
**Permission:** `vanishpp.scoreboard`

Toggles the vanish sidebar scoreboard on or off. See [[Vanish Scoreboard]] for full details.

---

## `/vlist`
**Aliases:** `/vanishlist`
**Permission:** `vanishpp.list`

Shows an interactive list of all currently vanished players. Each name is clickable - hovering shows the player's vanish level and world, clicking runs `/vanish <player>` to unvanish them instantly.

---

## `/vconfig <key> [value]`
**Aliases:** `/vanishconfig`
**Permission:** `vanishpp.config`

Edit any `config.yml` setting directly in-game. Changes apply immediately without a reload.

**Examples:**
```
/vconfig invisibility-features.god-mode true
/vconfig vanish-appearance.tab-prefix "&c[ADMIN] "
```

---

## `/vperms <player> <permission> <set|remove|get>`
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

Reloads `config.yml`, `scoreboards.yml`, and all language files. Also resyncs all currently vanished players' effects.

---

## `/vhelp [command]`
**Aliases:** `/vanishhelp`
**Permission:** `vanishpp.help`

Opens the interactive in-game help menu. Pass a command name for detailed help on that specific command.

---

## `/vignore [player]`
**Aliases:** `/vanishignore`
**Permission:** `vanishpp.ignorewarning` | `vanishpp.ignorewarning.others`

Permanently silences the ProtocolLib missing warning shown on startup and join.

---

## `/vchat confirm`
**Aliases:** `/vanishchat`
**Permission:** `vanishpp.chat`

Confirms and sends a pending chat message when `prevent-accidental-chat` is enabled. See [[Vanish Basics#Chat Confirmation]].
