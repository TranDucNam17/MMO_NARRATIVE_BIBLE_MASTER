# SOCIAL, GUILDS & TRADING — HỆ THỐNG CỘNG ĐỒNG, TỔ CHỨC & GIAO DỊCH

> **Trạng thái:** Đã chốt khung v1.0  
> **Liên kết trực tiếp:** [ITEMS_AND_INVENTORY.md](./ITEMS_AND_INVENTORY.md) | [COMPANIONS_PETS_AND_MOUNTS.md](./COMPANIONS_PETS_AND_MOUNTS.md) | [ECONOMY_AND_MONETIZATION.md](./ECONOMY_AND_MONETIZATION.md) | [PVP_PK_AND_SANITY.md](./PVP_PK_AND_SANITY.md)

---

## 1. Hệ Thống 3 Cấp Tổ Chức Cộng Đồng (Bang Hội – Tông Môn – Gia Tộc)

**Hỗn Nguyên Đại Lục** xây dựng cấu trúc cộng đồng 3 tầng độc đáo, tạo sự gắn kết từ nhóm nhỏ chuyên môn đến liên minh đại thế lực:

```mermaid
flowchart TD
    TM["Tông Môn (5 Cấp)<br/>Liên minh 5 -> 13 Bang Hội (Tối đa ~390 người)"] --> BH["Bang Hội (5 Cấp)<br/>10 -> 30 Thành viên (Chiến đấu & Lãnh địa)"]
    GT["Gia Tộc (3 Cấp)<br/>15 -> 25 Thành viên (Theo Cột Trụ / Class)"] -. "Cộng hưởng chuyên môn" .-> BH
```

### 1.1. Bang Hội (5 Cấp — Đơn Vị Chiến Đấu Nòng Cốt)
- **Quy mô:** Cấp 1 tối đa **`10` người**, mỗi lần lên 1 cấp tăng thêm **`+5` người**.
  - `Cấp 1: 10` | `Cấp 2: 15` | `Cấp 3: 20` | `Cấp 4: 25` | `Cấp 5: 30 thành viên`.
- **Chức năng chính:** Quỹ Bang, **Lãnh Địa Bang Hội**, Boss Bang Hội, Phó bản Doanh Trại Bang, Hộ Pháp Độ Kiếp cho thành viên và tham gia **Tranh Đoạt Lãnh Địa hàng tuần**.

### 1.2. Tông Môn (5 Cấp — Liên Minh Các Bang Hội)
- **Quy mô:** Cấp 1 chứa tối đa **`5` Bang Hội**, mỗi lần lên 1 cấp tăng thêm **`+2` Bang Hội**.
  - `Cấp 1: 5 Bang` | `Cấp 2: 7 Bang` | `Cấp 3: 9 Bang` | `Cấp 4: 11 Bang` | `Cấp 5: 13 Bang` *(quy mô liên minh lên tới `390` người)*.
- **Chức năng chính:** Liên minh đánh **Chiến Trường Phe Phái**, đại chiến Tông Môn, chia sẻ **Buff Tông Môn** toàn liên minh và mở khóa **Bí Cảnh / Truyền Thừa Tông Môn**.

### 1.3. Gia Tộc (3 Cấp — Tổ Chức Theo Cột Trụ / Class Nhân Vật)
- **Quy mô:** Cấp 1 tối đa **`15` người**, mỗi lần lên 1 cấp tăng thêm **`+5` người**.
  - `Cấp 1: 15` | `Cấp 2: 20` | `Cấp 3: 25 thành viên`.
- **Đặc trưng độc đáo:** **Áp dụng riêng theo từng Cột Trụ / Class nhân vật** *(ví dụ: Gia Tộc Kiếm Sĩ, Gia Tộc Cơ Giáp Sư, Gia Tộc Phong Ấn Sư...)* — nơi người chơi cùng sở trường chia sẻ kinh nghiệm Build, trao đổi Công pháp chuyên biệt và kích hoạt **Buff Gia Tộc theo Class**.

---

## 2. Tổ Đội (Party), Kết Bạn & Song Tu Đạo Lữ

### 2.1. Tổ Đội (Party)
- **Quy mô:** Tối đa **`4 – 6` người** (`4` cho Phó bản Kinh Dị Top-Down, tối đa `6` cho Săn Boss Thế Giới & Hang Động 2D Platform).
- **Quyền lợi Tổ Đội:**
  - Chia sẻ **EXP & Tiềm Năng** khi đánh quái cùng Khu (có thưởng bonus nhẹ `+5% – 15%` khuyến khích lập đội).
  - Chia sẻ tiến độ Nhiệm vụ Ngày và bảng sát thương tổ đội khi săn Boss.
  - Hiển thị thanh HP & **Thanh Lý Trí (Sanity)** của từng thành viên để **Trợ Thủ** kịp thời hồi máu/thanh tẩy.

