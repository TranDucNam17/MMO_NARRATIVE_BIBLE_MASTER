# CLIENT INTEGRATION — KIẾN TRÚC CLIENT UNITY 2D (C#)

> **Trạng thái:** Đã chốt khung v1.0  
> **Tech Stack Client:** Unity 2D (LTS) • C# • URP 2D • Addressables • Shared .NET Standard 2.1 Library  
> **Liên kết trực tiếp:** [ARCHITECTURE.md](../03-architecture/ARCHITECTURE.md) | [NETWORK_PROTOCOL.md](../03-architecture/NETWORK_PROTOCOL.md) | [DATA_PIPELINE_AND_CONFIGS.md](../03-architecture/DATA_PIPELINE_AND_CONFIGS.md)

---

## 1. Cấu Trúc Kiến Trúc Phía Client (Layered Unity Architecture)

Lợi thế lớn nhất khi chọn **Unity 2D (C#) + Server .NET (C#)** là chia sẻ trực tiếp thư viện lõi **`HonNguyen.Shared`** (chứa Packet DTOs, Enums 12 Cột Trụ/12 Nguyên Tố/7 Phẩm Chất, hằng số cân bằng và cấu trúc Config) giúp loại bỏ lỗi lệch dữ liệu giữa Client và Server.

```mermaid
flowchart TD
    UI["Presentation Layer (UI / HUD)<br/>HUD NRO-style, Bảng 14 Ô Đồ, Chợ, Chat"] --> CORE["Gameplay Layer<br/>Dual Movement Controller, Combat VFX, Sanity Visuals"]
    CORE --> NET["Network & State Layer<br/>TCP/WebSocket Client, Prediction, Entity Interpolation"]
    NET --> SHARED["HonNguyen.Shared (.NET Standard 2.1)<br/>Packets, Enums, Stat Formulas, Config Models"]
    CORE --> RES["Resource Layer<br/>Unity Addressables, Object Pool, Audio Manager"]
```

---

## 2. Luồng Quản Lý Scene & Chuyển Đổi Hybrid 2D

### 2.1. Luồng Scene Chuẩn
1. **`00_Bootstrap`:** Khởi tạo Network Manager, Config Loader, Audio Manager, kiểm tra phiên bản bản vá (**Addressables Hot-Update**).
2. **`01_Login_Awakening`:** Đăng nhập tài khoản đa nền tảng (PC/Android/iOS dùng chung), chọn nhân vật hoặc mở màn tạo nhân vật **Phàm Thể**.
3. **`02_GameWorld` (Persistent Scene):** Chứa HUD cố định, Chat, Hệ thống Popup, Network Loop; đồng thời tải **Additive Scene** của bản đồ hiện tại (khi chuyển Map hoặc Đổi Khu chỉ cần unload/load Additive Map Scene cực nhanh, không giật màn hình).

### 2.2. Bộ Điều Khiển Kép (Dual Movement Controller — Platform vs. Top-Down)
Mỗi Map trong file cấu hình có cờ `MapMode = Platform2D | TopDown2D`. Khi nhân vật bước vào Map:
- **`Platform2D` (Bản đồ thường, thành thị, bãi quái, Hang Động):**
  - Bật `PlatformerController2D`: có trọng lực (`GravityScale`), kiểm tra chạm đất (`GroundCheck`), nhảy bệ 1 chiều (`PlatformEffector2D`), leo thang/dây leo.
  - Joystick Mobile khóa ưu tiên trục ngang (`X`) + nút **Nhảy**.
- **`TopDown2D` (World Map, Phó bản Kinh Dị, Bí Cảnh Thám Hiểm):**
  - Bật `TopDownController2D`: tắt trọng lực (`GravityScale = 0`), di chuyển 8 hướng tự do, bật hệ thống **Fog of War & URP 2D Light (Đèn pin / Bùa chiếu sáng)**.
  - Joystick Mobile mở full 360° + nút **Lướt nhanh (Dash) / Tương tác**.

---

## 3. Đồng Bộ Mạng Mượt Mà (Client-Side Prediction & Interpolation)

Server hoạt động theo mô hình **Server-Authoritative** (chống hack), chạy ở tần số `15 – 20 Hz`, trong khi Client render ở **`60 FPS`**:

- **Với Nhân Vật Của Chính Mình (Client-Side Prediction):**
  - Khi người chơi bấm chạy/nhảy/đánh, Client thực hiện di chuyển & phát animation **ngay lập tức** (0 độ trễ cảm nhận), đồng thời gửi Input/Vị trí lên Server.
  - Nếu Server phát hiện sai lệch quá ngưỡng (do lag/hack), Server gửi gói `PositionCorrection` để Client kéo mượt về đúng vị trí hợp lệ (Reconciliation).
- **Với Người Chơi Khác & Quái Vật (Entity Interpolation):**
  - Client lưu hàng đợi snapshot vị trí gần nhất từ Server (trễ nhẹ `~80–100ms`) và dùng nội suy tuyến tính (`Vector2.Lerp`) để mọi nhân vật/quái chạy mượt ở 60 FPS mà không bị giật cục.
- **Kết Nối Lại Thông Minh (Auto-Reconnect):**
  - Rất quan trọng trên Mobile (khi đổi Wi-Fi ↔ 4G/5G): tự động thử nối lại bằng Session Token trong `15 giây`, khôi phục đúng Map/Khu/Phó bản mà không đá văng ra màn hình đăng nhập.

---

## 4. Tối Ưu Hiệu Năng Đa Nền Tảng (PC, Android, iOS)

| Hạng mục | Chiến lược triển khai trong Unity |
| :--- | :--- |
| **Quản lý Bộ nhớ & GC** | Dùng **Object Pooling** cho toàn bộ: Quái vật, Đạn/Skill VFX, Vật phẩm rơi trên đất, Số sát thương (`DamageText`) và ô danh sách Chợ (Virtual ScrollView). Hạn chế tối đa cấp phát rác (`GC.Alloc`) trong hàm `Update()`. |
| **Nhiệt độ & Pin Mobile** | Cho phép người chơi chọn mốc FPS (`30 FPS tiết kiệm pin` / `60 FPS mượt mà`); tự động hạ tốc độ render nền khi người chơi thu nhỏ cửa sổ hoặc đang dùng *Vật phẩm Hỗ trợ Treo máy*. |
| **Cập Nhật Nóng (Hot-Update)** | Dùng **Unity Addressables** tải các bản vá dữ liệu tĩnh (JSON config, sprite sự kiện, bản đồ mới) từ CDN mà không cần bắt người chơi cập nhật lại toàn bộ ứng dụng trên App Store / Google Play mỗi tuần. |
| **Đa Tỷ Lệ Màn Hình** | UI dùng `CanvasScaler (Scale With Screen Size — Reference 1920×1080)` kèm **Safe Area Handler** để tránh bị tai thỏ / đục lỗ camera trên iPhone & Android che mất Thanh Lý Trí hoặc Mini-map. |
