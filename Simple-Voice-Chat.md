# Simple Voice Chat Integration

Vanish++ filters [Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat) audio so a vanished player can't be given away by their voice or background noise.

## Who hears whom

| Speaker | Listener | Hears them? |
| :--- | :--- | :--- |
| Vanished | Player who can't see vanished players | **No** |
| Vanished | Staff who can see them (`vanishpp.see`, ops, and a high enough [[see level\|Layered Permissions (Vanish Levels)]]) | Yes |
| Vanished | Another vanished player who can see them | Yes |
| Visible | Vanished player | Only staff who can see the vanished player, unless `vanished-can-hear-others` is on |
| Visible | Visible | Yes, as normal |

This applies to proximity chat and to voice chat groups. If a vanished player joins a group, group members who can't see them don't hear them either.

## Let vanished players hear everyone *(1.2.1+)*

By default a vanished player only hears players who can see them. Turn this on to let vanished staff listen to everyone nearby. Visible players still can't hear the vanished player.

> 📁 `plugins/Vanishpp/config.yml` → `hooks.simple-voice-chat.vanished-can-hear-others: true`  
> 🔧 In-game: `/vconfig hooks simple-voice-chat vanished-can-hear-others true`  
> Applies within half a second, no restart needed.

**How to test it:** use a vanished player A and a visible player B **without** `vanishpp.see` (not an op), standing next to each other. When B talks, A hears B only while the option is `true`. When A talks, B never hears A.

## Enabling / Disabling

*Since 1.2.2* the setting is `auto` by default: the hook is on whenever Simple Voice Chat is installed and does nothing without it. When Simple Voice Chat is found, admins get one short notice with a **[Turn off]** button. `true` does the same without the notice, `false` turns it off. Configs from before 1.2.2 that still had the old default `true` are changed to `auto` once.

> 📁 `plugins/Vanishpp/config.yml` → `hooks.simple-voice-chat.enabled: false`  
> 🔧 In-game: `/vconfig hooks simple-voice-chat enabled false`  
> Turning it off applies right away. Turning it back on needs a server restart.

With the hook off, Vanish++ doesn't filter voice chat at all, and a vanished player can be heard in groups.

Full config block for reference:

```yaml
hooks:
  simple-voice-chat:
    enabled: auto
    vanished-can-hear-others: false
```

> **`isolate-vanished-players` was removed in 1.2.1.** Isolation is always on while the hook is enabled, and Vanish++ removes the old line from your config. Turning it off could only reveal vanished players in voice chat groups: for proximity chat, the voice chat client can't play the voice of a player it can't see anyway.


## Setup

Nothing beyond the config above. The hook activates automatically when Simple Voice Chat is installed.

If the voice chat icon stays crossed out for everyone, the problem is Simple Voice Chat's own connection, not Vanish++: its voice traffic uses **UDP** (port `24454` by default, or the game port with `port=-1` in `voicechat-server.properties`), and that port has to be open and forwarded.