### 2.2. Kết Bạn & Hệ Thống Đạo Lữ (Song Tu)
- **Danh sách Bạn bè / Chặn (Blacklist):** Theo dõi trạng thái Online/Offline, Khu đang đứng và gửi thư nhanh.
- **Đạo Lữ (Song Tu):**
  - Liên kết trực tiếp với cơ chế **chia sẻ `50%` → `100%` mọi chỉ số thuộc tính** (khi dùng *Khế Ước Song Tu Đặc Biệt*) tại [COMPANIONS_PETS_AND_MOUNTS.md](./COMPANIONS_PETS_AND_MOUNTS.md).
  - **Điểm Thân Mật:** Tích lũy khi cùng đánh quái, đi Phó bản, tặng hoa/vật phẩm hoặc làm **Nhiệm Vụ Đạo Lữ** hàng ngày.
  - **Mở khóa đặc quyền theo mốc Thân Mật:** Kỹ năng dịch chuyển tức thời tới bên Đạo Lữ (cùng Tầng Giới), danh hiệu đôi, hiệu ứng hào quang khi đứng cạnh nhau.

---

## 3. Hệ Thống Giao Tiếp (Chat & Thư Tín)

### 3.1. Các Kênh Chat Chuẩn
1. **Khu (Local):** Hiện bóng chat trên đầu nhân vật trong cùng Khu.
2. **Thế Giới (World):** Toàn server nhìn thấy (có hồi chiêu `15s` hoặc dùng Loa Thế Giới để chống spam).
3. **Bang Hội / Tông Môn / Gia Tộc:** Kênh riêng cho từng cấp tổ chức.
4. **Tổ Đội (Party)** & **Nhắn Riêng (Whisper 1-1)**.
- **Tính năng gắn Link Vật Phẩm:** Cho phép nhấn giữ vật phẩm trong Hành trang để gửi thẻ xem trước (chỉ số, cấp cường hóa, dòng ẩn) lên khung chat giúp rao bán và khoe đồ thuận tiện.

### 3.2. Hệ Thống Thư (Mail)
- Nhận quà sự kiện, **Quà Top 1–10 / Tham Gia Boss Thế Giới**, tiền bán đồ từ Chợ/Ký Gửi và thư đền bù từ GM.

---

## 4. Hệ Thống Giao Dịch Tự Do (Trade 1-1 & Chợ / Sàn Đấu Giá)

Đảm bảo triết lý **Kinh tế mở — Dân cày sống khỏe**: cho phép giao dịch tự do **cả Đồ Không Khóa lẫn Đồ Có Khóa** *(trừ quà tặng tân thủ miễn phí)*.

### 4.1. Giao Dịch Trực Tiếp (Trade 1-1)
- **Phí giao dịch:** Miễn thuế (hoặc phí Vàng cố định rất nhỏ).
- **Cơ chế chống lừa đảo (Anti-Scam 2 Bước):**
  1. Hai bên bỏ vật phẩm/tiền tệ vào khung và bấm **Khóa Khung Giao Dịch**.
  2. Nếu một bên thay đổi bất kỳ vật phẩm hoặc số tiền nào, trạng thái Khóa của **cả hai bên tự động hủy** và phải đếm ngược **`3 giây`** mới được bấm **Xác Nhận Hoàn Tất**.

### 4.2. Chợ / Ký Gửi & Sàn Đấu Giá (Auction House — Kiểu Shinwa NSO / Ký Gửi NRO)
- **Đơn vị niêm yết:** Người chơi tự chọn bán bằng **Vàng** hoặc **Tiền Tệ Nạp (Ngọc / Lượng)** → tạo cầu nối trực tiếp để **dân cày F2P bán đồ hiếm kiếm tiền tệ nạp**.
- **Thuế sàn giao dịch:** Thu **`5%`** trên giá trị giao dịch thành công *(người bán chịu)* — đóng vai trò van xả chống lạm phát quan trọng nhất của nền kinh tế.
- **Thời hạn ký gửi:** `24 giờ` hoặc `48 giờ`; hết hạn chưa bán được sẽ tự hoàn vật phẩm về **Thư**.
- **Bộ lọc tìm kiếm thông minh:** Lọc theo *Loại vật phẩm, 12 Cột Trụ, Tầng Giới/Level, 7 Phẩm Chất, 5 Bậc Tiến Giai (Kim Sắc), Đồ Có Khóa (có Thuộc Tính Ẩn)* và sắp xếp theo giá tăng/giảm.
- **Khu Đấu Giá Đồ Hiếm (Auction):** Dành cho vật phẩm cực phẩm (đồ Vĩnh Hằng, Mảnh Cải Trang Tộc Cổ Đại, Khế Ước Song Tu Đặc Biệt, Lõi Boss) cho phép người chơi trả giá cạnh tranh trong khung giờ cố định.
