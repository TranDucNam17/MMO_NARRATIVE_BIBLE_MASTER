# COMBAT & FORMULAS — HỆ THỐNG CHỈ SỐ & CÔNG THỨC CHIẾN ĐẤU

> **Trạng thái:** Đã chốt khung v1.0  
> **Liên kết trực tiếp:** [PROGRESSION_AND_REALMS.md](../02-game-design/PROGRESSION_AND_REALMS.md) | [SKILLS_AND_ELEMENTS.md](../02-game-design/SKILLS_AND_ELEMENTS.md) | [PVP_PK_AND_SANITY.md](../02-game-design/PVP_PK_AND_SANITY.md) | [BALANCING_AND_TABLES.md](../02-game-design/BALANCING_AND_TABLES.md)

---

## 1. Triết Lý Thang Số Liệu (NRO-Style Exponential Scale)

- **Thang số liệu bùng nổ (Exponential Scaling):**
  - Tân thủ (`Lv.1 – Phàm Thể`): Sát thương khoảng `20 – 100`, HP khoảng `200 – 500`.
  - Giữa game (`Lv.50 – Phá Hư Cảnh`): Sát thương đạt `50.000 – 300.000`.
  - Cuối game (`Lv.100 – Vĩnh Hằng Cảnh`): Sát thương đạt **hàng triệu đến hàng chục triệu** (`5M – 50M+`).
- **Quy chuẩn Kỹ thuật (Chống Tràn Số):**
  - Server bắt buộc dùng kiểu **`int64` (`long`)** cho HP, MP, Sát thương, EXP, Vàng, Linh Thạch và Tổng Lực Chiến *(tránh lỗi tràn số `int32` ở mức 2.14 tỷ)*.
  - Client hiển thị rút gọn thông minh trên UI chiến đấu (`12.5K`, `3.42M`, `1.05B`) để màn hình 2D không bị che khuất bởi dãy số dài.

---

## 2. Hệ Thống Chỉ Số Nhân Vật (Full Stat Sheet)

### 2.1. Ba Chỉ Số Nền Tảng (Tam Đại Đạo — Cộng Bằng Tiềm Năng & Cảnh Giới)
| Chỉ số gốc | Ký hiệu | Ảnh hưởng chính |
| :--- | :---: | :--- |
| **Nhục Thân** | `BODY` | Tăng mạnh `HP`, `PATK` (Công Vật Lý), `PDEF` (Thủ Vật Lý), `CCRes` (Kháng Khống Chế), sức chịu **Lôi Kiếp**. |
| **Khí Nguyên** | `QI` | Tăng mạnh `MATK` (Công Nguyên Khí – Linh Hồn), `MP`, `CritRate`, `ArmorPen / MagicPen`, tốc độ hồi Nguyên Khí. |
| **Linh Hồn** | `SOUL` | Tăng `MATK`, `MDEF` (Kháng Pháp), `SanityMax` (Lý Trí tối đa), `SanityRes` (Kháng Quỷ Dị/Tâm Ma), sức mạnh Triệu hồi & Hồi phục. |

