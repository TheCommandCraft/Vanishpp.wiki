# Statusbot Integration

Vanish++ hides vanished players from [Statusbot](https://modrinth.com/plugin/discord-statusbot) (the Discord bot that shows your server status and online players).

> **No configuration required.** The hook activates automatically when Statusbot is installed alongside Vanish++ (1.1.9 or newer).

---

## What Is Hidden

| Where | Hidden |
| :--- | :--- |
| Bot status (e.g. "3 players online") | ✅ Yes |
| `$amount-of-players$` and `$player-list$` in embeds | ✅ Yes |
| Join / leave messages | ✅ Yes |

When a player vanishes or unvanishes, Vanish++ sends a fake leave/join message through Statusbot, so it looks like they actually left or joined. This follows the same `broadcast-fake-quit` / `broadcast-fake-join` settings as the fake chat messages - see [[Vanish Basics]].

---

## Compatibility

Statusbot has no API, so Vanish++ hooks into its internals. This is tested with **Statusbot 24.0**.

If a Statusbot update changes something the hook relies on, Vanish++ logs a warning on startup and leaves Statusbot untouched - nothing breaks, vanished players just show up in Statusbot again until Vanish++ is updated. If you see the warning, please [create an issue](https://github.com/TheCommandCraft/Vanishpp/issues).

> Placeholders from PlaceholderAPI (`$%...%$` in Statusbot embeds) are resolved by PlaceholderAPI, not by this hook. Use `%vanishpp_visible_online%` and `%vanishpp_visible_player_list%` there - see [[PlaceholderAPI]].
