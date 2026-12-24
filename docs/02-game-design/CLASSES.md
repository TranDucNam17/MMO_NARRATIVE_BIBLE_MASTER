# CLASSES — 12 CỘT TRỤ NGUYÊN BẢN & HỆ THỐNG SONG VŨ KHÍ

> **Trạng thái:** Đã chốt khung v1.0  
> **Liên kết trực tiếp:** [STORY_AND_LORE.md](./STORY_AND_LORE.md) | [PROGRESSION_AND_REALMS.md](./PROGRESSION_AND_REALMS.md) | [SKILLS_AND_ELEMENTS.md](./SKILLS_AND_ELEMENTS.md) | [ITEMS_AND_INVENTORY.md](./ITEMS_AND_INVENTORY.md)

---

## 1. Triết Lý Hệ Thống Nghề Nghiệp (Hybrid Free-Form Class)

**Hỗn Nguyên Đại Lục** không khóa cứng người chơi vào một môn phái duy nhất từ đầu đến cuối game. Thay vào đó, hệ thống kết hợp **3 quy tắc cốt lõi**:

1. **Xuất phát Phàm Thể & Ấn Ký Khởi Đầu:**
   - Mọi người chơi đều bắt đầu giống nhau với trạng thái **Phàm Thể** (học sinh THPT).
   - Tại **Lễ Thức Tỉnh**, người chơi chọn **1 trong 12 Cột Trụ Nguyên Bản** làm **Thiên Phú & Vũ Khí sở trường ban đầu** (nhận nội tại đặc trưng của Cột Trụ đó).
2. **Định Hình Phong Cách Theo Vũ Khí / Lõi Trang Bị (Weapon-Driven Style):**
   - Trong quá trình khám phá và săn đồ, nhân vật **cầm vũ khí hoặc lắp lõi thuộc Cột Trụ nào sẽ tự động kích hoạt phong cách chiến đấu của Cột Trụ đó** (ví dụ: cầm Trường Kiếm → Kiếm Sĩ, mặc Giáp Cơ Khí → Cơ Giáp Sư, cầm Súng Linh Năng → Xạ Thủ).
3. **Quy Tắc Song Vũ Khí & Ràng Buộc Công Pháp:**
   - Mỗi nhân vật được trang bị tối đa **2 loại Vũ khí** cùng lúc (có thể chuyển đổi linh hoạt trong chiến đấu — *Weapon Swap*).
   - **Ràng buộc 1-1:** Mỗi loại vũ khí chỉ học và kích hoạt được **Công pháp tương ứng với loại vũ khí đó** *(ví dụ: đang cầm Trường Kiếm thì dùng Công pháp Kiếm Sĩ, không thể dùng Công pháp Xạ Thủ)*.
   - **Build 3 Nhánh:** `Công Pháp (gắn với 2 Vũ Khí)` + `Trang Bị Hiện Đại (Giáp/Lõi/Chip)` + `Dị Năng Kinh Dị (tự do lắp ghép)` → tạo nên hàng trăm kiểu build độc bản.

---

## 2. Cơ Chế Thức Tỉnh Định Kỳ (Mỗi 10 Level)

Mỗi khi nhân vật đạt các mốc **10 Level** (`Lv.10, 20, 30, ..., 100` — đồng bộ với 10 Tầng Giới Tu Hành), nhân vật nhận được **Cơ Hội Thức Tỉnh Tiếp Theo (Thức Tỉnh Bậc 2+)**:

- **Nhánh A — Mở Rộng Cột Trụ:** Có cơ hội thức tỉnh thêm **Thiên Phú của 1 trong 12 Cột Trụ Nguyên Bản** khác → cực kỳ lợi hại để đồng bộ nội tại cho **Vũ khí thứ 2** (Song Vũ Khí).
- **Nhánh B — Thiên Phú Hệ Hiếm (Rare Talents):** Có cơ hội thức tỉnh các **Thiên Phú Bổ Sung thuộc Hệ Hiếm** không nằm trong 12 Cột Trụ chuẩn (tăng chiều sâu độc bản cho nhân vật).

