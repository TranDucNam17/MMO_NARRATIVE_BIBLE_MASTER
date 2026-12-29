# DATA PIPELINE & CONFIGS — QUẢN LÝ DỮ LIỆU TĨNH & HOT-RELOAD

> **Trạng thái:** Đã chốt khung v1.0  
> **Liên kết trực tiếp:** [ARCHITECTURE.md](./ARCHITECTURE.md) | [BALANCING_AND_TABLES.md](../02-game-design/BALANCING_AND_TABLES.md) | [CLIENT_INTEGRATION.md](../04-client-assets/CLIENT_INTEGRATION.md)

---

## 1. Triết Lý Quản Lý Dữ Liệu Tĩnh (Data-Driven Design)

Mọi thông số game (12 Cột Trụ, 100 Level, 10 Đại Cảnh Giới, hàng trăm Vật phẩm/Công pháp/Quái vật/Boss/Quy Tắc Quái Đàm) **tuyệt đối không hard-code trong mã nguồn C#**, mà được quản lý tập trung qua quy trình tự động:

```mermaid
flowchart LR
    A["Bảng Thiết Kế Nguồn<br/>(Excel / Google Sheets)"] --> B["Export & Validator Tool<br/>(C# / Python CLI)"]
    B -->|"Kiểm tra lỗi ID, công thức, JSON Schema"| C["Bộ Config Chuẩn (.json)<br/>có mã phiên bản ConfigVersion"]
    C --> D["Server (.NET)<br/>Load RAM & Hot-Reload"]
    C --> E["Client (Unity Addressables)<br/>Tải bản vá nóng từ CDN"]
```

---

## 2. Danh Mục Các Tập Tin Cấu Hình Lõi (Core Config Files)

| File Config | Nội dung quản lý | Phía sử dụng |
| :--- | :--- | :---: |
| `realms_and_levels.json` | Bảng 100 Level, đường cong EXP, 10 Đại Cảnh Giới Khí Nguyên (4 giai đoạn × 9 bậc), Linh Hồn (×7), Nhục Thân (×8) & hằng số `K(Lv)`. | Server + Client |
| `pillars_and_talents.json` | 12 Cột Trụ Nguyên Bản, nội tại khởi đầu và danh sách Thiên Phú Hệ Hiếm (mỗi 10 Level). | Server + Client |
| `skills_and_elements.json` | Bảng tương khắc 12 Nguyên Tố, chi tiết 5 skill mặc định từng vũ khí, Bí kíp, Dị năng & quy tắc Sáng Tạo Công Pháp. | Server + Client |
| `items_and_equipment.json` | Toàn bộ 7 nhóm vật phẩm, 14 ô trang bị, 7 Phẩm Chất, bảng dòng phụ & Thuộc Tính Ẩn khi Khóa. | Server + Client |
| `upgrade_and_crafting.json` | Tỷ lệ Cường Hóa `+1 → +16+`, 5 bậc Tiến Giai (Kim Sắc), ghép Ngọc `3→1` và công thức 3 nghề (*Luyện Đan, Luyện Khí, Công Nghệ*). | Server *(tỷ lệ)* + Client *(hiển thị)* |
| `maps_and_zones.json` | Metadata toàn bộ bản đồ (`MapMode: Platform2D | TopDown2D`), cổng dịch chuyển, số Khu, vùng PK, tốc độ rút Lý Trí. | Server + Client |
| `monsters_and_bosses.json` | Chỉ số `int64`, hành vi AI, khung giờ Boss Thế Giới và **Loot Table** *(riêng Loot Table chỉ lưu phía Server, không gửi về Client để chống soi tỷ lệ)*. | Server *(full)* / Client *(tên, model)* |
| `horror_rules_and_dungeons.json` | Bộ luật **Quy Tắc Quái Đàm**, cấu hình Fog of War, giới hạn `2 + 2` lượt/ngày và phần thưởng Phó bản. | Server + Client |
| `quests_and_events.json` | Chuỗi 20 phút tân thủ, Chính tuyến, 3 tuyến Nhiệm vụ Ngày, lịch **Đêm Quỷ Dị** và sự kiện mùa. | Server + Client |

---

## 3. Ví Dụ Cấu Trúc JSON Mẫu Chuẩn (`maps_and_zones.json` & `items_and_equipment.json`)

```json
{
  "mapId": 105,
  "name": "Khu Chung Cư Bỏ Hoang",
  "tier": 1,
  "requiredQiRealm": 1,
  "mapMode": "Platform2D",
  "pkRule": "Contested",
  "defaultZones": 15,
  "maxPlayersPerZone": 20,
  "ambientSanityDrainPerSec": 0.4,
  "recommendedLevel": [4, 5],
  "portals": [
    { "portalId": 1, "targetMapId": 104, "spawnX": 120, "spawnY": 400 },
    { "portalId": 2, "targetMapId": 106, "spawnX": 3500, "spawnY": 400 }
  ]
}
```

```json
{
  "templateId": 2001,
  "name": "Trường Kiếm Lôi Quang Tầng 1",
  "slotType": "Weapon",
  "pillarId": 2,
  "element": "Thunder",
  "requiredLevel": 5,
  "baseStats": { "PATK": 180, "MATK": 120, "CritRate": 0.05 },
  "canLockAwakenHiddenStats": true,
  "maxEnhanceLevel": 16,
  "maxAdvanceTier": 5
}
```

---

## 4. Quy Trình Kiểm Tra Tự Động (Validation) & Hot-Reload

1. **Validator tự động trước khi xuất bản:**
   - Kiểm tra khóa ngoại (không để `skillId`, `itemId`, `targetMapId` trỏ tới ID không tồn tại).
   - Kiểm tra kiểu số lớn (`int64`), tỷ lệ tổng Loot Table hợp lệ và không thiếu chuỗi dịch/mô tả.
2. **Hot-Reload An Toàn:**
   - **Phía Server:** GM kích hoạt lệnh `ReloadConfigs` → Server đọc bản config mới vào bộ nhớ bất biến (*Immutable Dictionary*) rồi hoán đổi con trỏ (Atomic Swap) để không làm gián đoạn người chơi đang đánh Boss.
   - **Phía Client:** Khi đăng nhập, Auth API trả về `ConfigVersion` + Hash; nếu khác bản cục bộ, Client tự tải gói config mới (`< 2 MB`) từ CDN trong vòng `1–2 giây`.
