# DiscordSRV Integration

Vanish++ registers as a native vanish hook in DiscordSRV, suppressing all Discord announcements for vanished players.

## What Is Suppressed

| Event | Suppressed |
| :--- | :--- |
| Join announcements | Yes |
| Quit announcements | Yes |
| Advancement announcements | Yes (via `AchievementMessagePreProcessEvent`) |
| Death announcements | Yes (via `DeathMessagePreProcessEvent`) |

Suppression applies even if a player reconnects while already vanished.

## Fake Join / Leave Messages

When a player vanishes or unvanishes, Vanish++ sends fake join/leave messages to Discord using DiscordSRV's own `sendJoinMessage()` / `sendLeaveMessage()` methods. This means the messages honour **all** of DiscordSRV's settings:

- Embed format
- Colors
- Player avatar
- Webhook configuration from `messages.yml`

The messages are indistinguishable from real join/quit events in Discord.

## Setup

No configuration required. The hook activates automatically when DiscordSRV is installed.
