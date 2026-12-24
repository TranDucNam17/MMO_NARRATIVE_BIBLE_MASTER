# ITEMS & INVENTORY — HỆ THỐNG VẬT PHẨM, TRANG BỊ & HÀNH TRANG

> **Trạng thái:** Đã chốt khung v1.0  
> **Liên kết trực tiếp:** [CLASSES.md](./CLASSES.md) | [UPGRADE_AND_CRAFTING.md](./UPGRADE_AND_CRAFTING.md) | [SOCIAL_GUILDS_AND_TRADING.md](./SOCIAL_GUILDS_AND_TRADING.md) | [UI_UX_AND_CONTROLS.md](../04-client-assets/UI_UX_AND_CONTROLS.md)

---

## 1. Phân Loại 7 Nhóm Vật Phẩm Chính

| # | Nhóm vật phẩm | Ví dụ tiêu biểu | Xếp chồng (Stack) |
| :-: | :--- | :--- | :---: |
| **1** | **Vũ Khí & Trang Bị** | Trường Kiếm, Súng Linh Năng, Giáp Công Nghệ, Nhẫn, Ngọc Bội... | `1` *(có chỉ số riêng)* |
| **2** | **Ô Đặc Trưng (Build 3 Nhánh)** | Lõi Công Nghệ / Cơ Giáp, Pháp Bảo, Cải Trang, Linh Thú / Thú Cưỡi. | `1` |
| **3** | **Công Pháp, Bí Kíp & Dị Năng** | Sách Công pháp vũ khí, Bí kíp Boss, Mảnh Sáng Tạo Công Pháp, Hạt Dị Năng. | `1` *(mảnh: `999`)* |
| **4** | **Vật Phẩm Tiêu Hao** | Đan hồi HP/MP, **Đan Thanh Tâm**, **Bùa Trấn Hồn**, Đan Đột Phá, **Vật phẩm Hỗ trợ Treo máy**, Phù dịch chuyển. | `999` |
| **5** | **Nguyên Liệu & Cường Hóa** | Đá Cường Hóa, Ngọc Khảm, Thảo dược Luyện đan, Linh kiện Cơ khí, Mảnh Hư Vô. | `999` |
| **6** | **Rương & Hộp Quà** | Rương Kết Liễu Boss, Rương Top Damage, Túi Quà Tham Gia, Rương Phó Bản. | `99` |
| **7** | **Vật Phẩm Nhiệm Vụ & Tiền Tệ** | Thẻ Cộng Tác Viên Cục Điều Tra, Chìa khóa Phó bản, Linh Thạch, Vàng. | `999` *(Tab riêng)* |

---

## 2. Hệ Thống 14 Ô Trang Bị Trên Người Nhân Vật (Equipment Slots)

### 2.1. Nhóm Song Vũ Khí (2 Ô)
- **Vũ Khí 1 (Chính)** & **Vũ Khí 2 (Phụ):** Thuộc 1 trong 12 Cột Trụ Nguyên Bản.
- **Quy chuẩn UX tương tác:** Khi người chơi **nhấn (click/tap) vào ô Vũ Khí 1 hoặc Vũ Khí 2** trên bảng nhân vật, giao diện sẽ **mở thẳng Tab chi tiết riêng của vũ khí đó** (hiển thị Công pháp đang gắn, 5 kỹ năng mặc định của vũ khí, cấp cường hóa, lỗ ngọc khảm và dòng thuộc tính ẩn).

### 2.2. Nhóm Phòng Cụ & Trang Sức Chuẩn (8 Ô)
1. **Mũ / Nón** *(tăng HP, MDEF, Kháng Lý Trí)*
2. **Áo / Giáp** *(tăng HP, PDEF, MDEF)*
3. **Quần** *(tăng HP, PDEF, Kháng CC)*
4. **Giày** *(tăng MoveSpd, JumpPower, Né Tránh)*
5. **Găng / Hộ Uyển** *(tăng PATK/MATK, Chính Xác, Tốc Đánh)*
6. **Nhẫn Trái** *(tăng Chí Mạng, Xuyên Phá, Nguyên Tố)*
7. **Nhẫn Phải** *(tăng Chí Mạng, Hút Máu, Giảm Hồi Chiêu)*
8. **Dây Chuyền / Ngọc Bội** *(tăng MP, Hồi Nguyên Khí, Kháng Quỷ Dị)*

### 2.3. Nhóm Ô Đặc Trưng Hỗn Nguyên Đại Lục (4 Ô)
9. **Lõi Công Nghệ / Cơ Giáp** *(Nhánh Hiện Đại — cung cấp kỹ năng kích hoạt công nghệ & chỉ số đặc biệt)*
10. **Pháp Bảo** *(Nhánh Tu Tiên — cung cấp hiệu ứng chủ động/bị động, hỗ trợ Độ Kiếp & PK)*
11. **Cải Trang / Ngoại Trang** *(Thay đổi ngoại hình nhân vật + cộng chỉ số/nội tại đặc thù kiểu NRO)*
12. **Thú Cưỡi / Linh Thú** *(Tăng tốc độ di chuyển trên bản đồ & cộng hưởng chỉ số chiến đấu)*

---

## 3. Hệ Thống 7 Bậc Phẩm Chất / Độ Hiếm (Rarity Tiers)

Mọi trang bị, vũ khí, công pháp, pháp bảo và dị năng đều tuân theo **7 bậc phẩm chất** chuẩn:

