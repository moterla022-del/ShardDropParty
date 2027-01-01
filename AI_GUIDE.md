# ShardDropParty Configuration & AI Assistant Guide

**ShardDropParty** is an official commercial addon for **ShardMarket** (`1.8.8` – `26.1.x` across Spigot, Paper, Purpur, and Folia). It strictly requires **ShardMarket** and spawns glowing floating Shard crystals across admin-defined drop zones that players collect simply by walking over them — with strictly zero `PlayerMoveEvent` listeners.

---

## Commands & Permissions

### Player Commands (`sharddropparty.use`, default `true`)
| Command | Aliases | Description |
| :--- | :--- | :--- |
| `/sharddrop` | `/sdrop`, `/dropparty`, `/dp` | Open the Drop Party Status & Live Leaderboard GUI. |
| `/sharddrop stats [player]` | `/sdrop stats` | View total crystals caught, Shards earned from drop parties, and jackpots won. |
| `/sharddrop info` / `help` | `/sdrop info` | View plugin status and clickable command directory. |

### Admin Commands (`sharddropparty.admin`, default `op`)
| Command | Aliases | Description |
| :--- | :--- | :--- |
| `/sharddropadmin editor` | `/sdropadmin editor`, `/sdadmin` | Open the 100% In-Game Visual Settings Editor GUI (duration, spawn rate, min/max Shards, HUD, booster auto-trigger, start/stop, wand & voucher). |
| `/sharddropadmin wand` | `/sdropadmin wand` | Receive the built-in Drop Zone Selection Wand (no WorldGuard required). |
| `/sharddropadmin setzone [name]` | `/sdropadmin setzone` | Save your wand selection as a Drop Zone (default: `spawn`). |
| `/sharddropadmin removezone <name>` | `/sdropadmin removezone` | Remove a saved Drop Zone. |
| `/sharddropadmin listzones` | `/sdropadmin listzones` | List all configured Drop Zones and coordinates. |
| `/sharddropadmin start [zone] [durationSec]` | `/sdropadmin start` | Launch a Glowing Shard Rain event immediately. |
| `/sharddropadmin stop` | `/sdropadmin stop` | Stop an active Shard Rain event and clear all crystals cleanly. |
| `/sharddropadmin givevoucher <player> [amount] [durationSec]` | `/sdropadmin givevoucher` | Give tradeable signed Shard Rain Vouchers (great for Tebex or `/blackmarket`). |
| `/sharddropadmin info` | `/sdropadmin info` | View platform, crystal renderer (PacketEvents / Built-in), zones, and input adapter. |
| `/sharddropadmin update` | `/sdropadmin update`, `/sdrop update` | Check GitHub Releases (`moterla022-del/ShardDropParty`) for updates. |
| `/sharddropadmin reload` | `/sdropadmin reload` | Reload `config.yml`, `messages.yml`, and `zones.yml`. |

---

## PlaceholderAPI Placeholders

| Placeholder | Example | Description |
| :--- | :--- | :--- |
| `%sharddrop_active%` | `Yes` / `No` | Whether a Shard Drop Party is currently running. |
| `%sharddrop_time_left%` | `00m 42s` | Live remaining countdown of the active Drop Party (`0s` when idle). |
| `%sharddrop_collected%` | `18` | Total crystals collected by the player during the current event (or lifetime total when idle). |
| `%sharddrop_shards_caught%` | `420` | Total Shards earned by the player from Drop Parties. |
| `%sharddrop_zone%` | `spawn` | Active Drop Party zone name (or `None`). |

---

## `config.yml` Quick Reference

- `event.duration-seconds` (`60`), `spawn-interval-ticks` (`15`), `crystals-per-wave` (`3`), `max-active-crystals` (`24`), `pickup-radius-blocks` (`1.65`): Controls event pacing and density.
- `rewards.min-shards` (`5`), `max-shards` (`20`), `rare-chance` (`0.15`), `jackpot-chance` (`0.04`): Controls crystal Shard payouts and jackpot excitement.
- `hud.bossbar-enabled` (`true`), `bossbar-color` (`BLUE`), `pickup-actionbar` (`true`), `start-title-enabled` (`true`): BossBar on `1.9–26.1.x` with automatic ActionBar fallback on `1.8.8`.
- `auto-trigger.on-global-booster` (`true`), `cooldown-minutes` (`15`): Automatically triggers a Shard Rain whenever a `ShardMarket` Global Booster activates!
- `update-checker`: `{ enabled: true, notify-admins-on-join: true, github-repo: "moterla022-del/ShardDropParty" }`.
