# AUDIO & VFX — QUY CHUẨN ÂM THANH & HIỆU ỨNG HÌNH ẢNH

> **Trạng thái:** Đã chốt khung v1.0  
> **Liên kết trực tiếp:** [ART_DIRECTION.md](./ART_DIRECTION.md) | [PVP_PK_AND_SANITY.md](../02-game-design/PVP_PK_AND_SANITY.md) | [UPGRADE_AND_CRAFTING.md](../02-game-design/UPGRADE_AND_CRAFTING.md)

---

## 1. Định Hướng Âm Nhạc (BGM — 4 Lớp Không Khí Thế Giới)

| Bối cảnh | Phong cách nhạc nền (BGM) | Tương tác động |
| :--- | :--- | :--- |
| **Đô Thị Hiện Đại & Trường Học** | *Lo-fi Synthwave / Ambient Đô Thị* nhẹ nhàng, hiện đại. | Chuyển sang tiết tấu gấp gáp khi Khe Nứt bùng phát. |
| **Tu Tiên & Huyền Huyễn** *(Rừng Cổ, Cổ Tông, Bí Cảnh)* | *Nhạc cụ cổ phong* (Sáo trúc, Cổ tranh, Đàn tỳ bà) kết hợp pad huyền bí. | — |
| **Vùng Quỷ Dị & Phó Bản Top-Down** | *Dark Ambient tối giản* (tiếng gió rít, đèn huỳnh quang rè, khoảng lặng rợn người). | **Hệ thống Âm thanh Lý Trí Động (Dynamic Sanity Audio)** ở mục 2. |
| **Săn Boss Thế Giới / Chiến Trường / Độ Kiếp** | *Orchestral × Electronic Rock* dồn dập, hòa âm tiếng trống trận & sấm sét. | Tăng cao trào khi Boss vào Phase 2 (`≤ 50% HP`). |

---

## 2. Hệ Thống Âm Thanh Kinh Dị Theo Mốc Lý Trí (Sanity Audio)

Yếu tố tạo cảm giác rùng rợn đặc trưng của **Hỗn Nguyên Đại Lục** mà không tốn nhiều tài nguyên GPU:
- **Lý Trí `100% – 60%`:** Nhạc nền vùng bình thường.
- **Lý Trí `59% – 30%`:** Tự động trộn thêm lớp âm thanh phụ (Audio Layering): tiếng thì thầm mờ ảo, tiếng bước chân giả ở 1 bên tai nghe, tiếng rè nhẹ của sóng radio.
- **Lý Trí `29% – 1%`:** Giảm âm lượng nhạc nền, nổi bật **tiếng tim đập dồn dập** và hiệu ứng méo âm nhẹ mỗi khi Quái Ảo Ảnh xuất hiện.
- **Lý Trí `0%` (Tẩu Hỏa Nhập Ma):** Tiếng chuông trầm / âm thanh chói ngắn cảnh báo trạng thái mất kiểm soát.

---

## 3. Danh Mục Hiệu Ứng Âm Thanh Chuẩn (SFX Core Library)

- **Chiến đấu & Song Vũ Khí:** Tiếng chém kiếm kim loại, tiếng súng linh năng công nghệ, tiếng kéo dây cung, tiếng kích hoạt Cơ Giáp, tiếng niệm bùa Phong Ấn, và âm thanh *click* sắc gọn khi **Đổi Vũ Khí (Weapon Swap)**.
- **12 Nguyên Tố:** Tiếng sét nổ (Lôi), vỡ băng (Băng), gió lốc (Phong), lửa bùng (Hỏa), âm thanh méo không gian trầm sâu (Hư Vô & Quỷ Dị), tiếng chuông thanh tẩy (Ánh Sáng).
- **Nâng cấp & Kinh tế (Tạo cảm giác "đã" kiểu NRO/NSO):**
  - Tiếng búa rèn nhịp hồi hộp khi **Đập đồ (`+1 → +16`)** & **Tiến Giai Kim Sắc**.
  - Âm thanh vỡ òa hào hứng khi thành công / tiếng rạn trầm khi thất bại.
  - Tiếng leng keng khi nhặt Vàng/Linh Thạch rơi trên đất và tiếng mở Rương Boss.
- **Quy Tắc Quái Đàm:** Tiếng chuông trường học vang vọng, tiếng đèn hành lang bật/tắt báo hiệu luật sinh tồn.

### Quy Chuẩn Kỹ Thuật Audio (Unity)
- **BGM:** Định dạng `.ogg` (Vorbis), `Streaming` load type, `44.1 kHz`, chất lượng nén `0.7`.
- **SFX ngắn:** Định dạng `.wav` (import thành ADPCM / Vorbis `Decompress On Load` cho âm đánh thường/nhặt đồ dùng liên tục).

---

## 4. Quy Chuẩn Hiệu Ứng Hình Ảnh (VFX — Unity URP 2D)

### 4.1. Các Nhóm VFX Trọng Tâm
1. **VFX Chiến Đấu & Nguyên Tố:** Kết hợp **Pixel-Art Flipbook Animation** (vệt chém, vụ nổ, tia sét pixel) với **URP 2D Point Light & Bloom nhẹ** để giữ đồng nhất thẩm mỹ Pixel HD-2D.
2. **VFX Cảnh Báo Boss (Telegraph):** Mọi chiêu diện rộng của Boss (Laser quét tầng, Rễ cổ trói, Sét Lôi Kiếp) bắt buộc hiển thị **vùng cảnh báo màu đỏ/tím rõ ràng** trên mặt sàn `1.0 – 1.5 giây` trước khi gây sát thương.
3. **VFX Hào Quang Nhân Vật:**
   - Cường hóa **`+8` / `+12` / `+16`**: Tăng dần độ sáng, hạt linh khí xoay và tia cực quang quanh vũ khí/thân.
   - Tiến Giai **Kim Sắc (Bậc 5)**: Lớp ánh kim đặc trưng nổi bật.
4. **VFX Kinh Dị & Top-Down:** Shader **Fog of War** (vùng tối ngoài bán kính đèn pin/bùa), hiệu ứng **Vignette + Chromatic Aberration nhẹ** ở viền màn hình khi Lý Trí `< 30%`.

### 4.2. Tối Ưu Hiệu Năng Khi Đông Người Săn Boss (Mobile FPS Protection)
Để giữ ổn định **`60 FPS`** trên điện thoại tầm trung khi 20+ người cùng tung chiêu săn Boss Thế Giới:
- **Object Pooling bắt buộc:** Toàn bộ VFX chiêu thức, đạn bay và số sát thương nhảy (`Damage Popup`) đều lấy từ Pool, **tuyệt đối không `Instantiate/Destroy` liên tục**.
- **Giới hạn hạt (Particle Cap):** Tối đa `30 – 50 particles` cho 1 kỹ năng thường, `100 particles` cho Tuyệt kỹ / Lôi Kiếp.
- **Chế độ Cài Đặt Đồ Họa 3 Mức (Thấp / Trung / Cao):**
  - Cho phép bật tùy chọn **"Ẩn VFX & Ẩn Tên Người Chơi Khác"** khi săn Boss Thế Giới hoặc đánh Chiến Trường Phe Phái (chỉ giữ lại VFX của bản thân, Boss và vòng cảnh báo nguy hiểm).
