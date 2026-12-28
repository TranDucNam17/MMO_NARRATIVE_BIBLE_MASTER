# UPGRADE & CRAFTING — HỆ THỐNG CƯỜNG HÓA, TIẾN GIAI & CHẾ TẠO

> **Trạng thái:** Đã chốt khung v1.0  
> **Liên kết trực tiếp:** [ITEMS_AND_INVENTORY.md](./ITEMS_AND_INVENTORY.md) | [ECONOMY_AND_MONETIZATION.md](./ECONOMY_AND_MONETIZATION.md) | [MONSTERS_AND_BOSSES.md](./MONSTERS_AND_BOSSES.md) | [BALANCING_AND_TABLES.md](./BALANCING_AND_TABLES.md)

---

## 1. Tổng Quan Chuỗi Nâng Cấp Trang Bị (Gold & Resource Sink)

Hệ thống nâng cấp trang bị là trụ cột tiêu thụ tài nguyên (Vàng, Linh Thạch, nguyên liệu săn Boss/Phó bản) giúp giữ giá trị nền kinh tế mở và tạo động lực cày cuốc lâu dài. Một món trang bị có **5 trục phát triển song song**:

```mermaid
flowchart LR
    U1["1. Cường Hóa<br/>(+1 đến +16+)"] --> U2["2. Tiến Giai<br/>(5 Bậc -> Kim Sắc)"]
    U2 --> U3["3. Khảm Ngọc<br/>(1-7 Lỗ, Ghép 3->1)"]
    U3 --> U4["4. Tẩy Luyện<br/>(Đổi dòng + Khóa dòng)"]
    U4 --> U5["5. Thức Tỉnh<br/>(Khai mở Thuộc Tính Ẩn / Đặc Biệt)"]
```

---

## 2. Hệ Thống Cường Hóa / Đập Đồ (`+1` đến tối thiểu `+16`)

### 2.1. Quy Tắc Đập Đồ & Bảo Hiểm
- **Giới hạn cấp cường hóa:** Giai đoạn chuẩn đạt tối thiểu **`+16`** *(có thể mở trần lên `+20` ở các Tầng Giới cao về sau)*.
- **Nguyên liệu:** **Đá Cường Hóa** (theo cấp) + **Vàng / Linh Thạch**.
- **Luật thất bại (Không vỡ đồ):**
  - Từ **`+1` → `+7`**: Thất bại chỉ tiêu hao nguyên liệu, **không rớt cấp**.
  - Từ **`+8` trở lên**: Thất bại sẽ bị **rớt 1 cấp** *(ví dụ `+10 → +9`)* nếu không dùng **Bùa Bảo Hiểm**. Tuyệt đối **KHÔNG làm vỡ/mất vĩnh viễn trang bị**.
- **Chuyển Hóa Cấp Cường Hóa (Transfer):** Cho phép chuyển cấp cường hóa từ trang bị cũ sang trang bị mới cùng loại ô (tốn một khoản phí Vàng/Linh Thạch nhỏ) để người chơi yên tâm đầu tư đập đồ ngay từ các Tầng Giới thấp.

### 2.2. Hiệu Ứng Hào Quang Theo Mốc Cường Hóa
| Mốc Cường Hóa | Hiệu ứng hình ảnh (VFX trên nhân vật 2D) |
| :---: | :--- |
| **`+8`** | Vũ khí & Giáp phát sáng hào quang nhẹ theo màu Nguyên Tố. |
| **`+12`** | Hào quang rực rỡ kèm tia năng lượng / phù văn xoay nhẹ quanh vũ khí. |
| **`+16`** | Hiệu ứng **Cực Quang / Sấm Sét – Linh Lực bùng nổ** toàn thân, nhận diện ngay từ xa trong Đô Thị & Chiến Trường. |

---

## 3. Hệ Thống Tiến Giai Trang Bị (5 Bậc — Đỉnh Cao Kim Sắc)

Song song với cấp cường hóa, trang bị có thể **Tiến Giai** qua **5 bậc** để nhân mạnh phần trăm chỉ số gốc và mở khóa giới hạn sức mạnh:

| Bậc Giai | Tên Bậc (Đề xuất) | Màu khung / Hào quang | Nguyên liệu đặc biệt yêu cầu |
| :---: | :--- | :---: | :--- |
| **Bậc 1** | **Sơ Giai** | Bạc / Thanh Đồng | Linh Thạch sơ cấp, Đá Nguyên Tố thường |
| **Bậc 2** | **Huyền Giai** | Lam Quang | Đá Nguyên Tố trung cấp, Tinh Hoa Yêu Thú |
| **Bậc 3** | **Địa Giai** | Tử Kim | **Máu Linh Thú**, Mảnh Lõi Công Nghệ hiếm |
| **Bậc 4** | **Thiên Giai** | Xích Viêm | **Linh Thạch Kim Sắc**, Máu Linh Thú Cổ, Tinh Hoa Hư Vô |
| **Bậc 5** | **Kim Sắc** *(Bậc cuối)* | **Hoàng Kim Rực Rỡ** | **Linh Thạch Kim Sắc cao cấp**, Lõi Boss Thế Giới, Ấn Ký Cột Trụ |

