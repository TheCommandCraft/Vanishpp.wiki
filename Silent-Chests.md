# Silent Chests

When `silent-chests` is enabled, vanished players can open containers without any sound or animation being produced.

## Supported Containers

- Chests (single and double)
- Trapped Chests
- Barrels
- Shulker Boxes
- Ender Chests

## How It Works

When a vanished player opens a container, Vanish++ opens a **snapshot copy** of the inventory rather than the real container. This prevents the `Container.startOpen()` call entirely, meaning:

- No lid-opening animation
- No chest-open sound
- No "chest is open" indicator on other clients

When the player closes the container, any changes made to the snapshot are synced back to the real inventory.

## Configuration

```yaml
invisibility-features:
  silent-chests: true
```

## Permission

`vanishpp.silentchest` — players without this permission open containers normally even while vanished.
