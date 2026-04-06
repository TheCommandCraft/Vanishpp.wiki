# Setup Advisor

On every startup, Vanish++ scans the active configuration and warns you about potential problems before they cause silent failures.

## What It Checks

| Condition | Warning |
| :--- | :--- |
| `hooks.simple-voice-chat.enabled: true` but SimpleVoiceChat is not installed | Hook enabled but dependency missing |
| `hooks.essentials.simulate-join-leave: true` but EssentialsX is not installed | Hook enabled but dependency missing |
| Any message string contains a `%placeholder%` but PlaceholderAPI is not installed | PAPI placeholder used without PAPI |
| ProtocolLib is missing | Stealth features unavailable |

## Where Warnings Appear

- Printed to the **server console** on startup
- Shown in-chat to all players with `vanishpp.see` on their **next login**

This ensures you always know when your setup is incomplete, even if you're not reading the startup logs.

## Silencing Warnings

The ProtocolLib missing warning can be permanently silenced per-player:

```
/vignore
```

Other configuration warnings resolve automatically once the underlying issue is fixed (install the missing plugin, correct the config).