### 2.2. Nhóm Chỉ Số Chiến Đấu Chi Tiết
| Nhóm | Chỉ số | Ký hiệu | Ghi chú / Giới hạn (Cap) |
| :--- | :--- | :---: | :--- |
| **Sinh tồn** | Sinh Lực tối đa / Nội Lực tối đa | `HP`, `MP` | Không giới hạn cứng (tăng theo Cảnh giới & Đồ). |
| | Lý Trí tối đa | `SanityMax` | Cơ bản `100`, tăng thêm nhờ nhánh **Linh Hồn**. |
| | Hồi phục định kỳ | `HPRegen`, `MPRegen`, `QiRegen` | Hồi mỗi giây (hoặc mỗi nhịp đả tọa). |
| | Hút Máu / Hút Nội Lực | `Lifesteal`, `ManaSteal` | Cap PvP: tối đa `35%`. |
| **Tấn công** | Công Vật Lý | `PATK` | Dùng cho Vũ khí cận chiến, Đạn/Cung, Hóa Thú. |
| | Công Nguyên Khí – Linh Hồn | `MATK` | Dùng cho Pháp thuật, Kiếm khí, Phong Ấn, Dị Năng. |
| | Tỷ Lệ Chí Mạng / ST Chí Mạng | `CritRate` / `CritDmg` | `CritRate` cap `85%`; `CritDmg` cơ bản `150%` (không cap cứng, có thể lên `300%+`). |
| | Xuyên Giáp VL / Xuyên Kháng Pháp | `PenP`, `PenM` | Gồm 2 dạng: Xuyên cố định (`Flat`) và Xuyên phần trăm (`%`, cap `65%`). |
| | Chính Xác | `ACC` | Đối kháng trực tiếp với `EVA` (Né Tránh). |
| | Tốc Độ Đánh / Giảm Hồi Chiêu | `AtkSpd`, `CDR` | `CDR` cap `45%` để tránh spam bất tử. |
| **Phòng thủ** | Thủ Vật Lý / Kháng Pháp | `PDEF`, `MDEF` | Giảm sát thương theo công thức tỷ lệ (cap giảm `80%`). |
| | Né Tránh | `EVA` | Tỷ lệ né hoàn toàn đòn đánh thường/kỹ năng không khóa mục tiêu (cap `50%`). |
| | Kháng Chí Mạng / Giảm ST Chí Mạng | `CritRes`, `CritDmgRes` | Khắc chế các build dồn chí mạng trong PK. |
| | Kháng Khống Chế (Bền Bỉ) | `CCRes` | Giảm thời gian bị Choáng, Đóng Băng, Trói, Hoảng Loạn (cap `60%`). |
| | Phản Sát Thương | `Reflect` | Phản lại `%` sát thương cận chiến nhận vào (cap `30%`). |
| **Đặc thù** | Cường Hóa & Kháng 12 Nguyên Tố | `ElemDmg[i]`, `ElemRes[i]` | Áp dụng cho Ngũ Hành, Quang–Ám và 5 Hệ Hiếm. |
| | Kháng Tụt Lý Trí (Kháng Quỷ Dị) | `SanityRes` | Giảm `%` Lý Trí bị mất từ môi trường/kỹ năng Quỷ Dị (cap `75%`). |
| | Tốc Độ Di Chuyển & Độ Cao Nhảy | `MoveSpd`, `JumpPower` | Phục vụ di chuyển platform 2D và né Lôi Kiếp/Boss. |

---

## 3. Quy Trình Tính Sát Thương (Damage Calculation Pipeline)

Mỗi khi thực thể `A` (người chơi/quái) tấn công thực thể `B`, Server xử lý tuần tự qua **7 bước**:

```mermaid
flowchart LR
    B1["1. Kiểm tra Trúng / Né"] --> B2["2. Sát thương Gốc<br/>(PATK/MATK × Hệ số Skill)"]
    B2 --> B3["3. Tính Giáp / Kháng<br/>sau khi trừ Xuyên Phá"]
    B3 --> B4["4. Hệ số Tương Khắc<br/>12 Nguyên Tố"]
    B4 --> B5["5. Áp Chế Cảnh Giới<br/>(Realm Suppression)"]
    B5 --> B6["6. Kiểm tra Chí Mạng<br/>(Crit / CritRes)"]
    B6 --> B7["7. Biến thiên ngẫu nhiên<br/>±5% & Trừ Khiên / HP"]
```

### Bước 1: Kiểm Tra Trúng / Né (Hit Check)
$$P_{evade} = \text{clamp}\left(EVA_B - ACC_A,\ 0\%,\ 50\%\right)$$
- Nếu kiểm tra Né thành công → hiển thị **`NÉ (MISS)`**, kết thúc đòn đánh. *(Các kỹ năng diện rộng đặt bẫy/Lôi Kiếp/Tâm Ma có cờ `CannotEvade = true`).*