```mermaid
flowchart LR
    A["Lv.1 — Lễ Thức Tỉnh<br/>Chọn 1/12 Cột Trụ Khởi Đầu"] --> B["Cày cấp & Săn Vũ Khí / Công Pháp<br/>(Tối đa 2 Vũ Khí)"]
    B --> C["Mỗi 10 Level (Lv.10, 20... 100)<br/>Cơ Hội Thức Tỉnh Bậc 2+"]
    C --> D["Thiên Phú 1/12 Cột Trụ khác<br/>(Cộng hưởng Song Vũ Khí)"]
    C --> E["Thiên Phú Hệ Hiếm<br/>(Không Gian / Thời Gian / Hư Vô / Quỷ Dị...)"]
```

---

## 3. Danh Sách 12 Cột Trụ Nguyên Bản

| # | Cột Trụ | Vũ Khí / Lõi Đặc Trưng | Vai Trò (Role) | Nhánh Ưu Thế (Tam Đại Đạo) | Phong Cách Chiến Đấu 2D | Thiên Phú Khởi Đầu (Khung) |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Đấu Sĩ** | Quyền Tháo / Đại Phủ / Thương | Cận chiến – Đấu tay đôi | **Nhục Thân** + Khí Nguyên | Áp sát nhanh, liên hoàn đòn đánh mạnh, trụ giao tranh tốt. | Tăng sát thương vật lý & hồi HP nhẹ khi đánh liên hoàn. |
| **2** | **Kiếm Sĩ** | Trường Kiếm / Phi Kiếm | Sát thương cơ động (Burst/Melee) | **Khí Nguyên** + Nhục Thân | Tốc độ cao, lướt kiếm linh hoạt trên nền platform, tung kiếm khí tầm trung. | Tăng tỷ lệ chí mạng & tốc độ ra đòn kiếm pháp. |
| **3** | **Đỡ Đòn** | Trọng Khiên / Đại Đao | Tanker – Mở giao tranh | **Nhục Thân** | Chịu đòn tuyến đầu, thu hút quái/Boss (taunt), tạo khiên bảo vệ đồng đội. | Tăng Giáp, HP tối đa và giảm sát thương nhận vào khi đứng tuyến đầu. |
| **4** | **Xạ Thủ** | Súng Linh Năng / Súng Trường Công Nghệ | Sát thương tầm xa (Hiện đại) | **Khí Nguyên** + Công nghệ | Bắn liên thanh, sử dụng đạn nguyên tố/linh thạch, thả lựu đạn/tháp pháo nhỏ. | Tăng tốc độ bắn & xuyên giáp bằng đạn linh năng. |
| **5** | **Cung Thủ** | Linh Cung / Nỏ Thượng Cổ | Sát thương tầm xa – Bắn tỉa | **Khí Nguyên** + Nhục Thân | Tầm bắn xa nhất, bắn tụ lực gây sát thương cực lớn, đặt bẫy giữ khoảng cách. | Tăng tầm đánh, sát thương chí mạng và cơ động khi nhảy bắn. |
| **6** | **Khí Công Sư** | Nội Khí / Hộ Uyển / Chưởng Ấn | Trung cận chiến – Điều khí | **Khí Nguyên** | Tụ khí phóng chưởng (chất NRO/Tu tiên), vừa đánh vừa hồi phục/phản chấn. | Tăng tốc độ hồi Nguyên Khí/MP và sát thương đòn tụ lực. |
| **7** | **Cơ Giáp Sư** | Lõi Cơ Giáp / Giáp Cơ Khí | Đa dụng – Bộc phát (Hiện đại) | **Nhục Thân** + Công nghệ | Kích hoạt khoác **Cơ Giáp Linh Năng** biến đổi bộ chiêu thức, hỏa lực & giáp cao. | Tăng năng lượng Cơ Giáp & giảm hồi chiêu kỹ năng trang bị hiện đại. |
| **8** | **Phong Ấn Sư** | Bùa Chú / Trận Bàn / Ấn Ký | Khống chế (CC) – Khắc Quỷ Dị | **Linh Hồn** + Khí Nguyên | Đặt trận pháp, trói chân, cấm chiêu, đặc biệt mạnh khi khắc chế Boss & Quỷ Dị. | Tăng thời gian khống chế & cộng thêm sát thương lên mục tiêu Quỷ Dị. |
| **9** | **Ngự Thú Sư** | Linh Phù / Roi Ngự Thú / Vòng Khế Ước | Triệu hồi – Chỉ huy | **Linh Hồn** | Triệu hồi và điều khiển Linh Thú/Đệ tử hỗ trợ chiến đấu, đánh hội đồng. | Tăng chỉ số cho Linh Thú triệu hồi & giảm tiêu hao khi triệu hồi. |
| **10** | **Linh Thú** *(Hóa Thú)* | Huyết Mạch Thú / Lõi Thú Hồn / Trảo | Biến thân – Săn mồi cận chiến | **Nhục Thân** + Linh Hồn | Thức tỉnh huyết mạch cổ thú (Long/Lân/Quy/Phụng...), **hóa thú trực tiếp** để tăng đột biến tốc độ & sức mạnh. | Tăng thời gian và chỉ số cộng thêm khi kích hoạt trạng thái Hóa Thú. |
| **11** | **Pháp Sư** | Pháp Trượng / Linh Châu | Sát thương Diện rộng (AoE) | **Linh Hồn** + Khí Nguyên | Thi triển phép thuật ngũ hành & quang/ám diện rộng, dọn quái cực nhanh. | Tăng sát thương kỹ năng diện rộng & giảm tiêu hao MP. |
| **12** | **Trợ Thủ** | Linh Đàn / Thánh Khí / Thiết Bị Y Tế Linh Năng | Hồi phục – Buff – Thanh tẩy | **Linh Hồn** | Hồi HP/MP, buff sát thương/giáp và **hồi phục Lý Trí (Sanity)** cho tổ đội trong Phó bản Kinh dị. | Tăng hiệu quả hồi phục, buff đồng đội và kháng suy giảm Lý Trí. |

