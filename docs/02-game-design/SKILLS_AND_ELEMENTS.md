# SKILLS & ELEMENTS — HỆ THỐNG KỸ NĂNG & THUỘC TÍNH TƯƠNG KHẮC

> **Trạng thái:** Đã chốt khung v1.0  
> **Liên kết trực tiếp:** [CLASSES.md](./CLASSES.md) | [PROGRESSION_AND_REALMS.md](./PROGRESSION_AND_REALMS.md) | [COMBAT_AND_FORMULAS.md](../03-architecture/COMBAT_AND_FORMULAS.md) | [PVP_PK_AND_SANITY.md](./PVP_PK_AND_SANITY.md)

---

## 1. Hệ Thống Thuộc Tính & Nguyên Tố (12 Hệ — 3 Tầng)

Gắn liền với **Thập Nhất Đại Học Viện** và bản chất thế giới **Hỗn Nguyên Đại Lục**, toàn bộ chiêu thức, quái vật và trang bị xoay quanh **3 tầng thuộc tính**:

### 1.1. Tầng 1 — Ngũ Hành Cơ Bản (5 Hệ)
Gồm **Kim – Mộc – Thủy – Hỏa – Thổ**, vận hành theo 2 quy luật:
- **Tương Khắc (Khắc chế sát thương):** Gây thêm sát thương lên hệ bị khắc *(hệ số chi tiết chốt tại [COMBAT_AND_FORMULAS.md](../03-architecture/COMBAT_AND_FORMULAS.md), gợi ý +15% ~ +20%)*:
  `Kim → Mộc → Thổ → Thủy → Hỏa → Kim`
- **Tương Sinh (Cộng hưởng tổ đội / Song Vũ Khí):** Khi kết hợp chiêu thức hoặc đồng đội thuộc hệ tương sinh sẽ tăng hiệu quả buff hoặc tốc độ hồi Nguyên Khí:
  `Kim → Thủy → Mộc → Hỏa → Thổ → Kim`

```mermaid
flowchart LR
    subgraph NguHanh["Vòng Tương Khắc Ngũ Hành"]
        Kim -->|Khắc| Moc["Mộc"]
        Moc -->|Khắc| Tho["Thổ"]
        Tho -->|Khắc| Thuy["Thủy"]
        Thuy -->|Khắc| Hoa["Hỏa"]
        Hoa -->|Khắc| Kim
    end
    subgraph QuangAm["Cặp Đối Lập Quang - Ám"]
        Quang["Ánh Sáng"] <-->|Khắc chế lẫn nhau| Am["Hắc Ám"]
        Quang -->|Khắc mạnh| QuyDi["Quỷ Dị"]
    end
```

### 1.2. Tầng 2 — Quang & Ám (2 Hệ Đối Lập)
- **Ánh Sáng ↔ Hắc Ám:** Khắc chế lẫn nhau (gây sát thương cao hơn lên đối phương).
- **Đặc quyền Ánh Sáng:** Khắc chế mạnh thực thể thuộc hệ **Quỷ Dị**, có khả năng thanh tẩy ô nhiễm và phục hồi **Lý Trí (Sanity)**.
- **Đặc quyền Hắc Ám:** Mạnh về phong ấn, nguyền rủa, giảm chỉ số địch và ẩn thân.

### 1.3. Tầng 3 — Hệ Đặc Biệt / Hiếm (5 Hệ)
**Không bị Ngũ Hành khắc chế**, sở hữu cơ chế chiến đấu độc lập và thường xuất hiện từ **Thức Tỉnh Hệ Hiếm**, **Boss**, **Truyền Thừa** hoặc **Dị Năng**:

| Hệ Đặc Biệt | Hiệu ứng đặc trưng trong chiến đấu |
| :--- | :--- |
| **Lôi** | Tốc độ ra đòn nhanh, gây **Tê Liệt**, xuyên giáp tốt, mạnh khi khắc chế Cơ Giáp/Công nghệ. |
| **Băng** | Gây **Làm Chậm** diện rộng và **Đóng Băng** (khống chế cứng), kiểm soát vị trí trên map 2D. |
| **Phong** | Tăng tốc độ di chuyển/nhảy bệ, đẩy lùi (knockback), gom quái hoặc thả diều. |
| **Hư Vô** | Gây sát thương xuyên kháng/sát thương chuẩn cực mạnh, nhưng lạm dụng sẽ tự trừ **Lý Trí (Sanity)**. |
| **Quỷ Dị** | Đánh thẳng vào tinh thần (rút **Lý Trí**), gây **Ảo Giác / Hoảng Loạn** — cực nguy hiểm trong PvP và Phó bản. |