### Quy Tắc Rủi Ro Khi Tiến Giai
- Trang bị bậc càng cao thì yêu cầu **tài nguyên đặc biệt phù hợp** (*Linh Thạch Kim Sắc, Đá Nguyên Tố, Máu Linh Thú...*) càng khắt khe.
- Nếu người chơi tiến giai **thiếu hoặc không dùng đủ tài nguyên đặc biệt / vật phẩm bảo hộ tương ứng**, khi thất bại trang bị **có thể bị giảm cấp cường hóa, giảm phẩm chất hoặc tụt bậc giai** *(nhưng không bị xóa mất trang bị)*.
- Cơ chế này tạo giá trị kinh tế cực lớn cho nguyên liệu săn Boss Thế Giới và Phó bản trên Chợ giao dịch.

---

## 4. Khảm Ngọc, Tẩy Luyện & Thức Tỉnh Trang Bị

### 4.1. Khảm Ngọc / Pha Lê (Gem Socketing)
- Trang bị có từ **`1` đến `7` lỗ khảm** (tùy theo Phẩm Chất từ *Phàm Phẩm* đến *Vĩnh Hằng Phẩm*).
- **Loại Ngọc:** Ngọc Chỉ Số (`HP, PATK, MATK, PDEF, MDEF, Crit, Xuyên Giáp...`), Ngọc 12 Nguyên Tố và **Ngọc Trấn Hồn** (tăng Kháng Quỷ Dị / Kháng tụt Lý Trí).
- **Ghép Ngọc:** **`3` viên cùng loại cấp `N` → `1` viên cấp `N+1`** (từ Cấp 1 đến Cấp 10).
- **Tháo Ngọc:** Miễn phí hoặc tốn một lượng Vàng rất nhỏ, **không bao giờ làm hỏng ngọc**, giúp người chơi linh hoạt thay đổi Build.

### 4.2. Tẩy Luyện (Reforging)
- Dùng **Đá Tẩy Luyện** để quay ngẫu nhiên lại các **Dòng Thuộc Tính Phụ** hoặc **Dòng Thuộc Tính Ẩn** của trang bị nhằm săn chỉ số phù hợp với hướng Build.
- Hỗ trợ **Đá Khóa Dòng:** Cho phép khóa cố định các dòng cực phẩm đã quay ra để chỉ tẩy lại những dòng chưa ưng ý.

### 4.3. Thức Tỉnh Thuộc Tính Ẩn & Nội Tại Đặc Biệt (Equipment Awakening)
- Liên kết trực tiếp với cơ chế **Đồ Có Khóa** trong [ITEMS_AND_INVENTORY.md](./ITEMS_AND_INVENTORY.md):
  1. **Khai Ấn (Khóa đồ):** Kích hoạt các **Dòng Thuộc Tính Ẩn** (1–4 dòng theo Phẩm Chất).
  2. **Thức Tỉnh Sâu (Awakening):** Dành cho trang bị đạt mốc cao (ví dụ từ *Địa Phẩm / Bậc 3* trở lên) dùng nguyên liệu hiếm để **thức tỉnh thêm 1 Thuộc Tính Đặc Biệt / Hiệu Ứng Độc Bản** *(ví dụ: "Khi đổi vũ khí tăng 15% Xuyên Giáp trong 4s", "Đánh trúng mục tiêu Quỷ Dị có 10% hồi 5 Lý Trí", "Khi HP dưới 25% tự kích hoạt Khiên Linh Năng")*.

---

## 5. Hệ Thống 3 Nghề Chế Tạo (Crafting — Tu Tiên × Hiện Đại)

Mọi người chơi đều có thể học cả 3 nghề hoặc chuyên sâu 1 nghề để buôn bán trên Chợ (tạo hệ sinh thái nghề nghiệp rõ nét cho dân cày):

| Nghề Chế Tạo | Bản sắc | Sản phẩm chính | Nguồn nguyên liệu |
| :--- | :---: | :--- | :--- |
| **1. Luyện Đan** | Tu Tiên | Đan hồi HP/MP, **Đan Thanh Tâm** (hồi Lý Trí), **Đan Đột Phá / Độ Kiếp**, Đan buff chỉ số tạm thời. | Thảo dược tại Rừng Linh Khí Cổ, Bí Cảnh Linh Mạch, Yêu Vực. |
| **2. Luyện Khí** | Tu Tiên × Huyền Huyễn | Rèn Vũ khí cổ điển (Kiếm, Cung, Thương, Pháp Trượng), **Pháp Bảo**, **Bùa Trấn Hồn**, Đá Cường Hóa & Bùa Bảo Hiểm. | Khoáng thạch cổ mộ, **Máu Linh Thú**, Đá Nguyên Tố, rơi từ Boss. |
| **3. Chế Tạo Công Nghệ** | Hiện Đại | **Súng Linh Năng**, **Lõi Công Nghệ / Mảnh Cơ Giáp**, Đạn Nguyên Tố, Chip hỗ trợ chỉ số, Thiết bị ổn định sóng não (kháng Quỷ Dị). | Linh kiện từ Khu Công Nghiệp, Ga Tàu Điện Ngầm, Phó bản Phòng Thí Nghiệm Ngầm. |

- **Độ Thuần Thục Nghề:** Chế tạo càng nhiều sẽ tăng cấp nghề (`Cấp 1 → Cấp 10`), mở khóa bản vẽ/đan phương bậc cao và tăng tỷ lệ chế ra **trang bị/đan dược Phẩm Chất cao (Thiên/Thánh/Vĩnh Hằng)** có thể bán giá cao trên Chợ.