---

## 4. Khung Thiên Phú Hệ Hiếm (Từ Thức Tỉnh Mỗi 10 Level)

Nhóm thiên phú hiếm không thuộc 12 Cột Trụ chuẩn, đóng vai trò tạo bản sắc độc nhất cho nhân vật:

| Hệ Hiếm (Gợi ý khung) | Hiệu ứng đặc trưng |
| :--- | :--- |
| **Không Gian** | Tăng khả năng dịch chuyển tức thời (Blink/Dash), né đòn và tăng tốc độ chuyển map/khu. |
| **Thời Gian** | Giảm thời gian hồi chiêu (CDR), làm chậm mục tiêu hoặc đảo ngược trạng thái sát thương ngắn. |
| **Hư Vô** | Xuyên kháng/xuyên giáp cực mạnh, nhưng sử dụng quá mức sẽ gây tiêu hao **Lý Trí (Sanity)**. |
| **Quỷ Dị / Tâm Ảnh** | Miễn nhiễm một phần ảo giác trong Phó bản Quy Tắc, biến sát thương nhận vào thành phản đòn kinh dị. |
| **Lôi Kiếp** | Gây thêm sát thương sấm sét diện rộng và tăng khả năng chống chịu khi **Đỡ Lôi Kiếp**. |
| **Sinh Mệnh / Huyết Sát** | Hút máu mạnh trong giao tranh kéo dài hoặc tự hồi sinh 1 lần có thời gian hồi. |

---

## 5. Gợi Ý Phạm Vi Bản MVP (Chống Quá Tải Khi Code Đợt Đầu)

Dù tài liệu chốt đủ **12 Cột Trụ**, khi bắt tay vào code **Prototype / MVP**, nên triển khai trước **4–5 Cột Trụ đại diện đầy đủ 4 màu sắc** để test mượt cơ chế Song Vũ Khí & Build 3 nhánh:
1. **Kiếm Sĩ** *(Tu tiên cổ điển – Cận chiến cơ động)*
2. **Xạ Thủ** hoặc **Cơ Giáp Sư** *(Hiện đại công nghệ – Tầm xa / Cơ giáp)*
3. **Pháp Sư** *(Huyền huyễn – Diện rộng AoE)*
4. **Phong Ấn Sư** hoặc **Trợ Thủ** *(Kinh dị / Tổ đội – Khống chế & Hồi Lý Trí)*

Các Cột Trụ còn lại sẽ được mở rộng tuần tự theo từng giai đoạn trong [ROADMAP.md](../01-project/ROADMAP.md).
