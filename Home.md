# Vanish++ Wiki

Welcome to the official Vanish++ documentation. Vanish++ is a packet-level vanish plugin for Paper, Folia, Purpur, Spigot, and Bukkit - making vanished administrators **mathematically undetectable**.

> 📁 All plugin files live in `plugins/Vanishpp/` on your server.  
> 🔧 Most settings can be changed live in-game with `/vconfig`, for example `/vconfig hooks simple-voice-chat enabled false`, and take effect immediately. `/vhelp` has a [Wiki] button for every command.  
> 🔄 After editing any file directly, run `/vreload` to apply changes without a restart.

---

## 🚀 Getting Started

| Page | Description |
| :--- | :--- |
| [[Installation]] | Requirements, download, and first-time setup |
| [[Commands]] | Every command, its aliases, permissions, and usage |
| [[Permissions]] | Full permissions reference and how to assign them |
| [[Configuration Reference]] | Complete `config.yml` key-by-key breakdown |
| [[Languages]] | Change or translate every message (English and Chinese included) |
| [[Troubleshooting]] | Common problems and how to fix them |

---

## 👻 Core Features

| Page | Description |
| :--- | :--- |
| [[Vanish Basics]] | What happens when you vanish, fake messages, staff notifications |
| [[Packet-Level Hiding]] | Tab-completion scrubbing, server list, staff glow, packet suppression |
| [[Personal Rules (VRules)]] | Per-player toggles - block breaking, mob targeting, chat, throwing, and more |
| [[Silent Chests]] | Open containers without animation or sound |
| [[Flight Control]] | Auto-fly on vanish, auto-land on unvanish |
| [[Spectator Quick-Switch]] | Double-tap Shift to enter/exit Spectator mode instantly |
| [[Plugin Hiding]] | Hide Vanish++ from `/plugins` for non-staff |

---

## 📊 Scoreboard

| Page | Description |
| :--- | :--- |
| [[Vanish Scoreboard]] | Auto-shown sidebar with coords, TPS, health, and more |
| [[Scoreboard Configuration]] | Layout, placeholders, update interval, timezone |

---

## ⚙️ Configuration & Storage

| Page | Description |
| :--- | :--- |
| [[Configuration Reference]] | Every `config.yml` key explained |
| [[Storage]] | YAML, MySQL, PostgreSQL setup |
| [[Redis Cross-Server Sync]] | Real-time vanish sync across multiple servers |
| [[Proxy Plugin Compatibility]] | Reading vanish state from BungeeCord/Velocity |
| [[Config Migration]] | How automatic config upgrades work |

---

## 🔌 Integrations

| Page | Description |
| :--- | :--- |
| [[PlaceholderAPI]] | All `%vanishpp_*%` placeholders |
| [[TAB Plugin]] | Native tab list prefix support |
| [[DiscordSRV]] | Suppress Discord join/quit/death/advancement announcements |
| [[Statusbot]] | Hide vanished players from the Statusbot Discord bot |
| [[EssentialsX]] | Hide from `/who`, `/list`, `/online` |
| [[Dynmap]] | Hide from the web map |
| [[Simple Voice Chat]] | Isolate vanished players from proximity voice chat |

---

## 🆕 Recently Added

| Version | What's new |
| :--- | :--- |
| 1.2.1 | Vanished players keep their own team, and the `[V]`/`[VANISHED]` prefixes go in front of other plugins' prefixes ([[TAB Plugin]]), vanished players can [hear everyone](Simple-Voice-Chat) in voice chat if you want, [`/vconfig`](Commands#vconfig) is browsed level by level, `/vhelp` links to this wiki |
| 1.2.0 | Security update, [update priorities](Update-Checker#update-priorities-120), auto-vanish join notice, [`proxy.enabled`](Proxy-Plugin-Compatibility#velocity-setup) for Velocity networks, `/plugins` keeps the server's layout |
| 1.1.11 | Mobs look at players like in vanilla but never at vanished ones, no invisibility potion while vanished, now loads on Paper 1.20.6 |
| 1.1.10 | Tab list works with every ProtocolLib version (see [[Troubleshooting]]) |
| 1.1.9.1 | [`/vinfo`](Commands#vinfo) shows your version and update status, update checks fall back to GitHub |
| 1.1.9 | [[Statusbot]] integration, [[Languages]] (every message translatable, Chinese included) |
| 1.1.8 | `/vspec`, `/vfollow`, `/vhistory`, `/vstats`, `/vadmin`, `/vwand`, `/vzone`, `/vincognito`, `/vautovanish`, bulk vanish - see [[Commands]] |

---

## 🔧 Advanced

| Page | Description |
| :--- | :--- |
| [[Layered Permissions (Vanish Levels)]] | Staff tiers - control who can see whom while vanished |
| [[Update Checker]] | Automatic Modrinth update notifications |
| [[Setup Advisor]] | Startup warnings for missing dependencies or misconfigured hooks |
| [[Developer API]] | Hook into Vanish++ from your own plugin |

---

## Requirements

| | |
| :--- | :--- |
| Java | 21+ |
| Minecraft | 1.20.6 – 26.3 |
| Server | Paper, Folia, Purpur, Spigot, or Bukkit |
| ProtocolLib | a version that supports your Minecraft version, 5.4.0 covers 1.20.6 – 26.3 *(recommended - unlocks stealth features)* |
