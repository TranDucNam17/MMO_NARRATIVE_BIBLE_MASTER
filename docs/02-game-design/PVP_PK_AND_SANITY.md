# PVP, PK & SANITY — HỆ THỐNG CHIẾN ĐẤU NGƯỜI CHƠI & CƠ CHẾ KINH DỊ

> **Trạng thái:** Đã chốt khung v1.0  
> **Liên kết trực tiếp:** [SKILLS_AND_ELEMENTS.md](./SKILLS_AND_ELEMENTS.md) | [PROGRESSION_AND_REALMS.md](./PROGRESSION_AND_REALMS.md) | [COMBAT_AND_FORMULAS.md](../03-architecture/COMBAT_AND_FORMULAS.md) | [SECURITY_AND_ANTICHEAT.md](../05-ops-qa/SECURITY_AND_ANTICHEAT.md)

---

## 1. Cơ Chế PK Ngoài Bản Đồ (Open-World PK)

### 1.1. Phân Loại Khu Vực PK
- **Khu An Toàn (Safe Zone):** Đô Thị Huyền Minh, Trường THPT Khải Nguyên, khu vực Học viện/Chợ — **cấm PK hoàn toàn**.
- **Khu Tranh Chấp (Contested Zone):** Bãi quái dã ngoại, khu vực săn Boss Thế Giới — cho phép **Bật Cờ** và **Đồ Sát (Cờ Đen)**.
- **Khu Chiến Trường / Vùng Cấm (Free-PK Zone):** Chiến trường phe phái, vùng tranh đoạt lãnh địa, một số bí cảnh cổ đại — **PK tự do, không tích Điểm Sát Khí**.

### 1.2. Hệ Thống Cờ Màu & Cờ Đen (Đồ Sát)

| Chế độ | Luật giao tranh | Điểm Sát Khí & Truy Nã |
| :--- | :--- | :--- |
| **Hòa Bình (Không Cờ)** | Không thể chủ động đánh người khác; chỉ tự vệ khi bị Cờ Đen tấn công. | Không tăng. |
| **Bật Cờ Màu** *(Đỏ, Xanh, Vàng, Tím...)* | Tự do giao chiến giữa các người chơi **khác màu cờ** (kiểu NRO); đồng đội cùng màu cờ không đánh trúng nhau. | **Không tăng Sát Khí.** |
| **Cờ Đen (Đồ Sát)** | Có thể tấn công **bất kỳ người chơi nào** ngoài Khu An Toàn. | Hạ gục người chơi Hòa Bình sẽ tích **Điểm Sát Khí**. Sát Khí vượt ngưỡng sẽ kích hoạt lệnh **Truy Nã của Cục Điều Tra Quỷ Dị**. |

### 1.3. Hậu Quả Khi Bị Hạ Trong PK & Hệ Thống Cá Cược (Wager Duel)
- **Người chơi Hòa Bình / Bật Cờ Màu bị hạ:** Hồi sinh về Khu An Toàn gần nhất (hoặc dùng vật phẩm hồi sinh tại chỗ), **không bị rớt trang bị đang mặc** để tránh gây ức chế bỏ game.
- **Kẻ mang Cờ Đen / Bị Truy Nã bị hạ:**
  - Người hạ gục nhận **Tiền thưởng Truy Nã** từ Cục Điều Tra Quỷ Dị.
  - Kẻ bị Truy Nã có tỷ lệ rớt một phần **vàng / vật phẩm không khóa** trong hành trang (tùy mức độ Truy Nã), đồng thời **Điểm Sát Khí & mức Truy Nã bị giảm xuống** sau khi đền tội.
- **Thách Đấu Cá Cược PK (Wager Duel):**
  - Hai người chơi có thể chủ động gửi lời mời **Thách Đấu PK có đặt cược** (tài nguyên, vàng, công pháp, pháp bảo không khóa).
  - Vật phẩm/tài nguyên cược được **hệ thống trung gian giữ tạm** trong suốt trận đấu; người thắng tự động nhận toàn bộ phần cược, đồng thời cập nhật giảm/điều chỉnh điểm sát khí & truy nã theo quy định trận đấu.
  - *(Ghi chú bảo mật: Mọi trận cá cược đều ghi log server đầy đủ và chỉ áp dụng cho vật phẩm **không khóa** để chống lạm dụng chuyển đồ trái phép — chi tiết tại [SECURITY_AND_ANTICHEAT.md](../05-ops-qa/SECURITY_AND_ANTICHEAT.md)).*

---

## 2. Các Chế Độ PvP Có Tổ Chức

| Chế độ | Quy mô & Lịch trình | Mô tả & Phần thưởng |
| :--- | :--- | :--- |
| **Lôi Đài (1v1 & 3v3)** | Mở hàng ngày / Đấu xếp hạng theo mùa | Đấu trường công bằng chia bậc theo **Tầng Giới / Level**; không rớt đồ, không tăng sát khí. Nhận điểm Lôi Đài đổi Bí kíp, Cải trang và danh hiệu mùa. |
| **Chiến Trường Phe Phái** | Hoạt động lớn theo khung giờ cố định *(kiểu Hắc Bạch Chiến Trường NSO)* | Hai phe lớn đối đầu: **Phe Trật Tự** (*Học Viện & Đô Thị*) vs **Phe Hỗn Loạn** (*Liên Minh Ma Vực & Thế Lực Ngầm*). Phá trụ, hộ tống tài nguyên, hạ tướng địch để tích **Chiến Công**. |
| **Tranh Đoạt Lãnh Địa Bang Hội** | Định kỳ hàng tuần (Cuối tuần) | Các Bang hội / Tông môn giao chiến chiếm giữ cứ điểm bản đồ. Bang thắng được hưởng **thuế giao dịch khu vực**, bãi quái/Boss bang độc quyền và buff chỉ số toàn bang. |

