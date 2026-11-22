# Installation

## Requirements

- Java 21 or newer
- A Paper, Folia or Purpur server running Minecraft 1.20.6 – 26.3 (Spigot and Bukkit work too, with fewer features: Paper's mob AI, some events and the `[V]` / `[VANISHED]` prefixes staff see aren't available there)
- ProtocolLib *(recommended - needed for the packet-level stealth features)*, in a version that supports your Minecraft version. 5.4.0 runs on 1.20.6 – 26.3.
- Velocity networks: also put `vanishpp-velocity` on the proxy, see [[Proxy Plugin Compatibility]]

## Steps

1. Download the latest `vanishpp-x.x.x.jar` from [Modrinth](https://modrinth.com/plugin/vanish-plus-plus)
2. Place the JAR in your server's `plugins/` folder
3. Start or restart your server
4. The plugin generates its configuration files automatically on first run

No configuration is required to get started. Everything works out of the box.

## Verifying Installation

Run `/vinfo` or `/vhelp` in-game, or check the console for:

```
[Vanishpp] Vanish++ v1.x.x enabled.
```

## Optional: ProtocolLib

ProtocolLib unlocks the full stealth feature set:

- Tab-completion scrubbing
- Server list player count adjustment
- Staff glow indicator
- Real-time scoreboard coordinate updates

Without ProtocolLib the plugin still works, but these features are unavailable. The plugin will warn you on startup and in-game - you can silence this permanently with `/vignore`.

## Updating

Replace the old JAR with the new one and restart. The plugin automatically migrates your `config.yml` and language files to the new format - your customizations are preserved. `/vinfo` tells you when an update is available.

Something not working? See [[Troubleshooting]].