---

## 2. Cấu Trúc Thanh Kỹ Năng (Skill Bar) & Song Vũ Khí

Hệ thống kỹ năng thiết kế tối ưu cho cả **PC (phím tắt)** và **Mobile (nút bấm gọn gàng)**, đảm bảo tính đa dạng của **Build 3 Nhánh**:

| Thành phần | Số lượng tối đa | Nguồn gốc & Quy tắc |
| :--- | :---: | :--- |
| **Đánh Thường** | **1** *(mặc định)* | Gắn theo vũ khí đang cầm (combo 3 nhịp cơ bản, không tốn MP, hồi nhẹ Nguyên Khí). |
| **Kỹ Năng Chủ Động (Active)** | **Tối đa 8 ô** | Gồm **5 Skill mặc định theo Công pháp vũ khí** (mở khóa theo mốc Level) + **3 ô Skill mở rộng** (kiếm từ Săn Boss, Truyền Thừa, Sáng Tạo Công Pháp, Kỹ năng Trang bị Hiện đại, hoặc Dị Năng Kinh Dị). |
| **Kỹ Năng Bị Động (Passive)** | **Tối đa 5 ô** | Lắp nội tại tăng chỉ số, cộng hưởng nguyên tố, kháng Quỷ Dị hoặc nội tại từ Bí Kíp / Thiên Phú. |
| **Nút Đổi Vũ Khí (Weapon Swap)** | **1 nút nhanh** | Chuyển đổi tức thì giữa **Vũ khí 1 ↔ Vũ khí 2** (hồi chiêu ~1.5 giây). Khi đổi vũ khí, **5 skill mặc định** tự động đổi sang bộ Công pháp của vũ khí mới; **3 ô skill mở rộng** giữ nguyên để nối combo. |

> **Ràng buộc 1-1:** 5 skill Công pháp mặc định chỉ sử dụng được khi nhân vật đang cầm đúng loại vũ khí tương ứng (cầm Trường Kiếm không thể kích hoạt Công pháp Xạ Thủ).

---

## 3. Cơ Chế Mở Khóa, Nâng Cấp & Sáng Tạo Kỹ Năng

### 3.1. Bốn Con Đường Học & Nâng Cấp Kỹ Năng
1. **Lên Level (Tự mở khóa):** Mở khóa dần **5 Skill mặc định** của từng loại Công pháp vũ khí (gợi ý mốc mở: `Lv.1 → Lv.5 → Lv.12 → Lv.25 → Lv.40`).
2. **Điểm Kỹ Năng (Skill Points):** Nhận mỗi khi tăng Level (1 → 100), dùng để cộng cấp kỹ năng (tăng hệ số sát thương, giảm hồi chiêu, mở khóa hiệu ứng phụ).
3. **Điểm Tiềm Năng:** Dùng Tiềm Năng đánh quái rơi ra để đột phá giới hạn cấp độ chiêu thức (tầng kỹ năng cao hơn).
4. **Học Bí Kíp & Truyền Thừa:**
   - **Bí Kíp:** Rơi từ Boss Thế Giới, Phó bản Kinh dị, sự kiện hoặc mua tại Chợ.
   - **Truyền Thừa:** Nhận khi hoàn thành chuỗi nhiệm vụ bí mật tại Thập Đại Tông Môn Cổ Đại hoặc Thập Nhất Đại Học Viện.

### 3.2. Hệ Thống Sáng Tạo Công Pháp (Custom Skill Crafting)
Một tính năng tạo bản sắc riêng cho **Hỗn Nguyên Đại Lục** (mở khóa từ giữa game trở đi):
- Người chơi có thể kết hợp **1 Khung Chiêu Thức** (từ mảnh Bí Kíp) + **1 Lõi Nguyên Tố** (Ngũ Hành / Quang-Ám / Hệ Hiếm) + **1 Hiệu Ứng Đặc Biệt** (xuyên giáp, hút máu, rút Lý Trí, đẩy lùi...) để **tự sáng tạo ra 1 chiêu thức riêng** lắp vào 3 ô kỹ năng mở rộng.
- Chiêu thức sáng tạo có thể **đặt tên riêng**, nâng cấp bằng Tiềm Năng và dùng trong cả PvE lẫn PK.

