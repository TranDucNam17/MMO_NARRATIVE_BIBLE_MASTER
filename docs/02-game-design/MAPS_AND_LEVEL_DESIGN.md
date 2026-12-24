# MAPS & LEVEL DESIGN — HỆ THỐNG BẢN ĐỒ & THIẾT KẾ MÀN CHƠI

> **Trạng thái:** Đã chốt khung v1.0  
> **Liên kết trực tiếp:** [GAME_VISION_AND_CORE_LOOP.md](../01-project/GAME_VISION_AND_CORE_LOOP.md) | [WORLD_FACTIONS_AND_NPCS.md](./WORLD_FACTIONS_AND_NPCS.md) | [PROGRESSION_AND_REALMS.md](./PROGRESSION_AND_REALMS.md) | [ZONES_AND_SERVER_LOOP.md](../03-architecture/ZONES_AND_SERVER_LOOP.md)

---

## 1. Kiến Trúc Bản Đồ Hybrid 2D & Cơ Chế Di Chuyển

### 1.1. Hai Loại Bản Đồ Song Song
1. **Bản Đồ 2D Side-Scrolling Platform** *(Thành thị, bãi quái dã ngoại, khu săn Boss, Lôi đài)*:
   - Di chuyển trái/phải, nhảy nhiều tầng bệ (platform), leo thang/dây leo, khinh công/bay ngắn và dùng trụ dịch chuyển nội bộ.
   - Bãi quái phân bố đều theo từng tầng cao thấp; có vị trí riêng cho **Cổng Dịch Chuyển**, **NPC**, và **Điểm Hồi Sinh Boss Thế Giới**.
2. **Bản Đồ Top-Down** *(Bản Đồ Thế Giới – World Map, Phó Bản Kinh Dị, Mê Cung Thám Hiểm)*:
   - Di chuyển tự do 8 hướng trên mặt phẳng.
   - Tích hợp **Sương Mù Chiến Tranh / Tầm Nhìn Hạn Chế (Fog of War)** (chỉ sáng vùng quanh nhân vật hoặc đèn pin/bùa chiếu sáng), **Công tắc mở cửa**, **Phòng An Toàn tạm thời** và **Bẫy Quy Tắc Quái Đàm**.

### 1.2. Cơ Chế Di Chuyển & Chia Khu (Zone / Channel)
- **Di chuyển nối tiếp:** Đi qua **Cổng Dịch Chuyển (Waypoint / Portal)** ở 2 đầu hoặc các vị trí đặc biệt của map (giống NRO/NSO/Làng Lá).
- **Dịch chuyển nhanh (World Map Top-Down):** Mở Bản Đồ Thế Giới dạng Top-down để bay/dịch chuyển tức thì đến các bản đồ đã mở khóa (tiêu hao một lượng nhỏ vàng hoặc dùng phù dịch chuyển).
- **Hệ thống Chia Khu (Zone / Channel):**
  - Mỗi bản đồ dã ngoại chia thành **10 – 20 Khu** (tối đa **15 – 20 người / khu**, tự mở thêm khu động khi đông người).
  - Người chơi được **Đổi Khu tự do** để tìm bãi trống cày quái hoặc tìm Khu có **Boss Thế Giới**.
  - **Chống né PK:** Có thời gian hồi khi đổi khu (`10 – 15 giây`) và **không thể đổi khu** khi đang trong trạng thái chiến đấu PvP (vừa gây hoặc nhận sát thương từ người chơi khác trong `5 giây` gần nhất).

---

## 2. Quy Hoạch Bản Đồ Tầng Giới 1 (Phàm Giới — Lv.1 đến Lv.10 | Phạm Vi MVP)

Tầng Giới 1 gồm **10 Bản Đồ Chính** (xương sống hành trình từ Phàm Thể lên Khai Mạch Cảnh) và **5 Bản Đồ Phụ** (Phó bản Top-down, Chợ Đen, Lôi Đài, Bí Cảnh), phủ đủ 4 màu sắc **Tu tiên – Huyền huyễn – Hiện đại – Kinh dị**.

### 2.1. Danh Sách 10 Bản Đồ Chính (Main Maps)