---

## 3. Cơ Chế Kinh Dị Thực Chiến — Thanh Lý Trí / Tâm Ma (Sanity)

Để yếu tố **Kinh dị** không chỉ dừng ở bối cảnh, mọi nhân vật đều sở hữu **Thanh Lý Trí (Sanity: `0% → 100%`)** hiển thị cạnh HP/MP khi tiến vào khu vực nguy hiểm.

### 3.1. Các Nguồn Làm Suy Giảm Lý Trí
- Đứng trong **Vùng Cấm / Bản đồ Quỷ Dị** hoặc **Phó bản Kinh dị (Top-down)** mà không có bùa/ánh sáng bảo vệ.
- Trúng đòn từ quái vật, Boss hoặc kỹ năng thuộc hệ **Quỷ Dị**.
- Lạm dụng kỹ năng hệ **Hư Vô** (đánh đổi Lý Trí lấy sát thương xuyên kháng cực lớn).
- Vi phạm quy tắc sinh tồn trong **Phó Bản Quy Tắc Quái Đàm** hoặc đối đầu **Tâm Ma khi Độ Kiếp**.

### 3.2. Các Mốc Trạng Thái Lý Trí (Sanity Thresholds)

```mermaid
flowchart LR
    S1["100% - 60%<br/>Tỉnh Táo<br/>(Chiến đấu bình thường)"] --> S2["59% - 30%<br/>Bất Ổn<br/>(Âm thanh lạ, nhiễu màn hình nhẹ)"]
    S2 --> S3["29% - 1%<br/>Nguy Kịch<br/>(Tắt Mini-map, Quái Ảo Ảnh, +Sát thương Quỷ Dị nhận vào)"]
    S3 --> S4["0%<br/>Tẩu Hỏa Nhập Ma<br/>(Mất kiểm soát / Đảo phím / Dễ gục nhanh)"]
```

| Mốc Lý Trí | Trạng thái | Hiệu ứng thực chiến (Gameplay & Audio/Visual) |
| :---: | :--- | :--- |
| **100% – 60%** | **Tỉnh Táo** | Không có hiệu ứng bất lợi. |
| **59% – 30%** | **Bất Ổn** | Bắt đầu xuất hiện tiếng thì thầm/âm thanh lạ, viền màn hình tối nhẹ; giảm nhẹ độ chính xác khi dùng kỹ năng tụ lực. |
| **29% – 1%** | **Nguy Kịch** | **Tắt Mini-map**, tầm nhìn bị thu hẹp (sương mù), xuất hiện **Quái Ảo Ảnh** gây nhiễu (chỉ người bị tụt Lý Trí mới thấy), và **tăng thêm sát thương nhận vào từ hệ Quỷ Dị**. |
| **0%** | **Tẩu Hỏa Nhập Ma** | Nhân vật rơi vào trạng thái **Mất Kiểm Soát** (đảo ngược phím di chuyển trong vài giây, tự rút HP liên tục hoặc không thể dùng kỹ năng hồi phục cho đến khi được thanh tẩy / hồi Lý Trí lên trên 15%). |

### 3.3. Bốn Cách Hồi Phục & Bảo Vệ Lý Trí
1. **Rời vùng nguy hiểm:** Trở về **Khu An Toàn** (Đô Thị Huyền Minh, điểm cắm trại có ánh sáng) để tự động hồi phục Lý Trí nhanh chóng.
2. **Vật phẩm tiêu hao:** Sử dụng **Đan Dược Thanh Tâm**, **Bùa Trấn Hồn** hoặc thiết bị ổn định sóng não (Trang bị Hiện đại).
3. **Hỗ trợ từ Kỹ năng & Tổ đội:** Kỹ năng thanh tẩy của hệ **Ánh Sáng** và vai trò **Trợ Thủ** (giúp Trợ Thủ trở thành vị trí cực kỳ được săn đón khi đi Phó bản Kinh dị!).
4. **Tu luyện Nhánh Linh Hồn:** Nâng cao cảnh giới **Linh Hồn** (*Phàm Hồn → Vĩnh Hằng Chi Hồn*) giúp tăng **giới hạn Lý Trí tối đa** và **kháng tốc độ tụt Lý Trí**.

---

## 4. Khung Cơ Chế "Phó Bản Quy Tắc Quái Đàm" (Top-Down Horror)

Trong các phó bản đặc biệt (góc nhìn Top-down, sinh ra từ **Tâm Ma của Thiên Đạo**), ngoài việc đánh quái, người chơi nhận được một **Tờ Quy Tắc Sinh Tồn** (3–5 luật ngẫu nhiên mỗi màn). Ví dụ:
- *Luật Ánh Sáng:* Khi đèn hành lang nhấp nháy đỏ, phải đứng yên trong 3 giây (di chuyển sẽ bị trừ 25% Lý Trí và bị thực thể truy sát).
- *Luật Giả Mạo:* Trong tổ đội sẽ xuất hiện 1 NPC/đồng đội giả không có bóng hoặc nói câu sai quy tắc — tấn công nhầm đồng đội thật hoặc tin kẻ giả đều kích hoạt bẫy.
- *Luật Thanh Âm:* Khi nghe tiếng chuông trường học vang lên, phải chạy vào phòng an toàn trước khi hết đếm ngược.

*(Chi tiết thiết kế từng phó bản sẽ được triển khai cụ thể tại [QUESTS_DUNGEONS_AND_EVENTS.md](./QUESTS_DUNGEONS_AND_EVENTS.md)).*
