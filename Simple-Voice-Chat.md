# Simple Voice Chat Integration

Vanish++ integrates with [Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat) to isolate vanished players from proximity voice chat.

## Behavior

When a player vanishes, they are isolated in voice chat:
- They cannot hear other players in proximity chat
- Other players cannot hear them

When they unvanish, they rejoin the normal voice chat group.

## Enabling / Disabling

> **Enable the integration:**  
> 📁 `plugins/Vanishpp/config.yml` → `hooks.simple-voice-chat.enabled: true`  
> 🔧 In-game: `/vconfig hooks.simple-voice-chat.enabled true`  
> 🔄 Apply: `/vreload`

> **Disable voice isolation without disabling the hook:**  
> 📁 `plugins/Vanishpp/config.yml` → `hooks.simple-voice-chat.isolate-vanished-players: false`  
> 🔧 In-game: `/vconfig hooks.simple-voice-chat.isolate-vanished-players false`  
> 🔄 Apply: `/vreload`

Full config block for reference:

```yaml
hooks:
  simple-voice-chat:
    enabled: true
    isolate-vanished-players: true
```

> The Setup Advisor will warn on startup if `enabled: true` but Simple Voice Chat is not installed.

## Setup

No additional setup required beyond the config above. The hook activates automatically when Simple Voice Chat is installed.
