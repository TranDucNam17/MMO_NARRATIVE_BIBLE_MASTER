# DATABASE SCHEMA — THIẾT KẾ CSDL POSTGRESQL & CHIẾN LƯỢC REDIS

> **Trạng thái:** Đã chốt khung v1.0  
> **Hệ quản trị:** **PostgreSQL 16+** (Lưu trữ chính ACID) + **Redis 7+** (Cache, Session, Locks, Leaderboard)  
> **Liên kết trực tiếp:** [ARCHITECTURE.md](./ARCHITECTURE.md) | [COMBAT_AND_FORMULAS.md](./COMBAT_AND_FORMULAS.md) | [ITEMS_AND_INVENTORY.md](./ITEMS_AND_INVENTORY.md) | [SOCIAL_GUILDS_AND_TRADING.md](./SOCIAL_GUILDS_AND_TRADING.md)

---

## 1. Quy Chuẩn Thiết Kế CSDL (Chuẩn Số Lớn NRO-Style)

1. **Bắt buộc `BIGINT` (`int64`):** Toàn bộ cột `exp`, `potential_points`, `origin_qi`, `hp`, `mp`, `gold`, `paper_money`, `spirit_stones`, `hon_nguyen_gems`, `power_score` dùng **`BIGINT`** để không bao giờ bị tràn số ở Vĩnh Hằng Cảnh.
2. **Kết hợp Quan Hệ + `JSONB`:** Các trường cần truy vấn/lọc nhanh (Level, Cảnh giới, Chủ sở hữu, Giá bán Chợ) lưu cột chuẩn có Index; các cấu trúc biến thiên linh hoạt (Dòng thuộc tính phụ, Dòng Thuộc Tính Ẩn, Lỗ Ngọc, Quy tắc công pháp tự sáng tạo) lưu dạng **`JSONB`** để dễ mở rộng mà không phải `ALTER TABLE` liên tục.
3. **UUID / Snowflake ID cho Vật Phẩm (`item_uid`):** Mọi trang bị/vật phẩm quý đều có `item_uid` duy nhất toàn server để **truy vết chống dupe đồ** trong `audit_logs`.

---

## 2. Sơ Đồ Quan Hệ Thực Thể Chính (ER Diagram)

```mermaid
erDiagram
    ACCOUNTS ||--o{ CHARACTERS : owns
    CHARACTERS ||--o{ CHARACTER_ITEMS : possesses
    CHARACTERS ||--o{ CHARACTER_SKILLS : learns
    CHARACTERS ||--o| CHARACTER_DISCIPLES : mentors
    CHARACTERS ||--o{ CHARACTER_PETS : raises
    CHARACTERS ||--o{ MARKET_LISTINGS : sells
    SECTS ||--o{ GUILDS : unites
    GUILDS ||--o{ CHARACTERS : recruits
    CLANS ||--o{ CHARACTERS : groups_by_pillar
```

---

## 3. Chi Tiết Các Bảng Chính Trong PostgreSQL

### 3.1. Tài Khoản & Nhân Vật
- **`accounts`**
  - `account_id (BIGSERIAL PK)`, `username (VARCHAR UNIQUE)`, `password_hash`, `email`, `hon_nguyen_gems (BIGINT)` *(dùng chung hoặc theo server)*, `ban_until (TIMESTAMP)`, `created_at`.
- **`characters`**
  - `char_id (BIGSERIAL PK)`, `account_id (FK)`, `name (VARCHAR UNIQUE)`, `initial_pillar_id (SMALLINT — 1..12)`.
  - **Tiến trình & Tam Đại Đạo:** `level (INT 1..100)`, `exp (BIGINT)`, `potential_points (BIGINT)`, `origin_qi (BIGINT)`.
  - **3 Nhánh Cảnh Giới:** `qi_realm (SMALLINT 1..10)`, `qi_stage (SMALLINT 1..4)`, `qi_sub_tier (SMALLINT 1..9)`, `soul_realm (1..10)`, `soul_sub_tier (1..7)`, `body_realm (1..10)`, `body_sub_tier (1..8)`.
  - **Trạng thái & Vị trí:** `map_id`, `zone_id`, `pos_x`, `pos_y`, `cur_hp (BIGINT)`, `cur_mp (BIGINT)`, `cur_sanity (FLOAT)`, `pk_flag`, `karma_points (INT)`, `bounty_level (SMALLINT)`.
  - **Tiền tệ:** `coins (BIGINT)`, `paper_money (BIGINT)`, `copper_silver_gold (BIGINT)` *(quy đổi `1 Vàng = 10.000 Đồng`)*, `spirit_stones_json (JSONB — 5 bậc phẩm giai)`.
  - **Tổ chức & Đạo Lữ:** `guild_id (FK NULL)`, `clan_id (FK NULL)`, `partner_char_id (BIGINT NULL)`, `intimacy_points (INT)`, `dual_cultivation_tier (SMALLINT — 50% / 100%)`.
  - **Thiên phú & Mở rộng:** `awakened_talents_json (JSONB)` *(mỗi 10 Level)*, `inventory_slots (INT DEFAULT 40)`, `storage_slots (INT DEFAULT 50)`.

