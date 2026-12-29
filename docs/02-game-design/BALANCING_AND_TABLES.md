# BALANCING & TABLES — BẢNG SỐ LIỆU CHUẨN HÓA & CÂN BẰNG GAME

> **Trạng thái:** Đã chốt khung v1.0 *(Số liệu chuẩn để nhập vào `DATA_PIPELINE_AND_CONFIGS.md` và tinh chỉnh qua Alpha/Beta)*  
> **Liên kết trực tiếp:** [COMBAT_AND_FORMULAS.md](../03-architecture/COMBAT_AND_FORMULAS.md) | [PROGRESSION_AND_REALMS.md](./PROGRESSION_AND_REALMS.md) | [UPGRADE_AND_CRAFTING.md](./UPGRADE_AND_CRAFTING.md) | [ECONOMY_AND_MONETIZATION.md](./ECONOMY_AND_MONETIZATION.md)

---

## 1. Bảng Tăng Trưởng Chỉ Số & Hằng Số `K(Lv)` Theo 10 Tầng Giới (Lv.1 → Lv.100)

Thiết kế theo đường cong hàm mũ (**NRO-Style Exponential Scaling**), đồng bộ 100% với bảng kiểm chứng tại [COMBAT_AND_FORMULAS.md](../03-architecture/COMBAT_AND_FORMULAS.md):

| Mốc Level | Đại Cảnh Giới (Khí Nguyên) | HP Chuẩn | `PATK / MATK` Chuẩn | `PDEF / MDEF` Chuẩn | Hằng số `K(Lv)` | Thời gian cày dự kiến *(Người chơi trung bình)* |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **`Lv.1`** | Phàm Thể *(Bậc 1)* | `400` | `40` | `30` | `50` | `20 phút` (Tân thủ) |
| **`Lv.10`** | Phàm Thể *(Bậc 9)* | `2,500` | `250` | `180` | `300` | `1 – 2 ngày` |
| **`Lv.20`** | Khai Mạch Cảnh | `12,000` | `1,200` | `900` | `1,500` | `4 – 6 ngày` |
| **`Lv.30`** | Ngưng Tinh Cảnh | `50,000` | `5,000` | `3,800` | `6,500` | `1 – 2 tuần` |
| **`Lv.40`** | Linh Luân Cảnh | `220,000` | `24,000` | `18,000` | `30,000` | `2 – 3 tuần` |
| **`Lv.50`** | Phá Hư Cảnh | `1,000,000` | `120,000` | `90,000` | `150,000` | `1 tháng` |
| **`Lv.60`** | Tinh Vực Cảnh | `4,500,000` | `550,000` | `420,000` | `700,000` | `1.5 tháng` |
| **`Lv.70`** | Thanh Nguyên Cảnh | `18,000,000` | `2,200,000` | `1,700,000` | `2,800,000` | `2 tháng` |
| **`Lv.80`** | Thần Kiều Cảnh | `55,000,000` | `5,800,000` | `4,500,000` | `7,200,000` | `Mở theo Big Update` |
| **`Lv.90`** | Suy Kiếp Cảnh | `110,000,000` | `10,000,000` | `8,000,000` | `12,500,000` | `Mở theo Big Update` |
| **`Lv.100`** | **Vĩnh Hằng Cảnh** | `200,000,000` | `15,000,000` | `12,000,000` | `18,000,000` | `End-game tối thượng` |

### Công Thức Đường Cong EXP Tham Chiếu
$$EXP_{required}(Lv) = \left\lfloor 100 \times Lv^{2.6} \times 1.045^{Lv} \right\rfloor$$
*(Ghi chú: Tầng Giới 1–3 tăng EXP nhanh để tạo cảm giác thăng tiến cuốn hút; từ Tầng 4 trở lên tốc độ chậm dần kết hợp cày Nguyên Khí & Độ Kiếp).*

---

## 2. Nhịp Chiến Đấu Chuẩn (Time-To-Kill — TTK)

Để cảm giác đánh quái/săn Boss luôn đã tay (vì game **không có Auto miễn phí**, nên không được để quái thường quá trâu gây mỏi tay):

| Loại Mục Tiêu | Thời gian hạ gục chuẩn (TTK) | Số người khuyến nghị |
| :--- | :---: | :---: |
| **Quái Thường** | **`3 – 5 giây`** *(2–3 combo kỹ năng)* | `1` người (Solo) |
| **Quái Tinh Anh / Siêu Quái** | **`20 – 35 giây`** | `1 – 2` người |
| **Quái Quỷ Dị (Vùng Cấm)** | **`10 – 15 giây`** *(ưu tiên diệt nhanh tránh tụt Lý Trí)* | `1 – 2` người |
| **Boss Phó Bản (Top-Down / Hang Động)** | **`3 – 5 phút`** *(tính cả thời gian xử lý Quy Tắc)* | `1 – 4` người |
| **Boss Thế Giới** | **`8 – 15 phút`** *(đủ lâu để các Khu/Bang tụ tập tranh Boss)* | `10 – 20+` người |

---

## 3. Bảng Tỷ Lệ Cường Hóa Trang Bị (`+1` → `+16`)

