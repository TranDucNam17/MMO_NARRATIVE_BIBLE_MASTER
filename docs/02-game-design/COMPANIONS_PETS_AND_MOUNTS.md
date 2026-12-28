# COMPANIONS, PETS, MOUNTS & COSMETICS — ĐỆ TỬ, LINH THÚ, PHÁP BẢO, CẢI TRANG & SONG TU

> **Trạng thái:** Đã chốt khung v1.0  
> **Liên kết trực tiếp:** [ITEMS_AND_INVENTORY.md](./ITEMS_AND_INVENTORY.md) | [SOCIAL_GUILDS_AND_TRADING.md](./SOCIAL_GUILDS_AND_TRADING.md) | [COMBAT_AND_FORMULAS.md](../03-architecture/COMBAT_AND_FORMULAS.md) | [GLOSSARY.md](../01-project/GLOSSARY.md)

---

## 1. Hệ Thống Đệ Tử (Disciple System — Chất NRO × Tu Tiên)

Mỗi nhân vật có thể thu nhận **1 Đệ Tử** đi cùng chiến đấu, sở hữu bảng chỉ số, cảnh giới và ô trang bị riêng biệt.

### 1.1. Bốn Chế Độ Điều Khiển Đệ Tử
- **Đi Theo:** Di chuyển sát bên Sư Phụ, không chủ động đánh quái.
- **Tấn Công:** Chủ động tấn công mục tiêu xung quanh hoặc mục tiêu Sư Phụ đang đánh.
- **Bảo Vệ:** Ưu tiên tấn công kẻ đang đánh Sư Phụ và dùng kỹ năng phòng ngự/hỗ trợ.
- **Đứng Yên (Về Nhà):** Đứng cố định tại chỗ hoặc tạm ẩn để tránh kéo quái/vướng cơ chế trong Phó bản Quy Tắc.

### 1.2. Cơ Chế Hợp Thể & Thôn Phệ Đệ Tử
| Chế độ Hợp Thể | Cơ chế hoạt động | Điều kiện & Hậu quả |
| :--- | :--- | :--- |
| **Hợp Thể Tạm Thời** | Cộng dồn một phần chỉ số Đệ Tử vào Sư Phụ trong thời gian ngắn (thay đổi hào quang/ngoại hình). | Có thời gian hồi chiêu; kết thúc thời gian Đệ Tử tách ra bình thường. |
| **Thôn Phệ Đệ Tử** *(Hợp Thể Vĩnh Viễn)* | Hấp thụ và **cộng dồn vĩnh viễn** phần chỉ số cốt lõi của Đệ Tử vào bản thể Sư Phụ. | Đệ Tử biến mất hoàn toàn sau khi bị thôn phệ. Để thu nhận Đệ Tử mới, người chơi bắt buộc phải thu thập đủ **`10 Khế Ước`** + **`Mảnh Huyết Mạch Linh Tộc`**. |

---

## 2. Hệ Thống Linh Thú (Pet — 8 Phẩm Giai)

### 2.1. Nguồn Gốc & Thang 8 Phẩm Giai
- **Nguồn kiếm:** Nhặt trứng/tinh linh từ Boss Thế Giới, **Liên Minh Yêu Vực**, và **Tứ Đại Học Viện Linh Thú** (*Long – Lân – Quy – Phụng* cùng các chủng tộc cổ thú khác).
- **8 Phẩm Giai tiến hóa:**
  `1. Phàm Thú` → `2. Linh Thú` → `3. Huyền Thú` → `4. Địa Thú` → `5. Thiên Thú` → `6. Thánh Thú` → `7. Hỗn Độn Thú` → **`8. Vĩnh Hằng Thú`**

### 2.2. Năng Lực Theo Phẩm Giai
- **Mọi bậc (1 → 8):**
  - Tự động **nhặt vật phẩm / Vàng / Linh Thạch** rơi trên đất quanh nhân vật.
  - Cộng chỉ số nền và **buff trực tiếp sức mạnh cho 5 Kỹ Năng Bị Động** của nhân vật.
- **Từ Bậc Cao trở lên (Bậc 5 – Thiên Thú → Bậc 7):** Mở khóa **Kỹ Năng Linh Thú riêng** (tấn công phụ, buff nguyên tố hoặc kháng Quỷ Dị).
- **Bậc 8 (Vĩnh Hằng Thú):** Mở khóa kỹ năng chủ động tối thượng — **Hợp Thể Linh Thú** kích hoạt thông qua vật phẩm **`Giáng Linh Phù`** (nhân vật nhận diện mạo & sức mạnh bộc phát của Cổ Thú).

---

## 3. Thú Cưỡi & Phương Tiện Hiện Đại (Mounts & Vehicles)

