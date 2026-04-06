# Silent Chests

Vanished players can open containers without producing any animation or sound.

## Supported Containers

- Chests (single and double)
- Trapped Chests
- Barrels
- Shulker Boxes
- Ender Chests

## How It Works

Vanish++ opens a snapshot copy of the inventory instead of the real container, preventing the `startOpen()` call entirely - no lid animation, no sound, no "chest is open" indicator on other clients. Changes sync back to the real inventory on close.

## Enabling / Disabling

> 📁 `plugins/Vanishpp/config.yml` → `invisibility-features.silent-chests: false`  
> 🔧 In-game: `/vconfig invisibility-features.silent-chests false`  
> 🔄 Apply: `/vreload`

## Permission

> Players need `vanishpp.silentchest` to benefit from silent chests.  
> Without it, containers open normally even while vanished.  
> Assign via: `/vperms <player> vanishpp.silentchest set`
