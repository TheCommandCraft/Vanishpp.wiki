# Flight Control

Vanish++ can automatically manage flight when a player vanishes or unvanishes.

## Configuration

```yaml
flight-control:
  vanish-enable-fly: true
  unvanish-disable-fly: true
```

### `vanish-enable-fly`

When `true`, flight is automatically enabled when a player vanishes. Requires `vanishpp.fly`.

### `unvanish-disable-fly`

When `true`, flight is automatically disabled when a player unvanishes.

Set to `false` if your server uses rank-based flight permissions (e.g. via LuckPerms or a rank plugin) — players who had flight before vanishing will retain it after unvanishing instead of being grounded unexpectedly.

## Resync on Respawn / World Change

Flight state is fully restored after:
- Death and respawn
- Nether/End portal transitions
- Gamemode changes (e.g. `/gamemode survival` while vanished no longer disables flight)
