# ShardDropParty

> **Official Addon for [ShardMarket](https://github.com/moterla022-del/ShardMarket)** — Glowing Shard Rain Drop Parties, Built-In Selection Wand Drop Zones, Signed Physical Vouchers, Global Booster Auto-Triggers, and a 100% In-Game Visual Editor for Spigot, Paper, Purpur, and Folia (`1.8.8` – `26.1.x`).

*(Public documentation, configuration previews, changelog, and issue tracker repository. Commercial plugin binaries are distributed exclusively via BuiltByBit.)*

---

## Highlights

* **Requires ShardMarket:** Hooks directly into `ShardMarketAPI` (`addShards`, `getMultiplier`, `isBoosterActive`) for instant zero-dupe Shard payouts and Global Booster integration.
* **Glowing Shard Rain Events (`/sdropadmin start`):** Spawns Normal, Rare Golden (`2.5x`), and Jackpot Nether Star (`5x`) Shard crystals across your drop zone. Walking over crystals collects them with chime sounds, burst particles, and instant Shard payouts.
* **Built-In Drop Zone Wand (No WorldGuard Needed):** Run `/sdropadmin wand` + `/sdropadmin setzone [name]` to define unlimited named Drop Zones with automatic safe ground-level spawning.
* **Dual-Mode Zero-Lag Renderer:** Uses 100% client-side PacketEvents glowing spinning `ItemDisplay` crystals when PacketEvents is installed, or ultra-lightweight non-persistent glowing `Item` entities when PacketEvents is absent — with strictly **zero `PlayerMoveEvent` listeners**.
* **Global Booster Auto-Trigger & Signed Vouchers:** Automatically starts a Shard Rain whenever a `ShardMarket` Global Booster activates (with configurable cooldown), plus `/sdropadmin givevoucher <player> [amount] [durationSec]` for Tebex stores and `/blackmarket`.
* **100% In-Game Visual Editor (`/sdropadmin editor`):** Configure duration, wave rate, min/max Shards, max active crystals, BossBar/ActionBar HUD, and booster auto-trigger right in-game (powered by Paper Native Dialogs on `1.21.6+` via Java 21 Multi-Release JAR, with chat prompt fallback on `1.8.8–1.21.5`).

---

## Quick Links

* Full AI & Admin Configuration Guide: [`AI_GUIDE.md`](AI_GUIDE.md)
* Reference Config: [`configs/config.yml`](configs/config.yml)
* Reference Messages: [`configs/messages.yml`](configs/messages.yml)
* Release Notes: [`CHANGELOG.md`](CHANGELOG.md)
* Report a Bug / Request a Feature: [Issues](../../issues)
