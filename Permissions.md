# Permissions

All permissions default to **OP**. Assign them via your permission plugin (LuckPerms, etc.) or via `/vperms`.

## Wildcard

| Permission | Description |
| :--- | :--- |
| `vanishpp.*` | Grants all permissions below |

## Core

| Permission | Description |
| :--- | :--- |
| `vanishpp.vanish` | Toggle your own vanish state |
| `vanishpp.vanish.others` | Toggle vanish state for other players |
| `vanishpp.see` | See other vanished players |
| `vanishpp.list` | Use `/vlist` |
| `vanishpp.help` | Use `/vhelp` |
| `vanishpp.reload` | Use `/vreload` |
| `vanishpp.config` | Use `/vconfig` |
| `vanishpp.manageperms` | Use `/vperms` |
| `vanishpp.update` | Receive update notifications |

## Rules

| Permission | Description |
| :--- | :--- |
| `vanishpp.rules` | Use `/vrules` on yourself |
| `vanishpp.rules.others` | Use `/vrules` on other players |

## Vanish Features

| Permission | Description |
| :--- | :--- |
| `vanishpp.fly` | Automatically gain flight when vanishing. Required since 1.2.0: without it, vanishing gives no flight (flight from other plugins is left alone) |
| `vanishpp.nightvision` | Automatically gain night vision when vanishing |
| `vanishpp.silentchest` | Open containers silently |
| `vanishpp.chat` | Send chat messages while vanished |

No hunger, mob targeting, raids, sculk sensors and trampling are not permissions: they are set for everyone with the [`invisibility-features`](Configuration-Reference#invisibility-features) options and per player with [[Personal Rules (VRules)]]. The permissions `vanishpp.nohunger`, `vanishpp.notarget`, `vanishpp.no-raid`, `vanishpp.no-sculk`, `vanishpp.no-trample`, `vanishpp.join-vanished`, `vanishpp.pickup` and `vanishpp.pickup.others` never did anything and were removed in 1.2.1.

## Tools & Admin

| Permission | Default | Description |
| :--- | :--- | :--- |
| `vanishpp.vanish.bulk` | op | `/vanish all` and `/vanish world` |
| `vanishpp.history` | op | View the vanish audit log (`/vhistory`) |
| `vanishpp.stats` | op | View your own vanish statistics (`/vstats`) |
| `vanishpp.stats.others` | op | View vanish statistics of other players |
| `vanishpp.admin` | op | Admin dashboard (`/vadmin`) and `/vdowngrade` |
| `vanishpp.wand` | op | Get the vanish toggle wand (`/vwand`) |
| `vanishpp.changelog` | op | In-game changelog (`/vchangelog`) |
| `vanishpp.zone` | op | Create and manage no-vanish zones (`/vzone`) |
| `vanishpp.zone.bypass` | false | Not forced to unvanish inside no-vanish zones |
| `vanishpp.incognito` | op | Incognito mode (`/vincognito`) |
| `vanishpp.incognito.others` | op | Toggle incognito for other players |
| `vanishpp.invsee` | op | Shift-right-click a player while vanished to view their inventory |
| `vanishpp.invsee.modify` | op | Change the inventory you're viewing |

**Reserved, no effect yet:** `vanishpp.vanish.timed`, `vanishpp.combat.bypass` and `vanishpp.ratelimit.bypass` belong to features that aren't implemented yet (timed vanish, anti-combat vanish, vanish rate limit). Setting them does nothing for now.

## Spectator

| Permission | Description |
| :--- | :--- |
| `vanishpp.spectator` | Use double-shift to toggle Spectator mode while vanished |
| `vanishpp.spectator.bypass` | Stay in Spectator mode after unvanishing (not forced back) |

## Scoreboard

| Permission | Description |
| :--- | :--- |
| `vanishpp.scoreboard` | Use `/vanishscoreboard` (`/vsb`) and see the vanish scoreboard |
| `vanishpp.scoreboard.bypass` | Prevent the scoreboard from auto-showing on vanish |

## Warnings

| Permission | Description |
| :--- | :--- |
| `vanishpp.ignorewarning` | Silence the ProtocolLib missing warning for yourself |
| `vanishpp.ignorewarning.others` | Silence it for other players |

---

## LuckPerms Context

If LuckPerms is installed (Paper *or* Velocity), Vanish++ registers a `vanishpp:vanished` context — `true`/`false` — so you can condition permissions/groups on whether a player is currently vanished, without a hard-coded permission node.

```
/lp user <player> permission set some.permission true vanishpp:vanished=true
```

- Works identically on Paper and on the Velocity proxy (added in 1.1.9) — a condition set on one evaluates consistently on the other, since the proxy sources its own copy from the same cross-server vanish state the rest of Vanish++ already keeps in sync.
- Updates live: the context flips the instant a player vanishes/unvanishes, no relog needed.
- Optional — if LuckPerms isn't installed, this is skipped entirely and nothing else is affected.

---

## Managing Without a Permission Plugin

Use the built-in `/vperms` command:

```
/vperms <player> <permission> set
/vperms <player> <permission> remove
/vperms <player> <permission> get
```

Permissions are stored in `permissions.yml` and respected on every login.
