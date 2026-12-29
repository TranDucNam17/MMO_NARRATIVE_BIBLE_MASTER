# NETWORK PROTOCOL — GIAO THỨC MẠNG & DANH SÁCH OPCODE

> **Trạng thái:** Đã chốt khung v1.0  
> **Stack truyền tải:** TCP + TLS 1.3 *(hoặc WebSocket Binary WSS)* • Serialization: **MessagePack-CSharp / Protobuf** (chia sẻ qua `HonNguyen.Shared`)  
> **Liên kết trực tiếp:** [ARCHITECTURE.md](./ARCHITECTURE.md) | [ZONES_AND_SERVER_LOOP.md](./ZONES_AND_SERVER_LOOP.md) | [SECURITY_AND_ANTICHEAT.md](../05-ops-qa/SECURITY_AND_ANTICHEAT.md)

---

## 1. Lựa Chọn Giao Thức & Tuần Tự Hóa (Transport & Serialization)

- **Giao thức vận chuyển:** **TCP kết hợp TLS 1.3** *(hoặc WebSocket Binary `WSS` để vượt firewall/mạng di động 4G/5G mượt mà và sẵn sàng mở rộng WebGL)*. Không dùng UDP thuần cho MVP để đảm bảo mọi gói tin kỹ năng, đập đồ, giao dịch và quy tắc kinh dị đến đúng thứ tự `100%`.
- **Tuần tự hóa nhị phân (Binary Serialization):** Dùng **MessagePack-CSharp** *(hoặc Protobuf)* định nghĩa trực tiếp trong **`HonNguyen.Shared`**.
  - Kích thước gói tin nhỏ hơn `60–75%` so với JSON văn bản → tiết kiệm data 4G cho người chơi Mobile và tăng khả năng chịu tải CCU của Gateway.
  - Bật nén **LZ4** tự động cho các gói tin lớn (`> 512 bytes`) như `S2C_ZoneFullSnapshot`, `S2C_InventorySync` hoặc kết quả tìm kiếm Chợ.

---

## 2. Cấu Trúc Khung Gói Tin (Packet Framing)

Mỗi gói tin truyền qua kết nối tuân theo định dạng khung chuẩn `10-byte Header + Payload`:

```text
+-------------------+-------------------+-------------------+------------------------+
| Length (4 bytes)  | Opcode (2 bytes)  | SeqNo (4 bytes)   | Payload (N bytes)      |
| uint32 (Max 64KB) | uint16            | uint32 (Anti-Rep) | MessagePack / Protobuf |
+-------------------+-------------------+-------------------+------------------------+
```

- **`Length`:** Tổng độ dài gói tin (giới hạn cứng `≤ 64 KB` chống tấn công tràn bộ nhớ).
- **`Opcode`:** Mã định danh loại gói tin (phân dải rõ ràng theo từng module).
- **`SeqNo`:** Số thứ tự tăng dần theo phiên — dùng để phát hiện gói tin trùng lặp (**Anti-Replay**) và chống spam macro.

---

## 3. Phân Dải Danh Mục Opcode Chính

*(Quy ước: `C2S` = Client gửi lên Server, `S2C` = Server gửi về Client)*

| Dải Opcode | Phân hệ | Các gói tin cốt lõi tiêu biểu |
| :---: | :--- | :--- |
| **`0x0100`** | **Auth & Session** | `C2S_HandshakeAuth`, `S2C_AuthResult`, `C2S_HeartbeatPing`, `S2C_HeartbeatPong`, `C2S_ReconnectSession`, `S2C_ForceKick` |
| **`0x0200`** | **Map, Zone & Di chuyển** | `C2S_MoveInput`, `S2C_ZoneTickSnapshot` *(Delta AOI 20Hz)*, `S2C_PositionCorrection`, `C2S_RequestChangeMap`, `C2S_RequestChangeZone`, `S2C_ZoneFullSnapshot` |
| **`0x0300`** | **Chiến Đấu & Song Vũ Khí** | `C2S_BasicAttack`, `C2S_CastSkill` *(Slot 1–8)*, `C2S_WeaponSwap`, `S2C_CombatDamageBatch` *(int64)*, `S2C_StatusEffectSync`, `S2C_BossTelegraph` |
| **`0x0400`** | **Lý Trí & Quy Tắc Kinh Dị** | `S2C_SanityUpdate`, `S2C_HorrorRulesAssign` *(3–5 luật)*, `C2S_InteractObject` *(Công tắc/Phòng an toàn)*, `S2C_IllusionMobSpawn` *(chỉ gửi riêng cho người `< 30%` Lý Trí)* |
| **`0x0500`** | **Cảnh Giới & Trang Bị** | `C2S_AddPotential`, `C2S_BreakthroughRequest`, `S2C_TribulationPhaseSync` *(Tâm Ma / Lôi Kiếp)*, `C2S_EquipItem`, `C2S_EnhanceItem`, `C2S_AdvanceItem`, `C2S_LockAwakenItem`, `C2S_CraftItem` |
| **`0x0600`** | **Giao Dịch, Chợ & Cá Cược** | `C2S_TradeInvite/Lock/Confirm`, `C2S_MarketSearch/List/Buy/Bid`, `C2S_WagerPKInvite/SetBet`, `S2C_CurrencySync` |
| **`0x0700`** | **Cộng Đồng & Chat** | `C2S_ChatSend` *(7 kênh + ItemLink)*, `S2C_ChatReceive`, `C2S_PartyAction`, `C2S_GuildSectClanAction`, `C2S_DualCultivationSync` *(50%–100%)* |
| **`0x0800`** | **Boss, Phó Bản & Nhiệm Vụ** | `S2C_WorldBossAnnounce`, `S2C_BossDamageRankTop10` *(1Hz)*, `C2S_DungeonEnter`, `C2S_QuestAccept/Complete`, `C2S_DiscipleCommand` |

---

## 4. Heartbeat, Reconnect & Xử Lý Mất Mạng (Mobile-First)

1. **Heartbeat:** Client gửi `C2S_HeartbeatPing` mỗi **`5 giây`** (kèm đo Ping hiển thị góc màn hình). Nếu Server không nhận được gói tin nào trong **`15 giây`**, Gateway đánh dấu kết nối là `Disconnected`.
2. **Grace Window Reconnect (`15 giây`):**
   - Khi người chơi Mobile chuyển Wi-Fi ↔ 4G hoặc nhận cuộc gọi ngắn, nhân vật chưa bị đá văng khỏi Phó bản/Khu Boss ngay lập tức mà giữ trạng thái chờ `15 giây`.
   - Trong thời gian này, Client tự động gọi `C2S_ReconnectSession` với `SessionToken` hợp lệ → khôi phục toàn bộ trạng thái tức thì.
3. **Giới Hạn Tốc Độ Gói Tin (Rate Limiting):**
   - Gateway chặn theo từng Opcode (ví dụ: `C2S_MoveInput ≤ 25 gói/giây`, `C2S_MarketSearch ≤ 2 gói/giây`, `C2S_ChatWorld ≤ 1 gói/15 giây`). Vượt ngưỡng liên tục sẽ tự động cảnh báo và ngắt kết nối chống DDoS/Flood.
