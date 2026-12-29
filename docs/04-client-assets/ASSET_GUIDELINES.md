# ASSET GUIDELINES — QUY CHUẨN TÀI NGUYÊN PIXEL ART & UNITY 2D

> **Trạng thái:** Đã chốt khung v1.0  
> **Engine mục tiêu:** Unity 2D (URP 2D + Pixel Perfect Camera)  
> **Liên kết trực tiếp:** [ART_DIRECTION.md](./ART_DIRECTION.md) | [AUDIO_AND_VFX.md](./AUDIO_AND_VFX.md) | [CLIENT_INTEGRATION.md](./CLIENT_INTEGRATION.md)

---

## 1. Thông Số Kỹ Thuật Chuẩn (Pixel Art 32-Bit — Unity 2D)

| Hạng mục | Quy chuẩn chốt | Lý do kỹ thuật |
| :--- | :--- | :--- |
| **Pixels Per Unit (PPU)** | **`32`** (`1 Unity Unit = 32×32 px`) | Chuẩn tối ưu cho Pixel Art 32-bit, dễ tính tọa độ lưới Tilemap & Physics. |
| **Kích thước Tile Map** | **`32 × 32 px`** | Áp dụng thống nhất cho cả **2D Platform** và **Top-Down 3/4**. |
| **Canvas Nhân vật (Tỷ lệ 1:4–1:5)** | **`64 × 96 px`** *(chiều cao thân ~56–64 px)* | Đủ không gian cho dáng Anime cao ráo và hiệu ứng vung kiếm/súng/cơ giáp. |
| **Canvas Quái Thường / Tinh Anh** | Thường: `48×48` đến `64×64 px` \| Tinh Anh: `×1.3` | Dễ phân biệt Siêu Quái ngay trên màn hình điện thoại. |
| **Canvas Boss Thế Giới / Phó Bản** | **`128 × 128 px`** đến **`256 × 256 px`** | Tạo cảm giác uy nghiêm, rõ vùng đánh (hitbox) và hoạt ảnh báo chiêu. |
| **UI Portrait / Splash Art** | Anime 2D PNG: `512 × 512 px` (Portrait), `1024 × 1024 px` (Boss/Cải trang) | Sắc nét trên màn hình điện thoại Retina & màn hình PC Full HD/2K. |
| **Import Settings (Unity)** | `Filter Mode: Point (no filter)`, `Compression: None` *(hoặc ASTC/BC7 lossless)*, `Mip Maps: Off` | Giữ pixel sắc nét 100%, không bị mờ nhòe hay vỡ viền. |

---

## 2. Cấu Trúc Modular Layered Sprites (4 Lớp Nhân Vật)

Để hỗ trợ đa dạng **12 Cột Trụ, Song Vũ Khí, Cải Trang và Hào Quang** mà không phải vẽ lại hàng trăm bộ animation riêng lẻ:

| Lớp (Sorting Order) | Nội dung | Quy tắc Pivot & Anchor |
| :---: | :--- | :--- |
| **Layer 0 (Sau lưng)** | Áo choàng, Cánh, Pháp Bảo bay sau, Hào quang nền (`+12 / +16`) | Pivot: `Bottom-Center (0.5, 0)` |
| **Layer 1 (Thân chính)** | Thân nhân vật cơ bản / **Cải Trang** / Trạng thái **Cơ Giáp / Hóa Thú** | Pivot: `Bottom-Center (0.5, 0)` |
| **Layer 2 (Vũ khí)** | Vũ khí đang cầm (Kiếm, Súng, Cung, Trượng, Khiên, Bùa...) | Đồng bộ điểm gắn tay (`WeaponAnchor`) theo từng frame. |
| **Layer 3 (Phía trước)** | Hiệu ứng chém/đạn (VFX), Hào quang **Tiến Giai Kim Sắc**, Khung tên & Thanh HP | Render trên lớp nhân vật. |

---

## 3. Quy Chuẩn Số Frame Animation (Frame Budget)

Đảm bảo chuyển động mượt ở `10 – 12 FPS` cho Pixel Art nhưng vẫn nhẹ bộ nhớ RAM:

| Hành động | Số Frame | Ghi chú áp dụng |
| :--- | :---: | :--- |
| **Idle (Đứng yên)** | `4 – 6` | Nhịp thở nhẹ, rung áo/tóc. |
| **Run / Walk (Chạy)** | `6 – 8` | Dùng cho 2D Platform (Trái/Phải) và Top-Down (4 hướng chính: Lên, Xuống, Trái, Phải — lật X cho Trái/Phải). |
| **Jump / Fall (Nhảy / Rơi)** | `2 + 2` | Chỉ dùng cho bản đồ **2D Platform** (`Jump_Up`, `Fall_Down`). |
| **Attack (Đánh thường 3 nhịp)** | `4 – 5 / nhịp` | Có 1–2 frame *smear* (vệt chém) tạo lực đánh đã tay. |
| **Cast Skill / Weapon Swap** | `5 – 6` | Có thể tái sử dụng khung Cast cho nhiều chiêu thức cùng hệ, đổi màu VFX. |
| **Hurt / Die (Trúng đòn / Gục)** | `2` / `5 – 6` | Kèm hiệu ứng chớp trắng (White Flash Shader `0.08s`) khi trúng đòn. |

---

## 4. Quy Tắc Đặt Tên File & Tổ Chức Thư Mục Unity

Mọi file tài nguyên dùng **`snake_case` chữ thường, không dấu tiếng Việt, không khoảng trắng**:

```text
Assets/Art/
├── Characters/
│   ├── base/          # chr_base_male_idle.png, chr_base_female_run.png
│   ├── costumes/      # cos_thpt_khainguyen_idle.png, cos_ancient_clan_01.png
│   └── weapons/       # wpn_sword_t1_thunder.png, wpn_gun_t1_plasma.png
├── Monsters/
│   ├── normal/        # mob_t1_mutated_dog.png
│   ├── horror/        # mob_t1_corridor_shadow.png
│   └── bosses/        # boss_t1_mk09_mech.png, boss_t1_wood_king.png
├── Maps/
│   ├── tilesets/      # tile_t1_city_neon.png, tile_t1_school_horror_td.png
│   └── backgrounds/   # bg_t1_huyenminh_parallax_01.png
├── UI/
│   ├── icons/         # ico_item_linhthach_gold.png, ico_skill_thunder_slash.png
│   └── portraits/     # por_npc_hanphong.png, por_npc_laotruong.png
└── VFX/               # vfx_aura_plus16.png, vfx_thunder_tribulation.png
```

---

## 5. Ngân Sách Dung Lượng & Tối Ưu Đa Nền Tảng (Mobile Budget)

- **Sprite Atlas:** Đóng gói toàn bộ icon vật phẩm, tileset theo từng Tầng Giới và animation nhân vật vào **Unity Sprite Atlas** (`Max Size: 2048×2048`) để giảm số lượng Draw Calls xuống `< 80` trong cảnh đông người.
- **Dung lượng cài đặt mục tiêu (Android/iOS):**
  - Bản cài gốc (APK/IPA chứa Tầng Giới 1 – MVP): **`≤ 150 MB`**.
  - Các Tầng Giới cao hơn (`Tầng 2 → 10`) và sự kiện mùa: Tải động theo nhu cầu qua **Unity Addressables** (người chơi lên tới Tầng nào mới tải asset Tầng đó).
