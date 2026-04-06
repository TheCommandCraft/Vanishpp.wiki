# Spectator Quick-Switch

The Spectator Quick-Switch lets vanished players instantly enter and exit Spectator mode by double-tapping Shift — no commands needed.

## How It Works

1. While vanished, **double-tap Shift** → enter Spectator mode
2. **Double-tap Shift again** → return to your exact previous gamemode (Survival, Creative, or Adventure)

The transition is instant and silent.

## Requirements

- Player must be vanished
- Permission: `vanishpp.spectator`
- Rule `spectator_gamemode` must be `true` for that player (default: `true`)
- Master switch `vanish-gamemodes.enabled: true` in `config.yml`

## Unvanishing While in Spectator

If a player unvanishes while in Spectator mode, they are automatically forced back to their previous gamemode. This prevents accidental exposure of Spectator mode to normal players.

Players with `vanishpp.spectator.bypass` are exempt from this forced restore — they remain in Spectator mode after unvanishing.

## Disabling Per-Player

```
/vrules spectator_gamemode false
```

This disables the feature for that specific player without affecting others.

## Disabling Globally

In `config.yml`:

```yaml
vanish-gamemodes:
  enabled: false
```

When `false`, no player can use the quick-switch regardless of permission or rule.

## Feedback

When entering or exiting Spectator mode via this feature, a 3-second action bar message is shown. This message is not overwritten by the normal vanish status bar for its full duration.
