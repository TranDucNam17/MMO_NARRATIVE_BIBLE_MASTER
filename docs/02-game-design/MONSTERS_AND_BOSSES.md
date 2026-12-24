# MONSTERS & BOSSES — HỆ THỐNG QUÁI VẬT, AI & SĂN BOSS THẾ GIỚI

> **Trạng thái:** Đã chốt khung v1.0  
> **Liên kết trực tiếp:** [MAPS_AND_LEVEL_DESIGN.md](./MAPS_AND_LEVEL_DESIGN.md) | [COMBAT_AND_FORMULAS.md](../03-architecture/COMBAT_AND_FORMULAS.md) | [PVP_PK_AND_SANITY.md](./PVP_PK_AND_SANITY.md) | [ITEMS_AND_INVENTORY.md](./ITEMS_AND_INVENTORY.md)

---

## 1. Phân Cấp 5 Bậc Quái Vật & Đặc Tính

| Cấp bậc | Phân loại | Đặc điểm nhận diện & Hồi sinh | Phần thưởng đặc trưng |
| :---: | :--- | :--- | :--- |
| **1** | **Quái Thường** *(Bị động / Chủ động)* | Xuất hiện theo cụm `3 – 5 con/bãi`, hồi sinh nhanh (`5 – 10 giây`). | EXP, Tiềm Năng, Nguyên Khí, Vàng, nguyên liệu cơ bản. |
| **2** | **Quái Tinh Anh / Siêu Quái** | Kích thước lớn hơn `1.3×`, có **hào quang đặc biệt** (kiểu Siêu Quái NRO / Thủ Lĩnh NSO). Xuất hiện ngẫu nhiên khi dọn quái thường hoặc theo chu kỳ `10 – 15 phút`. | Gấp `5 – 10×` EXP/Tiềm Năng; rơi Đá cường hóa, Đan dược, Trang bị phẩm chất Khá/Hiếm. |
| **3** | **Quái Quỷ Dị** | Mang hệ **Quỷ Dị**, có đòn rút **Lý Trí (Sanity)**. Gồm 2 loại: *Quái Quỷ Dị thực thể* (ở Vùng Cấm/Phó bản) và *Quái Ảo Ảnh* (chỉ xuất hiện tấn công người có Lý Trí `< 30%`). | Bùa Trấn Hồn, Mảnh Dị Năng, Đan Thanh Tâm. |
| **4** | **Boss Phó Bản** | Trấn giữ cuối **Phó Bản Top-Down Kinh Dị / Thám Hiểm**. Có vùng báo chiêu đỏ (*telegraph*) buộc né tay, đổi trạng thái (Phase 2) ở `50% HP` và gắn **Quy Tắc Quái Đàm**. | Rương Phó Bản (đảm bảo rơi nguyên liệu chế tạo, Dị năng, Lõi công nghệ, Mảnh Bí kíp). |
| **5** | **Boss Thế Giới** | Xuất hiện **ngẫu nhiên tại 1–3 Khu** trong bản đồ chỉ định theo **khung giờ cố định**; toàn server nhận thông báo tìm Khu săn Boss. | **Rương Kết Liễu, Quà Top 1–10 Damage, Quà Tham Gia** + vật phẩm quý rơi trực tiếp ra đất. |

---

## 2. Kiến Trúc Hành Vi AI (Server-Side AI State Machine)

Toàn bộ AI chạy phía Server để chống hack; mọi quái vật/Boss tuân theo vòng trạng thái chuẩn:

```mermaid
stateDiagram-v2
    [*] --> IDLE_PATROL: Hồi sinh tại điểm gốc
    IDLE_PATROL --> AGGRO: Phát hiện mục tiêu trong tầm (hoặc bị đánh)
    AGGRO --> CHASE: Mục tiêu ngoài tầm đánh
    CHASE --> ATTACK_SKILL: Mục tiêu vào tầm đánh
    ATTACK_SKILL --> CHASE: Mục tiêu né/chạy xa
    CHASE --> LEASH_RESET: Vượt quá phạm vi truy đuổi (Leash)
    ATTACK_SKILL --> PHASE_SHIFT: Boss đạt mốc 50% / 20% HP
    PHASE_SHIFT --> ATTACK_SKILL: Kích hoạt trạng thái Cuồng Nộ / Quy Tắc
    LEASH_RESET --> IDLE_PATROL: Chạy về điểm gốc & hồi đầy HP
    ATTACK_SKILL --> DEAD: HP = 0 (Tính Loot & Hẹn giờ hồi sinh)
```

- **Quy tắc chống bug (Anti-Cheese):**
  - **Leash (Giới hạn kéo quái):** Nếu bị kéo vượt quá khoảng cách cho phép khỏi vùng hoạt động, quái/Boss chuyển về `LEASH_RESET` (miễn thương, chạy về điểm gốc và hồi đầy HP).
  - **Kháng Khống Chế của Boss:** Boss Thế Giới & Boss Phó Bản miễn nhiễm với Choáng/Đóng Băng vĩnh viễn (có thanh **Bền Bỉ / Poise** — phải đánh vỡ thanh này mới làm Boss choáng trong `2 giây`).

