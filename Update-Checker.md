# Update Checker

Vanish++ automatically checks Modrinth for new versions on startup and periodically in the background.

## Behavior

- Checks for updates on startup
- Re-checks every hour without requiring a restart
- Notifies staff with `vanishpp.update` in-game when a new version is available

## Configuration

```yaml
update-checker:
  enabled: true
  modrinth-id: "vanishpp"
  notify-mode: "PERMISSION"   # PERMISSION or LIST
  notify-list: []             # used when notify-mode is LIST
```

### `notify-mode: PERMISSION`
Any online player with `vanishpp.update` is notified.

### `notify-mode: LIST`
Only players whose usernames are in `notify-list` are notified, regardless of permissions.

## Disabling

Set `enabled: false` to disable all update checks.
