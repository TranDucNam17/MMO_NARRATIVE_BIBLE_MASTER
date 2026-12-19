# GAME VISION & CORE LOOP — HỖN NGUYÊN ĐẠI LỤC

> **Trạng thái:** Đã chốt khung v1.0  
> **Vai trò tài liệu:** La bàn định hướng toàn bộ dự án. Mọi thiết kế trong `02-game-design`, `03-architecture`, `04-client-assets` và `05-ops-qa` đều phải tuân thủ các trụ cột trong tài liệu này.

---

## 1. Tổng quan & Tuyên ngôn (Elevator Pitch & Slogan)

### Slogan
> **"Hỗn Nguyên Đại Lục — Tu Tiên Giữa Phố Thị, Chạm Trán Quỷ Dị, Tự Định Đạo Đồ."**

### Mô tả ngắn (Elevator Pitch)
**Hỗn Nguyên Đại Lục** là tựa game **2D MMORPG đa nền tảng** (PC, Android, iOS) sở hữu cốt truyện gốc 100%, kết hợp độc đáo 4 yếu tố **Tu tiên – Huyền huyễn – Hiện đại – Kinh dị**. Kế thừa tinh thần cày cuốc, săn Boss, PK và giao dịch tự do kinh điển của dòng game 2D Việt Nam (Ngọc Rồng Online, Ninja School, Làng Lá Phiêu Lưu Ký, Hải Tặc Tí Hon), tựa game đột phá bằng **hệ thống xây dựng nhân vật tự do theo trang bị/bản đồ** và **lối chơi kết hợp góc nhìn 2D Platform + Top-down**.

---

## 2. Nền tảng & Tiêu chuẩn Kỹ thuật (Multi-Platform)

| Hạng mục | Định hướng chốt |
| :--- | :--- |
| **Nền tảng hỗ trợ** | **PC** (Windows/Web tùy giai đoạn) & **Mobile** (Android, iOS). |
| **Liên thông (Cross-play & Cross-progression)** | **Chơi chung Server, dùng chung 1 tài khoản.** Người chơi có thể cày trên PC rồi chuyển sang điện thoại bất kỳ lúc nào mà không gián đoạn tiến trình. |
| **Tiêu chuẩn tối ưu** | Dung lượng cài đặt nhẹ, chạy mượt trên thiết bị tầm trung/cấu hình thấp, tối ưu pin và nhiệt độ để online thời gian dài không nóng máy. |
| **Góc nhìn & Di chuyển (Hybrid 2D)** | **Tách theo loại bản đồ (Hướng B):**<br>• **Bản đồ thường, bãi quái, thành thị:** 2D đi ngang Platform (nhảy bệ, khinh công, nhiều tầng cao thấp kiểu NRO/NSO/Làng Lá).<br>• **Bản đồ thế giới (World Map) & Phó bản đặc biệt (Mê cung kinh dị, Thám hiểm):** Chuyển sang góc nhìn **Top-down** (di chuyển đa hướng, tăng chiều sâu khám phá và cảm giác ngột ngạt/kinh dị). |

---

## 3. Các Trụ cột Thiết kế & Điểm Khác biệt (Core Pillars & USP)

1. **Thế giới Nguyên bản 4-trong-1 (Original IP):**
   - Không dựa trên bất kỳ bộ phim hay truyện có sẵn nào; 100% cốt truyện tự sáng tạo.
   - Dung hòa 4 bối cảnh: **Tu tiên** (cảnh giới, công pháp, độ kiếp) × **Huyền huyễn** (dị giới, pháp bảo, linh thú) × **Hiện đại** (đô thị, tập đoàn, vũ khí công nghệ) × **Kinh dị** (vùng cấm, quỷ dị, mê cung, quy tắc sinh tồn).
2. **Tự do Build Nhân vật theo Bản đồ & Trang bị (Free-Form Build):**
   - Không khóa cứng nhân vật vào một bộ kỹ năng đơn điệu theo môn phái như các game 2D cũ.
   - Tùy vào trang bị, công pháp và vật phẩm kiếm được tại từng vùng đất tương ứng, người chơi được **tự do phối hợp 3 nhánh sức mạnh**:
     - **Công pháp (Tu tiên):** Quyết định nền tảng nội công, cảnh giới và chiêu thức chủ đạo.
     - **Trang bị (Hiện đại):** Vũ khí/giáp công nghệ, lõi linh năng, hiệu ứng kích hoạt đặc biệt.
     - **Dị năng (Kinh dị):** Kỹ năng dị biến, khống chế, đánh đổi rủi ro lấy sức mạnh đột biến.
3. **Trải nghiệm Cày cuốc Thực thụ — Không Auto Tràn Lan:**
   - **Không có hệ thống Auto treo máy miễn phí/mặc định** nhằm tránh tình trạng game biến thành công cụ treo máy nhàm chán, lặp lại như nhiều tựa game cũ.
   - Chỉ tồn tại **Vật phẩm hỗ trợ treo máy** (có giới hạn thời gian/điều kiện) cho người bận rộn, trong khi các hoạt động cốt lõi (săn Boss, phó bản kinh dị, PK, thám hiểm) luôn đề cao thao tác tay và tư duy build đồ.
4. **Kinh tế Mở & Thân thiện Dân cày (F2P-Friendly):**
   - Hỗ trợ **giao dịch tự do** (Trade trực tiếp & Chợ/Sàn đấu giá).
   - Người chơi không nạp (F2P) hoàn toàn có thể cày trang bị, nguyên liệu hiếm, săn Boss để **giao dịch kiếm tiền tệ nạp**, duy trì sức sống lâu dài cho cộng đồng.

