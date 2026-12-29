# ART DIRECTION — ĐỊNH HƯỚNG MỸ THUẬT 2D

> **Trạng thái:** Đã chốt khung v1.0  
> **Liên kết trực tiếp:** [ASSET_GUIDELINES.md](./ASSET_GUIDELINES.md) | [AUDIO_AND_VFX.md](./AUDIO_AND_VFX.md) | [MAPS_AND_LEVEL_DESIGN.md](../02-game-design/MAPS_AND_LEVEL_DESIGN.md)

---

## 1. Phong Cách Mỹ Thuật Cốt Lõi (Hybrid Pixel HD-2D × Anime Proportion)

**Hỗn Nguyên Đại Lục** dung hòa 4 thể loại (*Tu tiên – Huyền huyễn – Hiện đại – Kinh dị*) bằng công thức hình ảnh thống nhất:

- **In-Game Graphics (Pixel Art Hiện Đại — 32-bit / HD-2D Lighting):**
  - Toàn bộ nhân vật, quái vật, Boss và bản đồ dùng **Pixel Art độ nét cao (32-bit)** kết hợp **hệ thống ánh sáng động 2D (2D Dynamic Lighting, Bloom, Fog of War, Normal Map nhẹ)**.
  - Vừa giữ trọn cảm giác hoài niệm dòng game 2D MMO Việt Nam, vừa tạo không khí **Đô thị Neon Hiện đại** và **Kinh dị u ám** cực kỳ ấn tượng mà vẫn nhẹ dung lượng/GPU cho điện thoại tầm trung.
- **Tỷ Lệ Nhân Vật & Chân Dung (Anime 2D Tỷ Lệ Chuẩn 1:4 – 1:5):**
  - Không dùng tỷ lệ chibi đầu quá to; nhân vật in-game giữ **tỷ lệ Anime gọn gàng, cao ráo (`1:4` đến `1:5`)** giúp vũ khí (Trường Kiếm, Súng Linh Năng, Cơ Giáp), Cải Trang và động tác chiến đấu trông sắc bén, ngầu và hợp chất Kinh dị – Tu tiên.
  - **UI Portrait & Splash Art:** Chân dung hội thoại NPC (Hiệu trưởng Thẩm Vô Nhai, Đặc vụ Hàn Phong, Lão Trương...), hình minh họa Cải Trang, Linh Thú Vĩnh Hằng và màn hình giới thiệu Boss vẽ theo phong cách **Anime 2D sắc nét**.

---

## 2. Bảng Màu & Không Khí 4 Thế Giới (Color Palettes & Mood)

Để người chơi bước từ map này sang map khác cảm nhận ngay sự chuyển giao giữa các thể loại mà không bị rối mắt, mỗi bối cảnh tuân thủ bảng màu chuẩn:

| Bối cảnh | Màu chủ đạo (Primary) | Màu nhấn (Accent) | Ánh sáng & Không khí |
| :--- | :--- | :--- | :--- |
| **Đô Thị Hiện Đại** *(Đô Thị Huyền Minh, Ga Tàu Điện, Khu Công Nghiệp)* | Xám lạnh (`#2C3E50`), Xanh thép (`#34495E`) | **Xanh Neon (`#00F5FF`)**, Vàng đèn đường (`#F1C40F`) | Đèn bảng hiệu phát sáng Bloom, phản chiếu mặt đường ẩm, không khí đô thị công nghệ cao. |
| **Tu Tiên & Huyền Huyễn** *(Rừng Linh Khí Cổ, Cổ Tông Môn, Bí Cảnh)* | **Ngọc Bích (`#1ABC9C`)**, Xanh cổ thụ (`#145A32`) | **Vàng Kim (`#FFD700`)**, Trắng linh khí (`#ECF0F1`) | Tia nắng xuyên tán cây, hạt linh khí bay lơ lửng, hào quang trận pháp cổ đại. |
| **Vùng Quỷ Dị & Phó Bản Top-Down** *(Chung Cư Bỏ Hoang, Mê Cung Học Đường, Khe Nứt)* | **Tím Sẫm (`#1A0B2E`)**, Đen tro (`#0D0D12`) | **Đỏ Thẫm (`#C0392B`)**, Xanh ma quái (`#8E44AD`) | **Sương mù dày + Fog of War**, ánh sáng đèn pin/bùa chú động; đèn hành lang chớp đỏ khi kích hoạt Quy Tắc Quái Đàm. |
| **Vĩnh Hằng & Hào Quang Cao Cấp** *(Độ Kiếp, Tiến Giai Kim Sắc, Vĩnh Hằng Phẩm)* | Đen vũ trụ (`#0B0C10`) | **Hoàng Kim (`#FFCC00`)**, **Cầu Vồng Hỗn Nguyên** | Hiệu ứng sấm sét Lôi Kiếp, hào quang cực quang `+16` nổi bật tuyệt đối trên nền tối. |

---

## 3. Quy Chuẩn Thiết Kế Hình Ảnh Cho 2 Góc Nhìn (Hybrid 2D)

### 3.1. Bản Đồ 2D Side-Scrolling Platform
- **Độ tương phản nhân vật vs nền (Figure-Ground Separation):** Nền cảnh (Background/Parallax) giảm độ bão hòa màu (`-20%` đến `-30%`) và tối hơn nhẹ so với nhân vật, quái vật và hiệu ứng chiêu thức để người chơi không bao giờ bị lạc nhân vật khi đông người săn Boss.
- **Độ rõ của bệ nhảy (Platform Readability):** Mép trên của mọi tầng bệ nhảy đều có viền sáng/highlight rõ ràng để phân biệt ngay đâu là nền đứng được và đâu là cảnh nền trang trí.

### 3.2. Bản Đồ Top-Down (World Map & Phó Bản Kinh Dị)
- Sử dụng góc nhìn **3/4 Top-down** (thấy mặt sàn + một phần mặt trước tường/tủ/cửa) để dễ tái sử dụng ngôn ngữ hình ảnh với nhân vật và tạo chiều sâu hành lang trường học/phòng thí nghiệm.
- Hệ thống **Ánh sáng hình nón / hình tròn** gắn theo nhân vật (đèn pin hoặc bùa chiếu sáng), tự động co hẹp và rung nhẹ khi **Lý Trí `< 30%`**.

---

## 4. Định Hướng Hình Ảnh Nhân Vật, Trang Bị & Hào Quang

- **Tối ưu Modular Pixel Art (Giải quyết bài toán đổi đồ/Cải trang):**
  - Tách sprite nhân vật thành **4 lớp độc lập (Layered Sprites):** `1. Thân cơ bản / Cải Trang` → `2. Vũ Khí (hiện đúng vũ khí đang cầm)` → `3. Pháp Bảo bay cạnh & Linh Thú` → `4. Hào Quang Cường Hóa (+8 / +12 / +16) & Tiến Giai Kim Sắc`.
  - Khi mặc **Cải Trang** hoặc **Cơ Giáp / Hóa Thú**, chỉ cần thay lớp `Thân cơ bản` mà vẫn giữ nguyên animation vũ khí và hào quang — giảm mạnh chi phí vẽ pixel art nhưng vẫn đa dạng ngoại hình.
- **Nhận diện Phẩm Chất & Cấp Cường Hóa tức thì:**
  - Khung viền vật phẩm tuân thủ đúng **7 màu Phẩm Chất** (*Trắng → Lục → Lam → Tím → Cam → Đỏ → Cầu Vồng Hỗn Nguyên*).
  - Trang bị **Tiến Giai Bậc 5 (Kim Sắc)** có hiệu ứng ánh kim chạy dọc viền ô đồ.
