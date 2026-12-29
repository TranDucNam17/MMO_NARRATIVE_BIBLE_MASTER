# ECONOMY & MONETIZATION — HỆ THỐNG TIỀN TỆ, KINH TẾ MỞ & DOANH THU

> **Trạng thái:** Đã chốt khung v1.0  
> **Liên kết trực tiếp:** [GAME_VISION_AND_CORE_LOOP.md](../01-project/GAME_VISION_AND_CORE_LOOP.md) | [SOCIAL_GUILDS_AND_TRADING.md](./SOCIAL_GUILDS_AND_TRADING.md) | [UPGRADE_AND_CRAFTING.md](./UPGRADE_AND_CRAFTING.md) | [BALANCING_AND_TABLES.md](./BALANCING_AND_TABLES.md)

---

## 1. Hệ Thống Tiền Tệ (Giao Thoa Hiện Đại × Tu Tiên)

Để phản ánh đúng bối cảnh **Đô thị Hiện đại va chạm Cổ giới Tu tiên**, nền kinh tế **Hỗn Nguyên Đại Lục** vận hành với **4 nhóm tiền tệ rõ ràng**:

| Nhóm | Tên Tiền Tệ | Bản chất & Quy đổi | Nguồn kiếm (Faucet) | Công dụng chính (Sink) |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Tiền Xu / Tiền Giấy** *(Hiện Đại)* | Tiền tệ phổ thông đô thị (`100 Xu = 1 Tiền Giấy`). | Nhiệm vụ Đô Thị / Tập Đoàn / Cục Điều Tra, quái khu Hiện đại, bán vật phẩm tạp hóa. | Mua đạn linh năng, linh kiện công nghệ, vé tàu điện/dịch chuyển, đập đồ cơ bản, mở rương. |
| **2** | **Đồng / Bạc / Vàng** *(Cổ Đại)* | Tiền tệ phổ thông tu giới (`100 Đồng = 1 Bạc`; `100 Bạc = 1 Vàng`). *(Có NPC Ngân Hàng Đô Thị quy đổi 2 chiều với Tiền Giấy).* | Rớt quái dã ngoại, bán trang bị/nguyên liệu, Nhiệm vụ Cổ Tông, Chợ giao dịch. | Mua đan dược, luyện đan/luyện khí, cường hóa `+1 → +16`, mở rộng Hành trang/Kho, phí lập Bang/Tông Môn. |
| **3** | **Linh Thạch & Nguyên Linh Thạch** *(5 Bậc Phẩm Giai)* | Tài nguyên tu luyện & chế tạo chia **5 bậc** *(Bậc 1 Sơ Giai → Bậc 5 **Kim Sắc**)* — khớp 5 bậc Tiến Giai. | Hấp thụ linh mạch, Phó bản Bí Cảnh, Siêu Quái, Boss Thế Giới, Chợ giao dịch. | **Đột phá Cảnh giới / Độ Kiếp**, **Tiến Giai Trang Bị (lên Kim Sắc)**, chế tạo Pháp bảo & giao dịch vật phẩm quý. |
| **4** | **Hỗn Nguyên Ngọc** *(Tiền Tệ Nạp)* | Tiền tệ cao cấp (Premium Currency). | Nạp trực tiếp; **Dân cày F2P kiếm được qua bán đồ trên Chợ/Đấu Giá, Đua Top, Sự kiện và Săn Boss Hàng Tuần**. | Mua gói tiện ích, Battle Pass, Cải trang/Thú cưỡi, Bùa Bảo Hiểm, Đá Khóa Dòng, Vật phẩm hỗ trợ treo máy & giao dịch Chợ. |

---

## 2. Sơ Đồ Dòng Chảy Kinh Tế (Faucet vs. Sink)

```mermaid
flowchart LR
    subgraph Faucet["Nguồn Sinh Tiền (Faucets)"]
        F1["Đánh Quái / Siêu Quái"]
        F2["Nhiệm Vụ Ngày / Chính Tuyến"]
        F3["Phó Bản Kinh Dị & Bí Cảnh"]
        F4["Boss Thế Giới & Boss Tuần"]
        F5["Nạp Hỗn Nguyên Ngọc"]
    end

    subgraph Market["Lưu Thông Tự Do (Player Economy)"]
        M1["Trade 1-1 & Thách Đấu Cá Cược"]
        M2["Chợ Ký Gửi & Đấu Giá<br/>(Cả Đồ Khóa & Không Khóa)"]
    end

    subgraph Sink["Van Xả Chống Lạm Phát (Sinks)"]
        S1["Thuế Chợ 5%"]
        S2["Đập Đồ +1..+16 & Tiến Giai Kim Sắc"]
        S3["Tẩy Luyện / Khảm Ngọc / Thức Tỉnh"]
        S4["3 Nghề Chế Tạo & Đột Phá Độ Kiếp"]
        S5["Phí Lập & Nâng Cấp Bang / Tông Môn / Gia Tộc"]
    end

    Faucet --> Market
    Market --> Sink
    Faucet --> Sink
```

---