| Cấp Cường Hóa | Tỷ Lệ Thành Công | Bonus Chỉ Số Chính | Khi Thất Bại *(Không dùng Bùa Bảo Hiểm)* | Hào Quang VFX |
| :---: | :---: | :---: | :--- | :---: |
| **`+1` → `+3`** | `100%` | `+5% / cấp` | An toàn (Không thất bại) | Không |
| **`+4` → `+5`** | `85% → 75%` | `+7% / cấp` | Mất nguyên liệu, **không rớt cấp** | Không |
| **`+6` → `+7`** | `65% → 55%` | `+9% / cấp` | Mất nguyên liệu, **không rớt cấp** | Không |
| **`+8`** | `45%` | `+12%` *(Tổng +65%)* | **Rớt 1 cấp** (`+7 → +6` nếu trượt ở `+8`) | **Hào quang bậc 1** |
| **`+9` → `+10`** | `35% → 28%` | `+14% / cấp` | **Rớt 1 cấp** *(dùng Bùa Bảo Hiểm giữ nguyên cấp)* | Hào quang bậc 1 |
| **`+11` → `+12`** | `22% → 16%` | `+16% / cấp` | **Rớt 1 cấp** | **Hào quang bậc 2** |
| **`+13` → `+14`** | `12% → 9%` | `+20% / cấp` | **Rớt 1 cấp** | Hào quang bậc 2 |
| **`+15` → `+16`** | `6% → 4%` | `+25% / cấp` *(Tổng ~225%)* | **Rớt 1 cấp** | **Cực Quang bậc 3** |

*(Lưu ý chống ức chế: Mỗi lần đập thất bại từ `+8` trở lên tích `+2%` **Điểm Chúc Phúc** vào món đồ đó cho lần đập kế tiếp và reset khi lên cấp thành công).*

---

## 4. Bảng Tỷ Lệ Tiến Giai Trang Bị (5 Bậc → Kim Sắc)

| Tiến Giai | Hệ Số Nhân Chỉ Số Gốc | Tỷ Lệ Thành Công *(Đủ Tài Nguyên Đặc Biệt)* | Tỷ Lệ Thành Công *(Thiếu Tài Nguyên Đặc Biệt)* | Rủi Ro Khi Thất Bại *(Không có Bảo Hộ)* |
| :--- | :---: | :---: | :---: | :--- |
| **Bậc 1 (Sơ Giai)** | `×1.10` | `90%` | `60%` | Mất nguyên liệu |
| **Bậc 2 (Huyền Giai)** | `×1.25` | `75%` | `45%` | Có thể giảm `1` cấp cường hóa |
| **Bậc 3 (Địa Giai)** | `×1.45` | `60%` | `30%` | Có thể giảm `1–2` cấp cường hóa hoặc tụt `1` bậc giai |
| **Bậc 4 (Thiên Giai)** | `×1.75` | `45%` | `20%` | Có thể giảm cấp cường hóa / phẩm chất / tụt bậc giai |
| **Bậc 5 (Kim Sắc)** | **`×2.20`** | `30%` | `10%` | Có thể giảm cấp cường hóa / phẩm chất / tụt bậc giai |

---

## 5. Ma Trận Tỷ Lệ Rớt Trang Bị Theo 7 Phẩm Chất (Drop Rate Matrix)

| Phẩm Chất | Quái Thường | Siêu Quái / Tinh Anh | Boss Phó Bản | Boss Thế Giới *(Rương Last Hit / Top 1)* |
| :--- | :---: | :---: | :---: | :---: |
| **1. Phàm Phẩm (Trắng)** | `65.0%` | `15.0%` | `0%` | `0%` |
| **2. Linh Phẩm (Lục)** | `26.0%` | `40.0%` | `20.0%` | `0%` |
| **3. Huyền Phẩm (Lam)** | `7.5%` | `30.0%` | `40.0%` | `15.0%` |
| **4. Địa Phẩm (Tím)** | `1.4%` | `12.0%` | `28.0%` | `40.0%` |
| **5. Thiên Phẩm (Cam)** | `0.1%` | `2.8%` | `10.0%` | `30.0%` |
| **6. Thánh Phẩm (Đỏ)** | `0%` | `0.2%` | `1.9%` | `13.5%` |
| **7. Vĩnh Hằng Phẩm** | `0%` | `0%` | `0.1%` | **`1.5%`** *(cộng thêm mảnh ghép đảm bảo)* |

*(Lưu ý: Trong khung giờ **Sự Kiện Đêm Quỷ Dị `23:00 – 00:00`**, tỷ lệ rơi từ bậc Huyền Phẩm trở lên tại bản đồ ngoại ô được nhân đôi `×2`).*

---

## 6. Mốc Điều Kiện & Phí Thành Lập Tổ Chức (Sink Chuẩn)

| Tổ Chức | Điều Kiện Cảnh Giới & Nhiệm Vụ | Phí Thành Lập (Tham Chiếu) |
| :--- | :--- | :--- |
| **Bang Hội (Cấp 1)** | Hoàn thành Chính tuyến Chương 1 + Đạt **Khai Mạch Cảnh** | `500 Vàng` + `50 Linh Thạch` |
| **Gia Tộc (Cấp 1)** | Đạt **Ngưng Tinh Cảnh** + Sở hữu Cột Trụ / Class tương ứng | `1,000 Vàng` + `100 Linh Thạch` |
| **Tông Môn (Cấp 1)** | Bang Chủ của Bang Hội đạt **Cấp 3+** + Đạt **Linh Luân Cảnh** | `5,000 Vàng` + `500 Nguyên Linh Thạch` |