---

## 4. Đối tượng Người chơi Mục tiêu (Target Audience)

- **Nhóm cốt lõi (Core):** Fan hoài niệm các dòng game 2D MMO kinh điển (Ngọc Rồng Online, Ninja School, Làng Lá Phiêu Lưu Ký, Hải Tặc Tí Hon) yêu thích cảm giác tự tay cày cuốc, đập đồ, canh giờ săn Boss, PK bang hội và buôn bán tự do.
- **Nhóm mở rộng:** Người chơi yêu thích tiểu thuyết/phim **Tu tiên hiện đại, Linh khí khôi phục, Kinh dị quy tắc** muốn tìm một tựa game 2D nhẹ máy nhưng có chiều sâu build đồ và cốt truyện mới lạ.

---

## 5. Trải nghiệm Tân thủ & Vòng lặp Cốt lõi (Onboarding & Core Game Loop)

### 5.1. Trải nghiệm 20 Phút Đầu (Onboarding / FTUE)
- Khoảng **20 phút đầu tiên** tập trung vào chuỗi **nhiệm vụ tân thủ có dẫn dắt**, kết hợp nhịp độ làm quen kinh điển của NRO/NSO/Làng Lá/HTTH với các tính năng độc quyền của Hỗn Nguyên Đại Lục:
  1. Tạo nhân vật & mở màn cốt truyện nhập thế (chạm trán sự kiện giao thoa Tu tiên – Hiện đại – Kinh dị).
  2. Làm quen di chuyển 2D Platform, đánh quái, nhặt đồ, cộng điểm tiềm năng và mở khóa kỹ năng đầu tiên.
  3. Trải nghiệm thử cơ chế **phối đồ tự do** (lắp 1 Công pháp + 1 Trang bị hiện đại + 1 Dị năng sơ cấp).
  4. Hoàn thành 1 **Phó bản thám hiểm Top-down ngắn** và hạ tiểu Boss tân thủ → mở khóa thành thị chính, Chợ giao dịch và danh sách hoạt động hàng ngày.

### 5.2. Sơ đồ Vòng lặp Cốt lõi (Core Game Loop)

```mermaid
flowchart LR
    A["Đánh quái / Săn Boss / Nhiệm vụ"] --> B["Nhận EXP, Linh thạch, Trang bị, Công pháp, Dị năng"]
    B --> C["Cộng tiềm năng / Đột phá / Đập đồ / Phối Build"]
    C --> D["Tăng sức mạnh & Mở khóa lối chơi mới"]
    D --> E["Chinh phục Map khó hơn / Phó bản Kinh dị / PK"]
    E --> A
```

### 5.3. Ba Tầng Vòng lặp Sau Tân thủ

#### A. Vòng lặp Ngắn (Micro Loop — 5 đến 15 phút)
- Đánh quái tại bản đồ phù hợp, làm nhiệm vụ hoặc săn tiểu Boss.
- Thu thập EXP, Linh thạch, nguyên liệu, trang bị/công pháp/dị năng rơi theo từng vùng đất.
- Cộng điểm tiềm năng, đột phá tiểu cảnh giới, đập đồ hoặc thay đổi cách phối Build.
- Sức mạnh tăng lên rõ rệt → tiến sang bản đồ hoặc bí cảnh có độ khó cao hơn.

#### B. Vòng lặp Hàng ngày (Daily Loop — 30 phút đến 2 tiếng)
- Hoàn thành **Nhiệm vụ ngày / Danh vọng** tại các thế lực (Tông môn, Tập đoàn, Tổ chức trừ tà).
- Tham gia **Phó bản Kinh dị / Thám hiểm (Top-down)** theo chế độ solo hoặc tổ đội để săn nguyên liệu/dị năng hiếm.
- **Canh giờ săn Boss thế giới** theo khu (Zone/Channel) cùng bạn bè hoặc bang hội.
- Tham gia hoạt động **Bang hội** và **giao dịch mua bán tại Chợ** (kiếm tài nguyên hoặc quy đổi tiền tệ nạp).

#### C. Vòng lặp Dài hạn (Meta Loop — Tuần / Tháng)
- Chuẩn bị tài nguyên để **Đột phá Đại Cảnh Giới (Độ Kiếp)**, mở khóa vùng đất mới và giới hạn sức mạnh mới.
- Tham gia **Chiến trường phe phái** và **Tranh đoạt lãnh địa Bang hội**.
- Đua Top Cảnh giới / Lực chiến, săn Cải trang – Đệ tử – Pháp bảo hiếm và tham gia các **Sự kiện theo mùa**.

---

## 6. Những Điều Game SẼ KHÔNG Làm (Anti-Goals)

Để giữ vững bản sắc lâu dài, dự án thống nhất **không** đi theo các hướng sau:
- **Không sao chép cốt truyện/nhân vật từ anime, phim hay truyện có bản quyền.**
- **Không làm nút Auto-play hoàn toàn miễn phí** khiến người chơi chỉ bật game rồi bỏ máy không tương tác.
- **Không khóa giao dịch hoàn toàn (Pay-to-Win tuyệt đối):** Mọi vật phẩm quan trọng đều phải có con đường cày cuốc hoặc giao dịch trong nền kinh tế người chơi.
- **Không nhồi nhét hiệu ứng nặng làm giật lag trên điện thoại tầm trung** khi đông người săn Boss hoặc PK.
