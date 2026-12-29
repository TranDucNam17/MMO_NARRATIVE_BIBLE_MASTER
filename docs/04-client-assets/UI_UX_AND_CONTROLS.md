# UI/UX & CONTROLS — GIAO DIỆN NGƯỜI DÙNG & ĐIỀU KHIỂN ĐA NỀN TẢNG

> **Trạng thái:** Đã chốt khung v1.0  
> **Liên kết trực tiếp:** [GAME_VISION_AND_CORE_LOOP.md](../01-project/GAME_VISION_AND_CORE_LOOP.md) | [SKILLS_AND_ELEMENTS.md](../02-game-design/SKILLS_AND_ELEMENTS.md) | [ITEMS_AND_INVENTORY.md](../02-game-design/ITEMS_AND_INVENTORY.md) | [PVP_PK_AND_SANITY.md](../02-game-design/PVP_PK_AND_SANITY.md)

---

## 1. Nguyên Tắc Thiết Kế UI/UX (Cross-Platform PC & Mobile)

1. **Quen thuộc nhưng Hiện đại:** Kế thừa bố cục trực quan, dễ thao tác ngay lập tức của dòng NRO/NSO/Làng Lá (thanh kỹ năng trải dài cạnh dưới), kết hợp giao diện sắc nét mang phong cách **Đô Thị Linh Năng × Cổ Phong**.
2. **Sạch màn hình khi chiến đấu:** Tự động ẩn các bảng phụ không cần thiết khi vào giao tranh Boss/PK; hiển thị sát thương rút gọn thông minh (`12.5K`, `3.4M`, `27.0M`).
3. **Phản hồi Kinh Dị trực tiếp lên UI:** Khi **Thanh Lý Trí (Sanity)** tụt dưới `30%`, viền màn hình tối dần kèm nhiễu tĩnh nhẹ và **Mini-map bị nhiễu/tắt hoàn toàn** cho tới khi hồi phục.
4. **Không Auto Treo Máy Mặc Định:** Không đặt nút Auto vĩnh viễn trên HUD; chỉ hiển thị biểu tượng đồng hồ đếm ngược khi người chơi kích hoạt **Vật Phẩm Hỗ Trợ Treo Máy** từ Hành trang.

---

## 2. Bố Cục Màn Hình Chính (HUD Layout — Mobile & PC)

```text
+-----------------------------------------------------------------------+
| [Avatar | Lv.25 Ngưng Tinh]                     [Mini-Map (Tắt <30%)] |
| [HP  ████████████░░]                            [Khu 12 | Đổi Khu]    |
| [MP  ██████████░░░░]                            [Túi][Nv][Chợ][Menu]  |
| [SAN ██████████████] [Cờ PK] [Đệ Tử]                                  |
|                                                                       |
|  [Bảng Nhiệm Vụ gọn]                                                  |
|                                                                       |
|                                                                       |
|   (Joystick Ảo)                                       [Đổi Vũ Khí]    |
|    *(Mobile)*                                    [Tương Tác]  [Nhảy]  |
|                                                                       |
| [Chat gọn]  [Đánh] [S1] [S2] [S3] [S4] [S5] | [S6] [S7] [S8]          |
+-----------------------------------------------------------------------+
```

### Chi Tiết Các Khu Vực HUD
- **Góc Trên Trái (Thông tin Sinh tồn):**
  - Avatar nhân vật + Level & Đại Cảnh Giới Chung (`Lv.25 | Ngưng Tinh`).
  - **3 thanh trạng thái:** `HP` (Đỏ), `MP` (Xanh dương), **Thanh Lý Trí / `SAN`** (Tím/Trắng — nhấp nháy cảnh báo khi `< 30%`).
  - Biểu tượng nhanh: Trạng thái **Cờ PK** (Hòa bình / Cờ màu / Cờ Đen), lệnh nhanh **Đệ Tử** (*Đi theo / Tấn công / Bảo vệ / Đứng yên*) và danh sách **Tổ Đội** (hiện HP & Lý Trí đồng đội).
- **Góc Trên Phải (Điều hướng & Chức năng):**
  - **Mini-map** *(tự tắt khi Lý Trí `< 30%`)* + tên Map hiện tại + nút **Đổi Khu (Zone)**.
  - Thanh biểu tượng gọn: Hành trang, Nhân vật, Chợ, Bang/Tông Môn, Cài đặt.
- **Cạnh Dưới Màn Hình (Thanh Kỹ Năng kiểu NRO):**
  - Trải dài ngang đáy màn hình gồm: **`1` nút Đánh Thường** + **`5` ô Skill Công Pháp Vũ Khí** + **`3` ô Skill Mở Rộng** (Trang bị Hiện đại / Dị Năng / Truyền Thừa – Sáng Tạo Công Pháp).
  - Ô có thể hiển thị vòng đếm ngược hồi chiêu rõ ràng; khi bấm **Đổi Vũ Khí**, 5 ô Công pháp lật hiệu ứng đổi ngay sang bộ chiêu vũ khí thứ 2.
