# DiscordSRV Integration

Vanish++ registers as a native vanish hook in DiscordSRV, suppressing all Discord announcements for vanished players.

> **No configuration required.** The hook activates automatically when DiscordSRV is installed alongside Vanish++.

---

## What Is Suppressed

| Event | Suppressed |
| :--- | :--- |
| Join announcements | ✅ Yes |
| Quit announcements | ✅ Yes |
| Advancement announcements | ✅ Yes |
| Death announcements | ✅ Yes |

Suppression applies even if a player reconnects while already vanished.

---

## Fake Join / Leave Messages

When a player vanishes or unvanishes, Vanish++ sends fake join/leave messages to Discord using DiscordSRV's own `sendJoinMessage()` / `sendLeaveMessage()` methods. This means the messages honour **all** of your DiscordSRV settings - embed format, colours, player avatar, and webhook configuration.

The messages are indistinguishable from real join/quit events in Discord.

> **To customise the fake message format**, edit your **DiscordSRV** config (`plugins/DiscordSRV/messages.yml`), not Vanishpp's config. Vanish++ calls DiscordSRV's own message methods, so your DiscordSRV formatting applies automatically.

---

## Fake Message Text (Optional Override)

You can set custom fake join/quit text in Vanish++'s own config if you want to override what players see **in Minecraft chat** (not Discord):

📁 **File:** `plugins/Vanishpp/config.yml`

```yaml
messages:
  fake-join: ""    # Leave empty to use Minecraft's native "X joined the game" translation
  fake-quit: ""    # Leave empty to use Minecraft's native "X left the game" translation
```

🔧 **In-game:** `/vconfig messages.fake-join "&e{player} joined."` (or leave blank for native)  
🔄 **Apply:** `/vreload`

---

## Enabling / Disabling Fake Broadcast in Minecraft Chat

📁 **File:** `plugins/Vanishpp/config.yml`

```yaml
vanish-effects:
  broadcast-fake-quit: true    # Send fake quit message when vanishing
  broadcast-fake-join: true    # Send fake join message when unvanishing
```

🔧 **In-game:** `/vconfig vanish-effects.broadcast-fake-quit false`  
🔄 **Apply:** `/vreload`

---

## Suppressing Real Join / Quit Messages

📁 **File:** `plugins/Vanishpp/config.yml`

```yaml
vanish-effects:
  hide-real-quit-messages: true    # Block the real quit message when vanishing
  hide-real-join-messages: true    # Block the real join message when unvanishing
```

🔧 **In-game:** `/vconfig vanish-effects.hide-real-quit-messages false`  
🔄 **Apply:** `/vreload`
