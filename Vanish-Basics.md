# Vanish Basics

## Toggling Vanish

Run `/vanish` (or `/v`) to toggle your vanish state. Staff with `vanishpp.vanish.others` can target another player:

```
/vanish Notch
```

---

## What Happens When You Vanish

### Broadcast to Normal Players
A fake "Player left the game" message is sent using the server's **native translation packet** - indistinguishable from a real disconnect, and shown in each player's own language.

> **To customise the fake quit text:**  
> 📁 `plugins/Vanishpp/config.yml` → `messages.fake-quit`  
> 🔧 In-game: `/vconfig messages.fake-quit "&eStaff left."`  
> Leave empty (`""`) to use the server's native translation.

> **To disable the fake quit broadcast entirely:**  
> 📁 `plugins/Vanishpp/config.yml` → `vanish-effects.broadcast-fake-quit: false`  
> 🔧 In-game: `/vconfig vanish-effects.broadcast-fake-quit false`

### Your State
- Invisible to players without `vanishpp.see`
- Flight enabled (requires `vanishpp.fly`) - see [[Flight Control]]
- Night vision applied (requires `vanishpp.nightvision`)
- God mode active - no damage, no hunger
- You always count as asleep, so you never block the night from being skipped, and the sleep message leaves you out (1.2.0+)
- Action bar shows a vanish indicator
- A bossbar reminds you that you're vanished (`bossbar.enabled`)

### Mobs
Mobs never target, attack or follow you, and mobs that were already chasing you lose interest right away. Mobs also never turn their heads toward you: Vanish++ replaces their look-at-player behavior with a copy that works exactly like vanilla (same range and timing per mob) but skips vanished players. A few mobs with their own AI (villagers, piglins, foxes) can still glance at you from about 2 blocks away.

> **To change the action bar text:**  
> 📁 `plugins/Vanishpp/config.yml` → `vanish-appearance.action-bar.text`  
> 🔧 In-game: `/vconfig vanish-appearance.action-bar.text "&cYou are HIDDEN"`  

> **To disable the action bar indicator:**  
> 📁 `plugins/Vanishpp/config.yml` → `vanish-appearance.action-bar.enabled: false`  
> 🔧 In-game: `/vconfig vanish-appearance.action-bar.enabled false`

### Staff View
Players with `vanishpp.see` see you with `[VANISHED]` in front of your tab name and `[V]` in front of your nametag (`vanish-appearance.tab-prefix` / `nametag-prefix`). Both go in front of the prefixes you already have from teams, TAB or other plugins, and only staff get them: your real team, scoreboard and tab name on the server never change. Vanished players also render with a staff-only glowing outline (requires ProtocolLib).

> **To disable the staff glow:**  
> 📁 `plugins/Vanishpp/config.yml` → `vanish-appearance.staff-glow: false`  
> 🔧 In-game: `/vconfig vanish-appearance.staff-glow false`

---

## What Happens When You Unvanish

- Real join message suppressed
- Fake "Player joined the game" message broadcast to normal players
- All vanish effects removed
- Flight disabled (configurable - see [[Flight Control]])

> **To customise the fake join text:**  
> 📁 `plugins/Vanishpp/config.yml` → `messages.fake-join`  
> 🔧 In-game: `/vconfig messages.fake-join "&eStaff joined."`

> **To disable the fake join broadcast:**  
> 📁 `plugins/Vanishpp/config.yml` → `vanish-effects.broadcast-fake-join: false`  
> 🔧 In-game: `/vconfig vanish-effects.broadcast-fake-join false`

---

## Joining Already Vanished

If you were vanished when you left, you join vanished again: the vanish state is stored and survives restarts and, on a network, server switches. No permission is needed for this.

To always join vanished, turn on auto-vanish with [`/vautovanish`](Commands#vautovanish) (needs `vanishpp.vanish`). Since 1.2.0, if you left visible and auto-vanish put you back in vanish, a short notice tells you why, with buttons to unvanish, turn auto-vanish off, or hide the notice for good.

---

## Chat Confirmation

If `prevent-accidental-chat` is enabled, typing in chat while vanished holds the message and prompts:

```
[Vanish++] Your message is held. Run /vchat confirm to send it.
```

> **To enable/disable chat confirmation:**  
> 📁 `plugins/Vanishpp/config.yml` → `invisibility-features.prevent-accidental-chat`  
> 🔧 In-game: `/vconfig invisibility-features.prevent-accidental-chat false`

---

## Staff Notifications

When a player vanishes or unvanishes, other staff with `vanishpp.see` are notified in chat.

> **To disable staff notifications:**  
> 📁 `plugins/Vanishpp/config.yml` → `messages.staff-notify.enabled: false`  
> 🔧 In-game: `/vconfig messages.staff-notify.enabled false`