## 3. Chính Sách Chống Lạm Phát (Anti-Inflation Guardrails)

1. **Thuế Chợ cố định `5%`** trên mọi giao dịch thành công bằng Vàng, Tiền Giấy hoặc Hỗn Nguyên Ngọc.
2. **Đốt tài nguyên theo cấp số nhân ở cuối game:** Cường hóa từ `+8 → +16+`, Tiến Giai 5 bậc lên **Kim Sắc** (yêu cầu *Linh Thạch Kim Sắc, Đá Nguyên Tố, Máu Linh Thú*), Tẩy Luyện & Ghép Ngọc (`3 → 1`).
3. **Chế tạo & Tiêu hao thực chiến:** Đan Thanh Tâm, Bùa Trấn Hồn (phục vụ Phó bản Kinh dị), Đan Độ Kiếp, Đạn Nguyên Tố tạo nhu cầu tiêu thụ đều đặn mỗi ngày.
4. **Điều kiện chặt khi lập tổ chức (Chống lập Bang rác / Clone):**
   - Muốn **lập Bang Hội** bắt buộc phải: **(a)** Hoàn thành mốc **Nhiệm Vụ Chính Tuyến** quy định, **(b)** Đạt tối thiểu **Đại Cảnh Giới nhất định** *(ví dụ: Khai Mạch Cảnh trở lên)*, và **(c)** Đóng khoản phí Vàng + Linh Thạch lập bang.
   - Nâng cấp Bang Hội (5 cấp), Tông Môn (5 cấp) và Gia Tộc (3 cấp) tiêu hao quỹ tài nguyên đóng góp từ toàn bộ thành viên.
5. **Giới hạn lượt Phó Bản:** Tối đa `2 lượt miễn phí + 2 lượt dùng vé/ngày` giúp nguồn vật phẩm hiếm không bị bơm quá đà vào thị trường.

---

## 4. Mô Hình Doanh Thu Thân Thiện Dân Cày (F2P-Friendly Monetization)

### 4.1. Nguyên Tắc Bất Biến
- **KHÔNG có hệ thống VIP (No-VIP Policy):** Loại bỏ hoàn toàn đặc quyền VIP theo mốc nạp để tránh cảm giác Pay-to-Win và giữ sân chơi công bằng giữa người nạp và dân cày.
- **Không bán trực tiếp Trang bị / Công pháp phá game trong Shop:** Mọi trang bị mạnh nhất (đồ Vĩnh Hằng, Kim Sắc, Dị Năng hiếm, Mảnh Xác Tộc Cổ Đại) đều phải đến từ **Săn Boss, Phó Bản, Chế Tạo và Giao Dịch giữa người chơi**.
- **Dân cày F2P kiếm được Hỗn Nguyên Ngọc:** Thông qua bán đồ hiếm/đồ có Thuộc Tính Ẩn trên Chợ, Săn Boss Hàng Tuần, Đua Top và Sự kiện.

### 4.2. Danh Mục Sản Phẩm Doanh Thu (Shop & Gói)
| Hạng mục | Mô tả | Ảnh hưởng cân bằng |
| :--- | :--- | :--- |
| **Gói Tân Thủ nhẹ** | Gói khởi đầu giá thấp (1 lần/tài khoản): ít Đan dược, Túi mở rộng hành trang, Cải trang khởi đầu. | Tiện ích khởi đầu, không tạo cách biệt lâu dài. |
| **Thẻ Tháng** | Nhận một lượng **Hỗn Nguyên Ngọc** nhỏ mỗi ngày khi đăng nhập + Phù dịch chuyển nhanh. | Thân thiện, giữ chân người chơi đều đặn. |
| **Battle Pass (Sổ Tay Tu Hành)** | Gồm 2 nhánh (*Miễn Phí* & *Nâng Cao*) theo mùa 30–45 ngày; hoàn thành nhiệm vụ ngày/tuần để nhận Cải trang mùa, Nguyên liệu chế tạo, Linh Thạch, Hỗn Nguyên Ngọc. | Khuyến khích **chơi thật**, thưởng theo công sức. |
| **Ngoại Trang & Tiện Ích** | **Cải Trang** (thẩm mỹ / tiện ích cân bằng), **Thú Cưỡi / Phương Tiện Hiện Đại**, **Mở rộng Hành Trang & Rương Kho**. | Không bán sức mạnh áp đảo. |
| **Vật Phẩm Hỗ Trợ Nâng Cấp** | **Bùa Bảo Hiểm Cường Hóa**, **Đá Khóa Dòng Tẩy Luyện**, **Thẻ Đổi Tên / Tẩy Điểm Tiềm Năng**. | Tiết kiệm rủi ro/thời gian (cũng có thể rơi từ Boss/Sự kiện). |
| **Vật Phẩm Hỗ Trợ Treo Máy** | Vật phẩm tiêu hao cho phép hỗ trợ đánh quái trong **thời gian giới hạn mỗi ngày** *(ví dụ tối đa 2 giờ/ngày)* cho người bận rộn. | Không thay thế thao tác tay ở Boss, Phó bản Kinh dị & PK. |
