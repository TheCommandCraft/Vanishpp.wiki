# Update Checker

Vanish++ checks Modrinth for new versions on startup and every 6 hours after that. If Modrinth can't be reached, it compares against the latest GitHub release instead. Download links always point to the exact version on Modrinth.

You can also check by hand with `/vinfo`.

## Enabling / Disabling

> 📁 `plugins/Vanishpp/config.yml` → `update-checker.enabled: false`  
> 🔧 In-game: `/vconfig update-checker.enabled false`  
> 🔄 Apply: `/vreload`

## Who Gets Notified

> **Mode - notify anyone with a permission:**  
> 📁 `plugins/Vanishpp/config.yml` → `update-checker.notify-mode: "PERMISSION"`  
> Notifies all online players with `vanishpp.update`.

> **Mode - notify a specific list of players:**  
> 📁 `plugins/Vanishpp/config.yml`
> ```yaml
> update-checker:
>   notify-mode: "LIST"
>   notify-list:
>     - "Notch"
>     - "Herobrine"
> ```
> Only those exact usernames receive notifications regardless of permissions.

## Update Priorities *(1.2.0+)*

Every release is marked as a **feature**, **security** or **critical** update. Security and critical updates are labeled in the notification, so you can see at a glance that one matters.

> 📁 `plugins/Vanishpp/config.yml` → `update-checker.notify-level: "security"`  
> 🔧 In-game: `/vconfig update-checker notify-level security`

| `notify-level` | You are notified about |
| :--- | :--- |
| `feature` *(default)* | every update |
| `security` | security and critical updates |
| `critical` | critical updates only, for example a fix for broken vanishing |

Updates below the level are still noted in the console with one line. If you skip several versions, the highest priority among them counts, so a security fix is announced even when a newer feature release came out after it.

## Beta and Alpha Versions

> 📁 `plugins/Vanishpp/config.yml` → `update-checker.show-beta` / `update-checker.show-alpha`  
> Set either to `false` to only hear about full releases.

## Permission

> `vanishpp.update` - receive update notifications when `notify-mode` is `PERMISSION`.  
> Assign via: `/vperms <player> vanishpp.update set`
