# Changelog

## v1.0.0

### Initial Commercial Release
- Universal Multi-Release JAR supporting Minecraft `1.8.8` through `26.1.x` across Spigot, Paper, Purpur, and Folia (Java 8 root + Java 21 Paper Native Dialog module).
- Glowing Shard Rain Drop Party engine with 3 crystal tiers (Normal, Rare Golden `2.5x`, Jackpot Nether Star `5x`), atomic CAS collection, and strictly zero `PlayerMoveEvent` listeners.
- Dual crystal renderer: 100% client-side PacketEvents glowing `ItemDisplay` crystals or built-in non-persistent glowing `Item` fallback.
- Built-in Drop Zone Selection Wand (`/sdropadmin wand` + `/sdropadmin setzone [name]`) with multi-zone support — no WorldGuard required.
- Signed tamper-resistant Shard Rain Vouchers (`/sdropadmin givevoucher`) and edge-triggered automatic Shard Rain when a `ShardMarket` Global Booster activates.
- Live BossBar HUD (`1.9+`) with automatic ActionBar fallback (`1.8.8`), screen Title alert, and Top 3 Collectors Podium.
- 100% In-Game Visual Settings Editor (`/sdropadmin editor`) + Player Status & Leaderboard GUI (`/sdrop`).
- O(1) PlaceholderAPI placeholders (`%sharddrop_active%`, `%sharddrop_time_left%`, `%sharddrop_collected%`, `%sharddrop_shards_caught%`, `%sharddrop_zone%`).
- Zero-rate-limit GitHub Releases update checker (`/sdropadmin update` & admin join notices).