### 3.2. Trang Bị, Hành Trang & Kỹ Năng
- **`character_items`**
  - `item_uid (BIGINT PK — Snowflake ID)`, `owner_char_id (FK)`, `template_id (INT)`, `location (SMALLINT: 0=Inventory, 1=Equipped, 2=Storage, 3=Market, 4=Mail)`, `slot_index (SMALLINT)`.
  - `quantity (INT)`, `rarity (SMALLINT 1..7)`, `enhance_level (SMALLINT 0..20)`, `advance_tier (SMALLINT 0..5 — Kim Sắc)`, `is_locked_awakened (BOOLEAN — kích hoạt Thuộc Tính Ẩn)`.
  - `sub_stats_json (JSONB)`, `hidden_stats_json (JSONB)`, `gems_json (JSONB — 1..7 lỗ)`, `special_awakening_json (JSONB)`, `is_starter_gift (BOOLEAN — chống giao dịch đồ tân thủ)`.
- **`character_skills`**
  - `char_id (FK)`, `skill_id (INT)`, `skill_type (SMALLINT: WeaponDefault / Boss / Inheritance / CustomCraft / Passive)`, `skill_level (INT)`, `hotbar_slot (SMALLINT NULL — 1..8)`, `custom_recipe_json (JSONB NULL)` *(cho Sáng Tạo Công Pháp)*.

### 3.3. Đồng Hành (Đệ Tử & Linh Thú)
- **`character_disciples`**
  - `disciple_id (BIGSERIAL PK)`, `master_char_id (FK UNIQUE)`, `name`, `stats_json (JSONB)`, `equipment_json (JSONB)`, `ai_mode (SMALLINT)`, `is_devoured (BOOLEAN)` *(ghi nhận trạng thái đã Thôn Phệ để yêu cầu 10 Khế Ước + Mảnh Huyết Mạch)*.
- **`character_pets`**
  - `pet_uid (BIGINT PK)`, `owner_char_id (FK)`, `species_id`, `tier (SMALLINT 1..8 — Vĩnh Hằng)`, `level`, `passive_buffs_json (JSONB)`, `active_skill_id (INT NULL)`, `is_equipped (BOOLEAN)`.

### 3.4. Cộng Đồng (Bang Hội – Tông Môn – Gia Tộc) & Chợ
- **`sects`** *(Tông Môn — 5 cấp)*: `sect_id`, `name`, `leader_guild_id`, `level (1..5)`, `max_guilds`, `fund_json`.
- **`guilds`** *(Bang Hội — 5 cấp)*: `guild_id`, `sect_id (FK NULL)`, `name`, `leader_char_id`, `level (1..5)`, `max_members`, `territory_map_id`, `fund_json`.
- **`clans`** *(Gia Tộc — 3 cấp theo Cột Trụ)*: `clan_id`, `pillar_id (1..12)`, `name`, `leader_char_id`, `level (1..3)`, `max_members`.
- **`market_listings`** *(Chợ Ký Gửi & Đấu Giá)*: `listing_id`, `seller_char_id`, `item_uid (FK UNIQUE)`, `currency_type (Gold / PaperMoney / HonNguyenGem)`, `price (BIGINT)`, `is_auction (BOOLEAN)`, `highest_bid (BIGINT)`, `highest_bidder_id`, `expires_at (TIMESTAMP)`, `status`.
- **`audit_logs`** *(Nhật ký chống Dupe & GM Tra Cứu — phân vùng theo tháng)*: `log_id`, `event_type (Trade / Market / WagerPK / Enhance / Advance / BossLoot / GM)`, `from_char_id`, `to_char_id`, `item_uid`, `currency_delta_json`, `created_at`.

---

## 4. Chiến Lược Caching & Lưu Dữ Liệu Với Redis

| Mục đích | Cấu trúc Redis | Cơ chế vận hành |
| :--- | :--- | :--- |
| **Phiên đăng nhập (Session)** | `String` (`sess:{accountId}`) | TTL 24h; chống 1 tài khoản đăng nhập song song 2 thiết bị. |
| **Lưu dữ liệu định kỳ (Write-Behind)** | `Hash` (`char:dirty:{charId}`) | Game Server lưu trạng thái EXP/Vị trí/HP định kỳ xuống PostgreSQL mỗi **`60 giây`** và ngay khi Logout để giảm tải I/O đĩa. |
| **Lưu tức thì (Write-Through ACID)** | `PG Transaction` + `Redis Lock` | **Bắt buộc lưu thẳng PostgreSQL ngay lập tức** cho mọi giao dịch Trade 1-1, mua/bán Chợ, Thách Đấu Cá Cược PK, Đập đồ `+8+`, Tiến Giai Kim Sắc, Thôn Phệ Đệ Tử và nạp Hỗn Nguyên Ngọc. |
| **Khóa Phân Tán (Anti-Dupe Lock)** | `SET NX EX` (`lock:item:{itemUid}`) | Khóa nguyên tử vật phẩm khi đang niêm yết Chợ hoặc Trade để ngăn 2 thao tác sử dụng cùng 1 `item_uid`. |
| **Bảng Xếp Hạng (Leaderboards)** | `Sorted Set (ZSET)` | `lb:power`, `lb:realm`, `lb:arena`, `lb:guild` — truy vấn Top 100 cực nhanh `< 1ms`. |
| **Chat & Thông báo Toàn Server** | `Redis Pub/Sub` | Phát thông báo Boss Thế Giới xuất hiện, Sự kiện Đêm Quỷ Dị, Chat Thế Giới/Bang/Tông Môn xuyên suốt các Zone Server. |
