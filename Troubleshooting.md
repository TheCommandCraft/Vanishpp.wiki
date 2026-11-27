# Troubleshooting

Start with `/vinfo`. It shows your Vanish++ version and whether an update is available, and many problems below are already fixed in a newer version.

---

## Players can't see each other after someone vanishes

**Console shows:** `Failed to scrub PLAYER_INFO packet, cancelling for safety: null`

Fixed in **1.1.10**. Older versions dropped tab-list packets when used with ProtocolLib 5.3.0 or 5.4.0, so players disappeared for each other. Update Vanish++. Ops don't notice this bug because they can see vanished players anyway, so test with a normal player.

## Vanish++ doesn't load on Paper 1.20.6

**Console shows:** `Unsupported API version 1.21`

Fixed in **1.1.11**. Update Vanish++.

## ProtocolLib

ProtocolLib is optional. Without it, vanishing still works, but the packet-level extras are off (tab-completion scrubbing, server list count, staff glow, live scoreboard coordinates). See [[Packet-Level Hiding]].

- Use a ProtocolLib build that supports your Minecraft version. ProtocolLib 5.4.0 runs on 1.20.6 up to 26.3. For the newest Minecraft versions, the ProtocolLib dev builds are usually ahead.
- `Version (MC: ...) has not yet been tested! Proceed with caution.` comes from ProtocolLib itself, not from Vanish++.
- To hide the "ProtocolLib is not installed" reminder: `/vignore`.

## "SimpleVoiceChat is NOT installed" warning

Versions before 1.2.2 showed this warning on every server without Simple Voice Chat. Since 1.2.2 the setting is `auto`: the hook is on only when Simple Voice Chat is installed, so there is no warning and nothing to change. If you add Simple Voice Chat later, vanished players are protected right away and admins get a one-time notice with a **[Turn off]** button.

## `/vanish` runs another plugin's vanish

Hub and essentials plugins (DeluxeHub, EssentialsX, CMI) can register `/vanish` or `/v` before Vanish++. Since 1.2.2 Vanish++ takes its commands back once every plugin has loaded and logs it, for example `Took /vanish, /v from DeluxeHub`. The other plugin's command stays reachable as `/deluxehub:vanish`. To leave the other plugin in charge, set `commands.take-over-conflicts: false`.

## A player can see vanished staff

Players with `vanishpp.see` can see vanished players, and **ops have it by default**. Test with a non-op account. To control which staff can see which, use [[Layered Permissions (Vanish Levels)]].

## Mobs still react to vanished players

Mobs never target or attack vanished players, and mobs that use look-at-player goals never look at them. A few mobs use their own AI instead (villagers, piglins, foxes, and the wandering trader's "interact" look), and they can still glance at a vanished player standing within about 2 blocks. This is a known limitation.

## No update notifications

- `update-checker.enabled` must be `true`.
- With `notify-mode: PERMISSION`, the player needs `vanishpp.update` (ops have it).
- With `notify-mode: LIST`, only names in `notify-list` are notified.

See [[Update Checker]].

## "DB DOWNGRADE" warning

You started an older Vanish++ on a MySQL/PostgreSQL database last used by a newer version. Database writes are paused to protect your data. The easiest fix is to update Vanish++ again. Otherwise see [`/vdowngrade`](Commands#vdowngrade).

## Still stuck?

Open an issue on [GitHub](https://github.com/TheCommandCraft/Vanishpp/issues). Please include:
- the output of `/vinfo` and `/version`
- your ProtocolLib version (`/version ProtocolLib`), if installed
- what you expected and what happened instead
- the console log around the error