| Bậc | Tên Phẩm Chất | Màu hiển thị | Dòng phụ ngẫu nhiên | Dòng Thuộc Tính Ẩn *(khi Khóa)* | Lỗ Khảm Ngọc tối đa |
| :-: | :--- | :---: | :---: | :---: | :---: |
| **1** | **Phàm Phẩm** | Trắng (`#FFFFFF`) | `0 – 1` dòng | `1` dòng | `1` lỗ |
| **2** | **Linh Phẩm** | Lục (`#2ECC71`) | `1 – 2` dòng | `1` dòng | `2` lỗ |
| **3** | **Huyền Phẩm** | Lam (`#3498DB`) | `2 – 3` dòng | `2` dòng | `3` lỗ |
| **4** | **Địa Phẩm** | Tím (`#9B59B6`) | `3 – 4` dòng | `2` dòng | `4` lỗ |
| **5** | **Thiên Phẩm** | Cam/Vàng (`#F39C12`) | `4 – 5` dòng | `3` dòng | `5` lỗ |
| **6** | **Thánh Phẩm** | Đỏ (`#E74C3C`) | `5 – 6` dòng | `3` dòng | `6` lỗ |
| **7** | **Vĩnh Hằng Phẩm** | Cầu Vồng / Hỗn Nguyên | `6` dòng + 1 Nội tại Độc Bản | `4` dòng *(có hiệu ứng đặc biệt)* | `7` lỗ |

---

## 4. Cơ Chế "Khóa / Không Khóa" & Quy Tắc Giao Dịch Tự Do

### 4.1. Khác Biệt Giữa Đồ Không Khóa & Đồ Có Khóa
- **Đồ Không Khóa (Trạng thái mặc định khi rơi từ Quái / Boss / Phó Bản):**
  - Hiển thị đầy đủ **Chỉ số Chính** + **Dòng Thuộc Tính Phụ**.
- **Đồ Có Khóa (Trạng thái Khóa / Khai Ấn):**
  - Khi người chơi kích hoạt trạng thái **Khóa** cho trang bị, món đồ sẽ **mở khóa và xuất hiện thêm các Dòng Thuộc Tính Ẩn** (từ `1` đến `4` dòng tùy theo Phẩm Chất — ví dụ: *+12% Sát thương Chí mạng, +15% Kháng Quỷ Dị, +1 cấp Kỹ năng Công Pháp...*).
  - Tạo động lực rõ rệt để người chơi đầu tư khai phá sức mạnh tiềm ẩn của trang bị (giống cảm giác săn đồ có dòng ẩn cực phẩm ở NSO/NRO).

### 4.2. Quy Tắc Giao Dịch Mở (Chợ Tự Do Cho Dân Cày)
- **Không giới hạn giao dịch giữa Đồ Không Khóa và Đồ Có Khóa:** Cả hai loại đều có thể đưa lên **Chợ / Sàn Đấu Giá**, **Giao dịch trực tiếp (Trade)** hoặc đặt cược trong **Thách Đấu Cá Cược PK**.
- Nhờ cơ chế này, dân cày may mắn khai ấn ra một món **Đồ Có Khóa có dòng Thuộc Tính Ẩn cực phẩm** hoàn toàn có thể bán lại với giá cực cao để kiếm **tiền tệ nạp**!
- *(Ghi chú chống lạm dụng kinh tế: Chỉ riêng nhóm **Quà Tặng Tân Thủ Miễn Phí** của nhiệm vụ 20 phút đầu mới gắn nhãn `Quà Tân Thủ — Không Giao Dịch` nhằm chống tạo hàng loạt tài khoản clone farm quà; toàn bộ đồ cày từ quái/Boss/chế tạo đều tuân thủ luật giao dịch tự do).*

---

## 5. Hệ Thống Hành Trang (Inventory) & Rương Kho

| Không gian chứa | Ô khởi đầu | Ô tối đa | Cách mở rộng |
| :--- | :---: | :---: | :--- |
| **Hành Trang Nhân Vật** | **40 ô** | **150 ô** | Dùng Vàng, hoàn thành mốc Cảnh Giới, hoặc dùng *Túi Mở Rộng Hành Trang*. |
| **Rương Kho Đô Thị** *(tại NPC Thủ Kho Đô Thị Huyền Minh & các thành lớn)* | **50 ô** | **200 ô** | Dùng Vàng hoặc *Chìa Khóa Mở Rộng Kho*. |
| **Túi Nhiệm Vụ (Tab Riêng)** | **Không giới hạn** | — | Chứa riêng vật phẩm nhiệm vụ để không chiếm ô Hành Trang chính. |

### Tính năng Tiện ích Hành Trang (QoL — Tối ưu cho Mobile & PC)
- **Bộ lọc nhanh theo Tab:** `Tất cả` | `Trang bị` | `Tiêu hao` | `Nguyên liệu` | `Bí kíp/Dị năng`.
- **Nút Sắp xếp tự động (Auto-Sort):** Sắp xếp theo Phẩm chất (Vĩnh Hằng → Phàm Phẩm) và Loại vật phẩm.
- **Nút Bán nhanh / Phân giải nhanh:** Cho phép chọn nhanh toàn bộ đồ *Phàm Phẩm / Linh Phẩm* dư thừa để bán lấy Vàng hoặc phân giải lấy **Đá Cường Hóa / Nguyên liệu**.
- **Bảo vệ chống xóa/bán nhầm:** Cảnh báo 2 lớp khi bán hoặc phân giải trang bị từ bậc **Địa Phẩm (Tím)** trở lên hoặc trang bị đã cường hóa.
