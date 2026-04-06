# Vanish Basics

## Toggling Vanish

Run `/vanish` (or `/v`) to toggle your vanish state. Staff with `vanishpp.vanish.others` can target another player:

```
/vanish Notch
```

## What Happens When You Vanish

### Broadcast to Normal Players
- Your real quit message is suppressed
- A fake "Player left the game" message is sent using the server's **native translation packet** — it is indistinguishable from a real disconnect and appears in the player's own language

### Your State
- You become fully invisible to players without `vanishpp.see`
- Flight is enabled (requires `vanishpp.fly`)
- Night vision is applied (requires `vanishpp.nightvision`)
- God mode is active — no damage, no hunger
- The action bar shows `You are currently VANISHED`

### Staff View
- Players with `vanishpp.see` still see you in the tab list as a gray, italicized entry
- Staff see a glowing outline around you (requires ProtocolLib + `vanish-appearance.staff-glow: true`)

## What Happens When You Unvanish

- Your real join message is suppressed
- A fake "Player joined the game" message is broadcast
- All vanish effects are removed
- Flight is disabled (unless `unvanish-disable-fly: false` in config)

## Joining Already Vanished

Players with `vanishpp.join-vanished` will automatically vanish on login if they were vanished when they last left the server.

## Chat Confirmation

If `prevent-accidental-chat` is enabled in `config.yml`, typing in chat while vanished blocks the message and prompts you to confirm:

```
[Vanish++] Your message is held. Run /vchat confirm to send it.
```

This prevents accidentally revealing your presence. Requires `vanishpp.chat`.

## Staff Notifications

When a player vanishes or unvanishes, other staff with `vanishpp.see` are notified in chat. Toggle this under `messages.staff-notify.enabled` in `config.yml`.