### Bước 2: Sát Thương Gốc Của Kỹ Năng (`RawDmg`)
- Với kỹ năng Vật Lý: $RawDmg = PATK_A \times SkillScale + SkillFlat$
- Với kỹ năng Nguyên Khí – Linh Hồn: $RawDmg = MATK_A \times SkillScale + SkillFlat$
- Với kỹ năng Hỗn Hợp (Song Tu / Cơ Giáp): $RawDmg = (PATK_A \times w_1 + MATK_A \times w_2) \times SkillScale + SkillFlat$

### Bước 3: Giảm Sát Thương Từ Thủ Vật Lý / Kháng Pháp (`Mitigation`)
Sử dụng công thức **giảm dần lợi tức** có hằng số $K(Lv)$ tăng theo Level của kẻ tấn công để dù ở mức triệu sát thương vẫn không bao giờ bị lỗi đánh `0` máu:

$$DEF_{eff} = \max\left(0,\ DEF_B \times (1 - Pen\%_A) - PenFlat_A\right)$$

$$DR = \min\left(0.80,\ \frac{DEF_{eff}}{DEF_{eff} + K(Lv_A)}\right)$$

- Trong đó $K(Lv_A)$ được thiết lập theo bảng cân bằng (gợi ý $K \approx 1.2 \times DEF_{chuẩn}(Lv_A)$ — khi $DEF_{eff} = K$, mục tiêu giảm đúng `50%` sát thương).
- *Ngoại lệ:* Sát thương chuẩn của hệ **Hư Vô** bỏ qua hoàn toàn Bước 3 ($DR = 0$).

### Bước 4: Hệ Số Tương Khắc Nguyên Tố (`ElemMult`)
$$ElemMult = 1 + ElemDmg_A[e] - ElemRes_B[e] + CounterBonus$$
- `CounterBonus` (tương khắc trực tiếp):
  - **Ngũ Hành tương khắc** (`Kim > Mộc > Thổ > Thủy > Hỏa > Kim`): **`+20%`** (bị khắc: **`-10%`**).
  - **Ánh Sáng ↔ Hắc Ám**: **`+20%`** cho cả 2 chiều.
  - **Ánh Sáng → Quỷ Dị**: **`+30%`** (khắc chế mạnh nhất).
  - **5 Hệ Đặc Biệt (Lôi, Băng, Phong, Hư Vô, Quỷ Dị):** `CounterBonus = 0%` với Ngũ Hành (chỉ chịu ảnh hưởng bởi `ElemDmg` và `ElemRes`).
- Giới hạn an toàn: $ElemMult \in [0.50,\ 2.50]$.

### Bước 5: Áp Chế Cảnh Giới (`RealmMult` — Chất Tu Tiên)
Khi chênh lệch **Đại Cảnh Giới** ($\Delta R = Realm_A - Realm_B$):
- Nếu $A$ cao hơn $B$ ($\Delta R > 0$): Tăng thêm `+8%` sát thương mỗi bậc Đại Cảnh Giới chênh lệch (tối đa **`+40%`** để người chơi yếu hơn vẫn có thể lấy kỹ năng/tổ đội đè lại trong PvP).
- Nếu $A$ thấp hơn $B$ ($\Delta R < 0$): Giảm `-6%` sát thương mỗi bậc chênh lệch (tối đa **`-30%`**).

### Bước 6: Chí Mạng (`CritMult`)
$$P_{crit} = \text{clamp}\left(CritRate_A - CritRes_B,\ 5\%,\ 85\%\right)$$
- Nếu nổ Chí Mạng: $CritMult = \max\left(1.20,\ CritDmg_A - CritDmgRes_B\right)$
- Nếu không nổ: $CritMult = 1.0$

### Bước 7: Sát Thương Cuối Cùng (`FinalDmg`)
$$FinalDmg = \max\left(1,\ \left\lfloor RawDmg \times (1 - DR) \times ElemMult \times RealmMult \times CritMult \times \text{Rand}(0.95,\ 1.05) \right\rfloor\right)$$