| # | Tên Bản Đồ | Góc nhìn | Vùng PK | Level | Đặc trưng & Nguồn rơi (Build 3 Nhánh) |
| :-: | :--- | :---: | :---: | :---: | :--- |
| **1** | **Trường THPT Khải Nguyên** | 2D Platform | An Toàn | `1` | Khu mở màn Lễ Thức Tỉnh; nơi đặt 5 NPC đồng hành đầu tiên. |
| **2** | **Đô Thị Huyền Minh (Trung Tâm)** | 2D Platform | An Toàn | `1 – 10` | Thành phố trung tâm: Chợ giao dịch, Trụ sở Cục Điều Tra Quỷ Dị, Thợ rèn/Đập đồ, Trạm tàu điện linh năng. |
| **3** | **Ngoại Ô Đô Thị** | 2D Platform | Tranh Chấp | `1 – 3` | Bãi quái tân thủ đầu tiên; rơi Công pháp sơ cấp, Tiềm năng & nguyên liệu cơ bản. |
| **4** | **Ga Tàu Điện Ngầm Bỏ Hoang** | 2D Platform | Tranh Chấp | `3 – 4` | Không gian đô thị ngầm âm u; rơi **Trang bị Hiện đại sơ cấp** (súng, giáp, đạn linh năng). |
| **5** | **Khu Chung Cư Bỏ Hoang** | 2D Platform | Tranh Chấp | `4 – 5` | Sương mù Quỷ Dị bao phủ *(rút Lý Trí nhẹ)*; rơi **Dị Năng sơ cấp** & Bùa Trấn Hồn. |
| **6** | **Rừng Linh Khí Cổ** | 2D Platform | Tranh Chấp | `5 – 6` | Mảnh rừng thượng cổ va chạm vào đô thị; rơi **Linh Thạch, Đan Dược, Công Pháp Ngũ Hành**. |
| **7** | **Khu Công Nghiệp Tập Đoàn** | 2D Platform | Tranh Chấp | `6 – 7` | Nhà máy tự động & quái thí nghiệm cơ khí; rơi **Lõi Linh Năng & Mảnh Cơ Giáp**. |
| **8** | **Cổ Mộ Ngoại Thành** | 2D Platform | Tranh Chấp | `7 – 8` | Tàn tích Đại Chiến Cổ Đại *(rút Lý Trí)*; rơi **Mảnh Bí Kíp & Pháp Bảo sơ cấp**. |
| **9** | **Vách Đá Khe Nứt** | 2D Platform | Tranh Chấp | `8 – 9` | Bờ vực rò rỉ Hư Vô; điểm hồi sinh **Boss Thế Giới Tầng 1** và điểm nóng PK tranh bãi. |
| **10** | **Đài Phong Ấn Tầng 1** | 2D Platform | Tranh Chấp | `10` | Điểm cuối Tầng 1: thực hiện **Độ Kiếp (Tâm Ma + Lôi Kiếp)** lên **Khai Mạch Cảnh** để mở cổng sang Tầng Giới 2. |

### 2.2. Danh Sách 5 Bản Đồ Phụ (Sub-Maps & Dungeons)

| # | Tên Bản Đồ Phụ | Góc nhìn | Chế độ | Level | Mục đích & Trải nghiệm |
| :-: | :--- | :---: | :---: | :---: | :--- |
| **1** | **Phó Bản: Mê Cung Học Đường** | **Top-Down** | Solo / Tổ đội | `3+` | Phó bản **Quy Tắc Quái Đàm** đầu tiên (Fog of War, tắt đèn/tiếng chuông, né thực thể); săn Dị Năng & Đan Thanh Tâm. |
| **2** | **Phó Bản: Phòng Thí Nghiệm Ngầm** | **Top-Down** | Solo / Tổ đội | `6+` | Bí mật thí nghiệm lỗi của Tập đoàn Công nghệ; giải công tắc mở cửa, hạ Boss nửa máy nửa quỷ; săn Lõi Công Nghệ & Dị Năng hiếm. |
| **3** | **Chợ Đen Ngầm** | 2D Platform | An Toàn *(Ngầm)* | `5+` | Địa bàn của **Thế Lực Ngầm** (vào từ lối ẩn ở Ga Tàu Điện Ngầm); mua bán Dị năng cấm & nhận nhiệm vụ ngầm. |
| **4** | **Đấu Trường Lôi Đài Huyền Minh** | 2D Platform | PvP Lôi Đài | `5+` | Bản đồ thi đấu **Lôi Đài 1v1 / 3v3** và **Thách Đấu Cá Cược PK**. |
| **5** | **Bí Cảnh Tu Luyện Linh Mạch** | **Top-Down** | Thám Hiểm | `7+` | Thám hiểm mê cung linh mạch, mở rương cổ, hấp thụ **Nguyên Khí** tốc độ cao và tìm manh mối **Truyền Thừa**. |

### 2.3. Sơ Đồ Liên Kết Bản Đồ Tầng Giới 1

