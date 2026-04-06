# Plugin Hiding

Vanish++ hides itself from the `/plugins` (or `/pl`) command output for non-staff players.

## Behavior

- **Normal players** see a filtered plugin list with Vanish++ removed
- **OPs and staff** see the full list, plus a delayed interactive notification informing them the feature is active

The notification includes a button to temporarily unhide the plugin or to acknowledge and permanently dismiss the notice using `/vack`.

## Configuration

```yaml
hide-announcements:
  hide-from-plugin-list: true
```

Set to `false` to disable and show Vanish++ in `/plugins` for everyone.