Dung hòa trực diện 2 phong cách **Tu Tiên × Hiện Đại**, giúp tăng mạnh tốc độ di chuyển trên bản đồ 2D Platform / World Map và cộng chỉ số nền:
- **Nhánh Tu Tiên / Huyền Huyễn:** Phi Kiếm, Linh Thú Cưỡi (Hỏa Kỳ Lân, Bạch Hổ, Huyền Quy, Cửu Vĩ Hồ...), Đám Mây Linh Khí.
- **Nhánh Hiện Đại / Công Nghệ:** **Mô-tô Linh Năng**, **Ván Trượt Phản Lực**, **Xe Cơ Khí Địa Hình**, Bộ Đẩy Phản Lực Cá Nhân.

---

## 4. Hệ Thống Cải Trang (Costumes / Skins — Kiểu NRO)

Cải Trang không chỉ thay đổi ngoại hình nhân vật mà còn mang theo **chỉ số & nội tại đặc thù** phục vụ từng mục đích chơi (cày cấp, săn Boss, đi Phó bản Kinh dị, PK):
- **Ví dụ nội tại đặc trưng:** Tăng `% EXP / Tiềm Năng`, Kháng tụt **Lý Trí (Sanity)**, **Tàng Hình** ngắn trong khu PK, **Biến Hình Boss**, tăng tỷ lệ rơi đồ khi đi Đêm Quỷ Dị.
- **6 Nguồn Thu Thập Cải Trang:**
  1. Cửa hàng (Shop).
  2. Săn Boss Thế Giới & Boss Phó Bản.
  3. Sự kiện theo mùa (Tết, Trung Thu, Halloween...) & Hoạt động giới hạn.
  4. Chuỗi Nhiệm vụ / Đua Top Lôi Đài.
  5. **Ghép Mảnh Cải Trang từ các `Mảnh Xác Của Các Tộc Cổ Đại`** *(đậm chất Kinh dị × Huyền huyễn — săn từ Cổ Mộ, Vùng Cấm và Phó bản Quy Tắc)*.

---

## 5. Hệ Thống Pháp Bảo (Artifacts — 8 Bậc)

Pháp Bảo bay lơ lửng cạnh nhân vật (ví dụ: *Hồ Lô Hấp Thụ, Chuông Trấn Hồn, Phi Kiếm Hộ Thể, Lõi AI Drone Công Nghệ*), có thể nâng cấp và tiến giai qua **8 Bậc**:
`Bậc 1` → `Bậc 2` → `Bậc 3` → `Bậc 4` → `Bậc 5` → `Bậc 6` → `Bậc 7` → **`Bậc 8 (Vĩnh Hằng)`**

- **Bậc 1 → Bậc 7:** Cộng chỉ số trực tiếp và kích hoạt **1 Kỹ Năng Bị Động** đặc trưng *(ví dụ: Chuông Trấn Hồn tự động thanh tẩy 1 hiệu ứng rút Lý Trí mỗi 20s; Lõi AI Drone tự bắn tia laser hỗ trợ)*.
- **Bậc 8 (Vĩnh Hằng):** Mở khóa thêm **1 Kỹ Năng Chủ Động kích hoạt riêng** (có hiệu ứng hình ảnh đặc biệt và sức mạnh đột biến trong PK/Săn Boss).

---

## 6. Hệ Thống Song Tu Đạo Lữ (Dual Cultivation Sharing)

Gắn kết chặt chẽ giữa yếu tố xã hội MMO và sức mạnh Tu Tiên *(liên kết với [SOCIAL_GUILDS_AND_TRADING.md](./SOCIAL_GUILDS_AND_TRADING.md))*:

| Cấp độ Song Tu | Mức chia sẻ chỉ số thuộc tính | Điều kiện kích hoạt |
| :--- | :---: | :--- |
| **Song Tu Tiêu Chuẩn** | Chia sẻ **`50%` mọi chỉ số thuộc tính** cho nhau | Hai người chơi kết lập quan hệ Đạo Lữ / Song Tu và kích hoạt trạng thái cộng hưởng. |
| **Song Tu Đặc Biệt** | Nâng mức chia sẻ lên tới **`100%` mọi chỉ số thuộc tính** | Sử dụng **`Khế Ước Song Tu Đặc Biệt`** *(vật phẩm hiếm từ sự kiện / Boss / truyền thừa)*. |

> **Lưu ý cân bằng PvP (Balance Guardrail):** Cơ chế chia sẻ `50% – 100%` phát huy tối đa trong PvE, Săn Boss, Phó Bản Kinh Dị, Độ Kiếp Hộ Pháp và Open-World. Trong chế độ **Lôi Đài 1v1 xếp hạng đơn**, hệ thống sẽ tắt buff chia sẻ Song Tu (hoặc tách sang bảng Lôi Đài 2v2 / Đạo Lữ) để giữ công bằng cho người chơi solo.
