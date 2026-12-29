# ZONES & SERVER LOOP — KIẾN TRÚC CHIA KHU, VÒNG LẶP SERVER & AOI

> **Trạng thái:** Đã chốt khung v1.0  
> **Liên kết trực tiếp:** [ARCHITECTURE.md](./ARCHITECTURE.md) | [MAPS_AND_LEVEL_DESIGN.md](../02-game-design/MAPS_AND_LEVEL_DESIGN.md) | [MONSTERS_AND_BOSSES.md](../02-game-design/MONSTERS_AND_BOSSES.md)

---

## 1. Kiến Trúc Chia Khu (Zone / Channel System — Chất NRO/NSO)

### 1.1. Quy Chuẩn Dung Lượng Khu
- **Bản đồ Dã Ngoại / Bãi Quái:** Khởi tạo mặc định **`10 – 20 Khu`** (`Zone 0 → Zone 19`), sức chứa tối đa **`15 – 20` người / khu**.
- **Thành Phố Chính (Đô Thị Huyền Minh / Trường THPT Khải Nguyên):** Sức chứa cao hơn (**`40 – 60` người / khu**) để tạo cảm giác đô thị nhộn nhịp, đông vui giao dịch.
- **Tự Động Mở Khu Động (Dynamic Scaling):** Khi toàn bộ khu của một bản đồ đạt `≥ 85%` sức chứa (ví dụ lúc mở server hoặc giờ Đêm Quỷ Dị), Server tự động mở thêm Khu mới (`Zone 20, 21...`) và tự dọn dẹp khi khu trống lâu.
- **Khu Phòng Riêng (Dynamic Instance):** Mỗi lượt vào **Phó Bản Kinh Dị Top-Down**, **Bí Cảnh**, **Doanh Trại**, **Lôi Đài** hoặc **Độ Kiếp** sẽ tạo một `ZoneInstance` độc lập trên Instance Server và tự hủy sau khi hoàn thành/hết giờ.

### 1.2. Quy Tắc Đổi Khu (Chống Né PK & Chống Dupe)
- Hồi chiêu đổi khu: **`10 – 15 giây`**.
- **Chặn đổi khu khi đang giao chiến PvP:** Nếu nhân vật vừa gây hoặc nhận sát thương PvP trong `5 giây` gần nhất → từ chối đổi khu.
- **Chặn đổi khu khi đang giao dịch/mở kèo cược:** Bắt buộc đóng khung Trade / hoàn tất trận cá cược mới được đổi khu (ngăn triệt để lỗi Race Condition dupe đồ).

---

## 2. Mô Hình Actor-Per-Zone & Vòng Lặp Server (Fixed Tick Rate)

### 2.1. Tại Sao Dùng Single-Threaded Loop Cho Mỗi Zone?
- Trong MMO .NET, nếu nhiều luồng (threads) cùng sửa HP quái, nhặt cùng 1 món đồ trên đất hoặc tính sát thương Boss trong 1 Khu sẽ dễ gây lỗi **Race Condition / Deadlock / Dupe vật phẩm rơi**.
- **Giải pháp chuẩn:** Mỗi `Zone` chạy trên **1 hàng đợi lệnh tuần tự (Single-threaded Actor / Channel Queue)**, còn nhiều `Zone` khác nhau chạy song song trên Thread Pool đa nhân của .NET.
- Nhờ vậy: **trong nội bộ 1 Khu hoàn toàn không cần `lock` phức tạp**, mọi thao tác đánh quái, tranh Last Hit Boss, nhặt đồ rơi trên đất đều tuần tự, chính xác tuyệt đối `100%`!

### 2.2. Chu Kỳ Vòng Lặp Chuẩn (`20 Hz` = `50ms / Tick`)

```mermaid
flowchart LR
    T0["Bắt đầu Tick (50ms)"] --> T1["1. Xử lý Input Queue<br/>(Di chuyển, Skill, Đổi Vũ Khí, Nhặt đồ)"]
    T1 --> T2["2. Cập nhật Combat & Buff<br/>(Hitbox, DoT, CC, Trừ/Hồi Lý Trí)"]
    T2 --> T3["3. Cập nhật AI Quái & Boss<br/>(State Machine, Telegraph, Quy Tắc)"]
    T3 --> T4["4. Kiểm tra Hồi Sinh & Vật Phẩm Rơi<br/>(Hết 20s ưu tiên -> Mở nhặt tự do)"]
    T4 --> T5["5. Gom Gói Tin & Broadcast AOI<br/>(Gửi Delta State về Client)"]
```

- **Tần số Tick:**
  - Bản đồ thường, khu Boss, Phó bản, Lôi Đài: **`20 Hz` (`50ms/tick`)** — đủ nhạy cho combat 2D Platform, né Laser Boss và PK.
  - Khu An Toàn (Đô Thị Huyền Minh): có thể hạ xuống **`10 Hz` (`100ms/tick`)** để tiết kiệm CPU/băng thông khi đông người đứng chợ.

---

## 3. Đồng Bộ Không Gian (AOI — Area of Interest) & Tối Ưu Săn Boss

### 3.1. Cơ Chế AOI Cho Bản Đồ 2D
- Với các Khu nhỏ (`15–20` người, chiều rộng `2.400–4.800 px`): Có thể dùng **Zone-Wide Broadcast** (gửi cho toàn bộ người trong Khu) hoặc **Grid AOI** (chia lưới ngang theo ô `600 px`, chỉ gửi cập nhật di chuyển của những thực thể trong tầm nhìn màn hình + vùng đệm).
- **Delta Compression:** Server chỉ gửi tọa độ/trạng thái của thực thể **thực sự có thay đổi** trong tick đó (nhân vật đứng im không gửi gói di chuyển thừa).

### 3.2. Xử Lý Tải Nặng Khi Săn Boss Thế Giới
- **Giới hạn sức chứa cứng của Khu Boss:** Tối đa **`25 – 30` người / Khu Boss** để tránh quá tải gói tin bậc hai ($O(N^2)$) và giữ mượt `60 FPS` cho điện thoại tầm trung.
- **Gom gói tin (Packet Batching):** Trong 1 Tick (`50ms`), gom toàn bộ sự kiện sát thương & vị trí vào **1 gói tin tổng hợp (`ZoneTickSnapshot`)** thay vì gửi hàng chục gói nhỏ lẻ cho từng đòn đánh.
- **Cập nhật Bảng Xếp Hạng Top 1–10 Damage Boss:** Tính toán nội bộ mỗi tick nhưng chỉ broadcast bảng xếp hạng về Client mỗi **`1 giây`** (giảm mạnh băng thông).
- **Chuyển tiếp mượt trạng thái Boss:** Khi Boss chết, Zone khóa ngay kết quả **Last Hit** & **Top 1–10 Damage** trong đúng 1 tick duy nhất, đẩy tác vụ trao thưởng rương & ghi log sang nền (Background Persistence) để không làm khựng khung hình của các Khu khác.