---

## 4. Chuẩn Hóa Các Nhóm Hiệu Ứng Chiến Đấu (Status Effects & CC)

| Nhóm hiệu ứng | Danh sách chuẩn | Tác động |
| :--- | :--- | :--- |
| **Khống chế cứng (Hard CC)** | Choáng (*Stun*), Đóng Băng (*Freeze*), Câm Lặng/Phong Ấn (*Silence*), Trói Chân (*Root*) | Ngắt chiêu, khóa di chuyển hoặc khóa dùng kỹ năng trong thời gian ngắn. |
| **Sát thương theo thời gian (DoT)** | Thiêu Đốt (*Burn*), Trúng Độc (*Poison*), Chảy Máu (*Bleed*) | Gây sát thương định kỳ mỗi giây. |
| **Suy yếu & Hỗ trợ** | Làm Chậm (*Slow*), Tê Liệt (*Shock*), Phá Giáp (*Armor Break*), Khiên (*Shield*), Tăng Tốc (*Haste*) | Thay đổi nhịp giao tranh, tạo lợi thế di chuyển trên địa hình platform 2D. |
| **Hiệu ứng Kinh Dị (Sanity)** | Rút Lý Trí (*Sanity Drain*), Ảo Giác (*Hallucination*), Hoảng Loạn (*Fear*), Ô Nhiễm Hư Vô (*Corruption*) | Làm nhiễu tầm nhìn/UI nhẹ, đảo hướng di chuyển ngắn hoặc tăng sát thương nhận vào từ Quỷ Dị. |

---

## 5. Ví Dụ Bộ Kỹ Năng Mẫu (Minh Họa Kiến Trúc Build 3 Nhánh)

Ví dụ một nhân vật đang cầm **Vũ khí 1: Trường Kiếm (Kiếm Sĩ – Hệ Lôi)** + **Vũ khí 2: Súng Linh Năng (Xạ Thủ – Hệ Hỏa)**:

- **Đánh thường:** Liên Hoàn Kiếm (3 nhịp chém nhanh).
- **5 Skill Công Pháp Kiếm Sĩ (mặc định):**
  1. `Lv.1` — *Lôi Quang Trảm* (Chém lướt ngang 2D, sát thương Lôi).
  2. `Lv.5` — *Kiếm Khí Hoành Không* (Phóng sóng kiếm khí tầm trung).
  3. `Lv.12` — *Phi Kiếm Hộ Thể* (Gọi 3 phi kiếm xoay quanh gây sát thương cận chiến).
  4. `Lv.25` — *Tấn Lôi Bộ* (Dịch chuyển nhanh qua mục tiêu + gây Tê Liệt).
  5. `Lv.40` — *Vạn Kiếm Quy Tông* (Tuyệt kỹ diện rộng gọi mưa kiếm giáng xuống).
- **3 Ô Skill Mở Rộng (Tự do Build):**
  6. *[Trang bị Hiện đại]* — *Khiên Lõi Năng Lượng* (Bật lá chắn công nghệ hấp thụ sát thương).
  7. *[Dị Năng Kinh Dị]* — *Ánh Nhìn Hư Ảnh* (Gây Hoảng Loạn & rút Lý Trí địch trước mặt).
  8. *[Sáng Tạo Công Pháp / Truyền Thừa]* — *Lôi Hỏa Phá Không* (Chiêu tự chế kết hợp Lôi + Hỏa).
- **5 Skill Bị Động:** *Kiếm Tâm Thông Minh* (Chí mạng), *Kháng Quỷ Dị* (Linh Hồn), *Cường Hóa Nhục Thân* (HP/Giáp), *Song Vũ Khí Cộng Hưởng* (Buff sát thương 3 giây sau khi đổi súng ↔ kiếm), *Hấp Thụ Nguyên Khí* (Đánh quái hồi thêm Nguyên Khí).