- **Hấp thụ Khiên:** `FinalDmg` trừ vào lớp Khiên (`Shield`) trước, phần dư mới trừ vào `HP`.
- **Hút Máu:** $Heal = \lfloor FinalDmg \times Lifesteal_A \rfloor$.
- **Phản Đòn:** Nếu là đòn cận chiến, $A$ nhận $\lfloor FinalDmg \times Reflect_B \rfloor$.

---

## 4. Công Thức Hệ Thống Lý Trí / Tâm Ma (Sanity Formulas)

### 4.1. Sát Thương Lý Trí (Khi Bị Trúng Đòn Quỷ Dị / Môi Trường)
$$SanityLoss = BaseLoss \times (1 - SanityRes_B) \times \frac{100}{100 + SoulRealmBonus_B}$$
- `BaseLoss`: Lượng Lý Trí mất gốc (ví dụ: môi trường Vùng Cấm `-1.5/giây`, vi phạm Quy Tắc Quái Đàm `-25`, chiêu hệ Quỷ Dị `-10`).
- `SanityRes`: Chỉ số kháng tụt Lý Trí từ trang bị/bùa (tối đa `75%`).
- `SoulRealmBonus`: Điểm thưởng từ cảnh giới **Linh Hồn** (giúp người tu nhánh Linh Hồn cực kỳ bền bỉ trong Phó bản Kinh dị).

### 4.2. Phạt Khi Ở Trạng Thái Nguy Kịch & Tẩu Hỏa Nhập Ma
- Khi Lý Trí `< 30%`: Mọi sát thương hệ **Quỷ Dị** nhận vào được nhân thêm **`×1.35`**.
- Khi Lý Trí `= 0%` (**Tẩu Hỏa Nhập Ma**): Mất **`3% HP tối đa / giây`** và đảo ngược điều khiển trong `3 giây` mỗi `10 giây` cho tới khi được hồi Lý Trí `≥ 15%`.

---

## 5. Công Thức Hệ Thống Hồi Phục & Hiệu Ứng Khống Chế (CC)

- **Lượng Hồi Máu (Heal):**
  $$FinalHeal = \lfloor (BaseHeal + MATK_{caster} \times HealScale) \times (1 + HealBonus_{caster}) \rfloor$$
- **Thời Gian Khống Chế Thực Tế (`EffectiveCC`):**
  $$EffectiveCC = BaseDuration \times (1 - CCRes_{target})$$
  - *Chống chuỗi khóa chết trong PvP (Diminishing Returns CC):* Nếu mục tiêu bị dính khống chế cứng liên tiếp trong vòng `8 giây`, lần 2 giảm `50%` thời gian, lần 3 miễn nhiễm hoàn toàn trong `4 giây`.

---

## 6. Ví Dụ Kiểm Chứng Số Liệu (Sanity Check)

| Mốc nhân vật | `PATK/MATK` | `DEF` mục tiêu | Hằng số `K(Lv)` | `RawDmg` (Skill 150%) | Giảm trừ `DR` | Sát thương thường | Nổ Chí Mạng (200%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Lv.1 (Phàm Thể)** | `40` | `30` | `50` | `60` | `37.5%` | **~38** | **~75** |
| **Lv.50 (Phá Hư)** | `120,000` | `90,000` | `150,000` | `180,000` | `37.5%` | **~112,500** | **~225,000** |
| **Lv.100 (Vĩnh Hằng)** | `15,000,000` | `12,000,000` | `18,000,000` | `22,500,000` | `40.0%` | **~13.5M** | **~27.0M** |

*(Bảng số liệu chi tiết cho từng Level 1–100 và từng Cảnh giới sẽ được xuất ra bảng tra cứu tại [BALANCING_AND_TABLES.md](../02-game-design/BALANCING_AND_TABLES.md)).*