---

## 3. Cơ Chế Chia Phần Thưởng Săn Boss Thế Giới (3 Tầng Thưởng)

Kết hợp sự kịch tính tranh đồ kiểu NRO/NSO với tính công bằng để **cả dân cày F2P lẫn tổ đội mạnh đều có động lực tham gia**:

### Tầng 1 — Người Kết Liễu (Last Hit) *(Phần thưởng cao quý nhất)*
- Người chơi tung đòn kết liễu Boss nhận **Rương Kết Liễu Thượng Hạng** (tỷ lệ cao nhất ra **Bí Kíp / Công Pháp hiếm, Dị Năng hiếm, Mảnh Pháp Bảo, Đá Cường Hóa cao cấp**).
- Boss chết sẽ rơi thêm **cụm vật phẩm trực tiếp ra mặt đất**: Người Kết Liễu & Top 1 Damage có **quyền ưu tiên nhặt trong `20 giây` đầu**; sau `20 giây`, vật phẩm chuyển sang trạng thái **Tự Do** (ai đứng gần cũng có thể nhặt — tạo kịch tính PK tranh đồ đặc trưng).

### Tầng 2 — Bảng Xếp Hạng Sát Thương (Top 1 → Top 10 Damage)
Tính theo tổng sát thương hợp lệ gây lên Boss (hiển thị bảng xếp hạng trực tiếp góc màn hình khi đánh Boss):

| Thứ hạng Damage | Phần thưởng gửi thẳng hành trang / thư |
| :---: | :--- |
| **Top 1** | **Rương Quán Quân Boss** (tỷ lệ cao ra Trang bị Hiện đại/Công pháp hiếm) + Linh Thạch lớn + quyền ưu tiên nhặt đồ rơi. |
| **Top 2 – 3** | **Rương Boss Cao Cấp** + Linh Thạch + Đá Cường Hóa + Mảnh Bí Kíp. |
| **Top 4 – 10** | **Rương Boss Tiêu Chuẩn** + Nguyên Khí lớn + Nguyên liệu chế tạo/Luyện đan. |

### Tầng 3 — Quà Tham Gia (Participation — Dành Cho Dân Cày)
- Mọi người chơi gây tối thiểu **`≥ 1%` tổng HP Boss** và có mặt trong Khu tại thời điểm Boss bị hạ đều nhận **Túi Quà Tham Gia** *(Nguyên Khí + Linh Thạch + Vàng + Đan dược cơ bản)*.

---

## 4. Hệ Thống Quái Vật & Boss Mẫu — Tầng Giới 1 (Lv.1 – Lv.10)

### 4.1. Quái Thường & Siêu Quái Theo Bản Đồ Tầng 1
| Bản đồ | Quái Thường mẫu | Siêu Quái / Quái Quỷ Dị |
| :--- | :--- | :--- |
| **Ngoại Ô Đô Thị** (`Lv.1–3`) | Chó Dị Biến, Quạ Nhiễm Linh Khí | *Thủ Lĩnh Sói Ngoại Ô* (Siêu Quái) |
| **Ga Tàu Điện Ngầm** (`Lv.3–4`) | Robot Bảo Trì Hỏng, Chuột Linh Năng | *Đầu Máy Tự Hành Bị Lỗi* (Siêu Quái) |
| **Chung Cư Bỏ Hoang** (`Lv.4–5`) | Bóng Đen Hành Lang, Cư Dân Mất Hồn | *Oán Linh Tầng 13* (Quái Quỷ Dị — rút Lý Trí) |
| **Rừng Linh Khí Cổ** (`Lv.5–6`) | Mộc Tinh Nhỏ, Hồ Ly Linh Khí | *Bạch Hổ Cổ Rừng* (Siêu Quái) |
| **Khu Công Nghiệp** (`Lv.6–7`) | Drone An Ninh, Giáp Sĩ Thí Nghiệm | *Thiết Giáp Bạo Loạn* (Siêu Quái) |
| **Cổ Mộ Ngoại Thành** (`Lv.7–8`) | Khô Lâu Cổ Binh, Oán Hồn Chiến Trường | *Tàn Hồn Tướng Quân* (Quái Quỷ Dị) |
| **Vách Đá Khe Nứt** (`Lv.8–9`) | Ma Vật Hư Vô Cấp Thấp, Kẻ Rình Rập | *Sứ Giả Hư Vô* (Siêu Quái Quỷ Dị) |

---

### 4.2. Ba Boss Thế Giới Đại Diện Tầng Giới 1