```mermaid
flowchart TD
    M1["1. Trường THPT Khải Nguyên<br/>(An Toàn - Lv.1)"] --> M2["2. Đô Thị Huyền Minh<br/>(Thành Phố Chính)"]
    M1 -. "Phó bản mở màn" .-> S1["Phụ 1: Mê Cung Học Đường<br/>(Top-Down Kinh Dị)"]
    M2 --> M3["3. Ngoại Ô Đô Thị (Lv.1-3)"]
    M2 -.-> S4["Phụ 4: Lôi Đài Huyền Minh<br/>(PvP 1v1/3v3)"]
    M3 --> M4["4. Ga Tàu Điện Ngầm (Lv.3-4)"]
    M4 -. "Lối ẩn" .-> S3["Phụ 3: Chợ Đen Ngầm"]
    M4 --> M5["5. Khu Chung Cư Bỏ Hoang (Lv.4-5)"]
    M5 --> M6["6. Rừng Linh Khí Cổ (Lv.5-6)"]
    M6 -.-> S5["Phụ 5: Bí Cảnh Linh Mạch<br/>(Top-Down Thám Hiểm)"]
    M6 --> M7["7. Khu Công Nghiệp Tập Đoàn (Lv.6-7)"]
    M7 -.-> S2["Phụ 2: Phòng Thí Nghiệm Ngầm<br/>(Top-Down Kinh Dị)"]
    M7 --> M8["8. Cổ Mộ Ngoại Thành (Lv.7-8)"]
    M8 --> M9["9. Vách Đá Khe Nứt (Lv.8-9)<br/>[Boss Thế Giới]"]
    M9 --> M10["10. Đài Phong Ấn Tầng 1 (Lv.10)<br/>[Độ Kiếp -> Tầng Giới 2]"]
```

---

## 3. Quy Chuẩn Thiết Kế Màn Chơi (Level Design Checklist)

### 3.1. Chuẩn Map 2D Platform
- **Độ rộng tiêu chuẩn:** `2.400px – 4.800px` chiều ngang (tương đương 2–4 màn hình điện thoại nối tiếp), `2 – 3 tầng bệ` theo chiều dọc.
- **Nhịp di chuyển:** Khoảng cách giữa các bệ nhảy phải nằm gọn trong tầm nhảy cơ bản của Phàm Thể (không bắt buộc phải có kỹ năng bay mới nhảy được ở Tầng 1).
- **Bố trí quái:** Chia thành cụm `3 – 5 con/bãi`, khoảng cách đủ gần để người chơi đánh tay mượt mà nhưng không bị 10 con quây chết ngay khi vừa bước vào.

### 3.2. Chuẩn Map Top-Down (Phó Bản Kinh Dị / Thám Hiểm)
- **Tầm nhìn (Fog of War):** Bán kính ánh sáng mặc định quanh nhân vật khoảng `4 – 6 ô lưới (tiles)`; bị thu hẹp thêm khi Lý Trí tụt dưới `30%`.
- **Tương tác môi trường:** Có ít nhất 2 yếu tố tương tác mỗi phó bản (công tắc điện, cửa khóa mã, tủ trốn / phòng an toàn sáng đèn, bẫy quy tắc) để nhấn mạnh trải nghiệm **chơi tay & tư duy**.

---

## 4. Tầm Nhìn Mở Rộng 10 Tầng Giới Tu Hành (Long-Term World Roadmap)

| Tầng Giới | Cảnh Giới Yêu Cầu | Chủ Đề Môi Trường Tổng Quan |
| :---: | :--- | :--- |
| **Tầng 1** | Phàm Thể | Đô Thị Huyền Minh, Học đường, Ngoại ô, Chung cư bỏ hoang, Rừng cổ *(MVP)* |
| **Tầng 2** | Khai Mạch Cảnh | Quần thể **Thập Nhất Đại Học Viện** & Đô thị lõi công nghệ cao |
| **Tầng 3** | Ngưng Tinh Cảnh | Vùng đất **Thập Đại Tông Môn Cổ Đại** & Sơn mạch Huyền huyễn |
| **Tầng 4** | Linh Luân Cảnh | Biên giới **Liên Minh Yêu Vực** & Rừng Nguyên Sinh Linh Thú |
| **Tầng 5** | Phá Hư Cảnh | Thành phố ngầm **Bát Đại Gia Tộc Công Nghệ** & Đảo Cơ Giáp bay |
| **Tầng 6** | Tinh Vực Cảnh | Địa bàn **Liên Minh Ma Vực** & Vùng đất Chiến Trường Phe Phái lớn |
| **Tầng 7** | Thanh Nguyên Cảnh | Quần đảo Tinh Không & Cổ Chiến Trường Thần – Ma |
| **Tầng 8** | Thần Kiều Cảnh | Cầu Nối Thần Giới & Thánh Địa **Giáo Phái Hư Vô** |
| **Tầng 9** | Suy Kiếp Cảnh | Vùng Cấm Thiên Đạo Rạn Nứt (siêu Phó bản Quy Tắc Quái Đàm) |
| **Tầng 10** | Vĩnh Hằng Cảnh | Tàn tích **Vĩnh Hằng Chân Giới** — Trận chiến cuối cùng với **Hư Vô Chi Chủ** |