- **Góc Dưới Trái & Dưới Phải (Điều khiển):**
  - **Góc Dưới Trái:** Khung Chat thu gọn (PC/Mobile) + **Joystick ảo** *(trên Mobile: tự chuyển chế độ Trái/Phải ở Map 2D Platform và 8 hướng ở Map Top-Down)*.
  - **Góc Dưới Phải (Mobile):** Nút **Nhảy** *(ở Map Platform)*, nút **Đổi Vũ Khí (Weapon Swap)** và nút **Tương Tác (NPC / Công tắc / Nhặt đồ)** đặt ở tầm ngón cái thuận tiện nhất.

---

## 3. Sơ Đồ Điều Khiển (Controls Mapping — PC vs. Mobile)

### 3.1. Điều Khiển Trên PC (Bàn Phím & Chuột)
| Phím mặc định | Chức năng | Ghi chú tùy chỉnh |
| :---: | :--- | :--- |
| **`W A S D`** hoặc **Mũi tên** | Di chuyển *(2D Platform: Trái/Phải/Leo thang; Top-Down: 8 hướng)* | Cho phép đổi phím trong Cài đặt. |
| **`Space`** | Nhảy / Nhảy đúp / Khinh công *(Map 2D Platform)* | Trong Map Top-Down: Lướt nhanh (Dash). |
| **`J`** hoặc **Click Chuột Trái** | Đánh Thường (Combo 3 nhịp) | Hỗ trợ tự khóa mục tiêu gần nhất hoặc theo hướng chuột. |
| **`1` → `8`** | Kích hoạt **8 Kỹ Năng Chủ Động** | **Cho phép kéo thả/gán tự do bất kỳ skill nào vào phím số `1–8`.** |
| **`Q`** hoặc **`Tab`** | **Đổi Vũ Khí (Weapon Swap)** | Chuyển nhanh giữa Vũ Khí 1 ↔ Vũ Khí 2. |
| **`E`** hoặc **`F`** | Tương tác NPC, mở Cổng, bật Công tắc Phó bản, Nhặt đồ | Tự hiện gợi ý nút `[E]` khi đứng gần đối tượng. |
| **`B` / `I`** | Mở **Hành Trang (Inventory)** | — |
| **`C`** | Mở **Bảng Nhân Vật & 14 Ô Trang Bị** | Click vào ô Vũ Khí 1 hoặc 2 mở thẳng Tab riêng của vũ khí đó. |
| **`M`** | Mở **Bản Đồ Thế Giới (World Map Top-Down)** | Dịch chuyển nhanh đến các map đã mở khóa. |
| **`K` / `G` / `Enter`** | Bảng Kỹ Năng (`K`) / Bang-Tông Môn-Gia Tộc (`G`) / Khung Chat (`Enter`) | — |

### 3.2. Điều Khiển Trên Mobile (Android & iOS)
- **Joystick Ảo linh hoạt (Floating/Fixed tùy chọn):** Đáp ứng nhạy cả di chuyển nhảy bệ 2D Platform lẫn luồn lách 8 hướng trong Mê cung Top-Down.
- **Tùy chỉnh bố cục nút (Custom HUD Editor):** Cho phép người chơi tự kéo vị trí, phóng to/thu nhỏ các nút kỹ năng, nút Nhảy và nút Đổi Vũ Khí phù hợp với kích cỡ màn hình điện thoại/máy tính bảng.
- **Nút Đánh & Khóa mục tiêu thông minh:** Có nút nhỏ chuyển mục tiêu nhanh (ưu tiên Quái / Boss / Người chơi Cờ PK) tránh đánh nhầm khi săn Boss đông người.

---

## 4. Luồng UX Đặc Thù Của Hỗn Nguyên Đại Lục

1. **Màn Hình Nhân Vật & Song Vũ Khí:**
   - Hiển thị mô hình nhân vật 2D ở giữa cùng **14 ô trang bị** xung quanh.
   - **Tương tác đặc biệt:** Nhấn vào ô **Vũ Khí 1** hoặc **Vũ Khí 2** → chuyển mượt sang **Tab Chi Tiết Vũ Khí** (quản lý Công pháp gắn kèm, 5 skill mặc định, lỗ ngọc, cấp cường hóa & dòng Thuộc Tính Ẩn).
2. **Màn Hình Quy Tắc Quái Đàm (Top-Down Horror):**
   - Có nút **Tờ Quy Tắc** nhỏ bên góc trái để mở nhanh xem lại `3 – 5` luật sinh tồn của phó bản bất cứ lúc nào (mở dạng bán trong suốt không che mất quái đang lao tới).
3. **Bảng Xếp Hạng Săn Boss Trực Tiếp:**
   - Khi vào Khu có **Boss Thế Giới**, góc phải hiện bảng mini **Top 1–10 Sát Thương + % đóng góp của bản thân** để dân cày biết mình đã đạt mốc `≥ 1%` nhận Quà Tham Gia hay chưa.