#### 1. `MK-09 Bạo Chúa Cơ Khí` *(Đại diện: Hiện Đại / Tập Đoàn Công Nghệ)*
- **Địa điểm:** *Khu Công Nghiệp Tập Đoàn* (xuất hiện ngẫu nhiên 2 Khu).
- **Khung giờ xuất hiện:** **`11:00`** và **`19:00`** hàng ngày.
- **Thuộc tính:** **Kim / Lôi** *(Mạnh về `PATK` và `PDEF`; yếu trước sát thương Xuyên Giáp & hệ Hỏa)*.
- **Cơ chế chiến đấu (2D Platform):**
  - *Tia Laser Quét Tầng:* Bắn tia laser ngang toàn bộ 1 tầng bệ (có vạch đỏ báo trước `1.5s`, buộc người chơi nhảy lên tầng khác né).
  - *Triệu Hồi Drone Cảm Tử:* Ở `50% HP`, thả 4 Drone bay đuổi mục tiêu và tự phát nổ.
  - *Khiên Năng Lượng:* Tạo lá chắn tạm thời hấp thụ sát thương vật lý (cần sát thương hệ Lôi hoặc Pháp thuật phá nhanh).
- **Bảng đồ rơi (Loot Table):** Vũ khí Súng Linh Năng Tầng 1, Mảnh Cơ Giáp sơ cấp, Lõi Năng Lượng, Đá Cường Hóa, Linh Thạch.

#### 2. `Cổ Mộc Yêu Vương — Thanh Đằng` *(Đại diện: Tu Tiên / Huyền Huyễn)*
- **Địa điểm:** *Rừng Linh Khí Cổ* (xuất hiện ngẫu nhiên 2 Khu).
- **Khung giờ xuất hiện:** **`13:00`** và **`21:00`** hàng ngày.
- **Thuộc tính:** **Mộc** *(Máu cực dày, hồi phục mạnh; khắc chế tốt bằng hệ **Kim** & hiệu ứng Thiêu Đốt hệ **Hỏa**)*.
- **Cơ chế chiến đấu (2D Platform):**
  - *Rễ Cổ Trói Buộc:* Đâm gai rễ từ mặt đất lên các tầng bệ, gây **Trói Chân (Root)** + Trúng Độc.
  - *Hấp Thụ Linh Mạch:* Ở `50% HP`, mọc ra 2 **Hạt Giống Linh Khí** — nếu người chơi không phá hủy trong `10 giây`, Boss sẽ hồi `15% HP`.
  - *Bão Lá Sắc:* Quét diện rộng đẩy lùi người chơi ra xa.
- **Bảng đồ rơi (Loot Table):** Công Pháp Ngũ Hành hiếm, **Đan Dược Đột Phá Khai Mạch Cảnh**, Trứng Linh Thú sơ cấp, Mảnh Bí Kíp, Nguyên Khí Đan.

#### 3. `Kẻ Gặm Nhấm Khe Nứt — Vô Diện` *(Đại diện: Kinh Dị / Hư Vô)*
- **Địa điểm:** *Vách Đá Khe Nứt* (xuất hiện ngẫu nhiên 2 Khu — khu vực PK nóng nhất Tầng 1).
- **Khung giờ xuất hiện:** **`15:00`** và **`22:30`** hàng ngày.
- **Thuộc tính:** **Quỷ Dị / Hư Vô** *(Khắc chế mạnh nhất bởi hệ **Ánh Sáng** và vai trò **Phong Ấn Sư / Trợ Thủ**)*.
- **Cơ chế chiến đấu (2D Platform):**
  - *Tiếng Gào Hư Vô:* Sóng âm toàn bản đồ rút **`-15` Lý Trí** (cần Trợ Thủ thanh tẩy hoặc dùng Bùa Trấn Hồn).
  - *Phân Thân Ảo Ảnh:* Ở `50% HP`, tách làm 3 bản thể (chỉ 1 bản thể thật có bóng dưới chân — đánh nhầm bản thể giả sẽ bị phản sát thương & rút Lý Trí).
  - *Xé Rách Không Gian:* Dịch chuyển tức thời ra sau lưng người đang giữ Top 1 Damage để tung đòn sát thương chuẩn.
- **Bảng đồ rơi (Loot Table):** **Dị Năng Kinh Dị hiếm**, Mảnh Bí Kíp **Sáng Tạo Công Pháp**, Pháp Bảo Trấn Hồn, Đá Cường Hóa cao cấp, Vật phẩm hỗ trợ Độ Kiếp.

---

### 4.3. Hai Boss Phó Bản Top-Down Tầng Giới 1 (Tóm Tắt)
1. **Giám Thị Không Mặt** *(Phó Bản: Mê Cung Học Đường — Lv.3+)*: Boss tuần tra trong sương mù Fog of War; bất tử khi đèn hành lang chớp đỏ (buộc người chơi đứng yên tuân thủ Quy Tắc Quái Đàm, sau đó phản công lúc đèn xanh).
2. **Mẫu Vật Số 04 (Dị Thể Hợp Kim)** *(Phó Bản: Phòng Thí Nghiệm Ngầm — Lv.6+)*: Sản phẩm thí nghiệm lỗi của Tập đoàn Công nghệ; kết hợp đòn cơ khí tầm xa và khí độc rút Lý Trí, yêu cầu tổ đội kích hoạt công tắc xả khí thanh tẩy phòng thí nghiệm để phá giáp Boss.
