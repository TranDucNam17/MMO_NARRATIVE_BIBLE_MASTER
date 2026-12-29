# ARCHITECTURE — KIẾN TRÚC TỔNG THỂ HỆ THỐNG MMO (.NET C# + UNITY 2D)

> **Trạng thái:** Đã chốt khung v1.0  
> **Tech Stack:** Client **Unity 2D (C#)** • Server **C# (.NET 8/9)** • DB **PostgreSQL** • Cache/PubSub **Redis** • Shared **`HonNguyen.Shared`**  
> **Liên kết trực tiếp:** [ZONES_AND_SERVER_LOOP.md](./ZONES_AND_SERVER_LOOP.md) | [DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md) | [NETWORK_PROTOCOL.md](./NETWORK_PROTOCOL.md) | [DATA_PIPELINE_AND_CONFIGS.md](./DATA_PIPELINE_AND_CONFIGS.md)

---

## 1. Triết Lý Kiến Trúc (Modular Monolith → Distributed MMO)

Để triển khai nhanh bản **MVP (1.000 – 3.000 CCU)** nhưng vẫn mở rộng dễ dàng lên **10.000+ CCU** mà không phải đập code viết lại:
- **Giai đoạn 1 (MVP / Alpha / Beta):** Thiết kế theo mô hình **Modular Monolith** trên **.NET 8/9** — tách rõ các module độc lập trong code (`Auth`, `Gateway`, `ZoneEngine`, `Market`, `Social`, `DungeonInstance`) chạy chung 1–2 tiến trình server để dễ debug và tiết kiệm chi phí hạ tầng.
- **Giai đoạn 2 (Scale / Nhiều Server):** Tách từng module thành các process/node riêng biệt giao tiếp qua **Redis Pub/Sub** hoặc **gRPC** mà không đổi logic game.
- **Server-Authoritative 100%:** Toàn bộ tính toán sát thương (`COMBAT_AND_FORMULAS`), rơi đồ, cường hóa `+1 → +16`, tiến giai Kim Sắc, Lý Trí (Sanity), AI Boss và giao dịch Chợ đều chạy và xác thực tuyệt đối trên Server.

---

## 2. Sơ Đồ Kiến Trúc Tổng Thể

```mermaid
flowchart TD
    subgraph Clients["Multi-Platform Clients (Unity 2D C#)"]
        PC["PC Client"]
        AND["Android Client"]
        IOS["iOS Client"]
    end

    CDN["CDN (Unity Addressables)<br/>Hot-Update Assets & Configs"] -.-> Clients

    Clients <-->|"HTTPS (Auth / Patch)"| AUTH["Auth & Login API<br/>(.NET Minimal API)"]
    Clients <-->|"TCP / WebSocket Binary"| GW["Gateway Server<br/>(Connection, Rate-Limit, Encryption)"]

    subgraph GameCore["Game Server Cluster (.NET 8/9)"]
        ZONE["Zone / Map Server<br/>(10-20 Khu/Map, 20Hz Loop, AI, Combat)"]
        INST["Instance Server<br/>(Phó Bản Top-Down Kinh Dị, Lôi Đài, Độ Kiếp)"]
        WORLD["World & Social Service<br/>(Bang/Tông Môn/Gia Tộc, Chat, Boss Timer)"]
        MARKET["Market & Trade Service<br/>(Trade 1-1, Chợ Ký Gửi, Đấu Giá, Cá Cược PK)"]
    end

    GW <--> ZONE
    GW <--> INST
    GW <--> WORLD
    GW <--> MARKET

    subgraph DataLayer["Data & Persistence Layer"]
        REDIS[("Redis<br/>Session, Cache, Locks, Leaderboard, Pub/Sub")]
        PG[("PostgreSQL<br/>Accounts, Characters, Items, Guilds, Audit Logs")]
    end

    AUTH <--> REDIS
    AUTH <--> PG
    GameCore <--> REDIS
    GameCore <--> PG
```

---

## 3. Vai Trò Từng Thành Phần

| Thành phần | Công nghệ đề xuất | Nhiệm vụ cốt lõi |
| :--- | :--- | :--- |
| **`HonNguyen.Shared`** | `.NET Standard 2.1` Class Library | Thư viện dùng chung giữa Unity Client & .NET Server: Enums (12 Cột Trụ, 12 Nguyên Tố, 7 Phẩm Chất), Packet Models, Công thức tính chỉ số. |
| **Auth & Login Service** | ASP.NET Core Web API | Đăng ký/đăng nhập đa nền tảng (Cross-progression), phát hành JWT/Session Token, chọn máy chủ & kiểm tra phiên bản bản vá. |
| **Gateway Server** | .NET `System.Net.Sockets` / `Kestrel` | Tiếp nhận kết nối TCP/WebSocket từ PC & Mobile, mã hóa gói tin, chống spam packet (Rate Limiting), định tuyến gói tin đến đúng Zone/Instance. |
| **Zone / Map Server** | .NET Async + Actor-per-Zone | Vận hành toàn bộ bản đồ dã ngoại/thành thị chia Khu (`10–20 Khu/map`), AI Quái/Boss Thế Giới, combat `20 Hz`, PK Cờ Màu/Cờ Đen. |
| **Instance Server** | .NET Dynamic Room | Khởi tạo phòng riêng cho **Phó Bản Top-Down Kinh Dị**, Bí Cảnh, Doanh Trại, **Lôi Đài 1v1/3v3**, và không gian **Độ Kiếp (Tâm Ma + Lôi Kiếp)**. |
| **World & Social Service** | .NET + Redis Pub/Sub | Quản lý Chat 7 kênh, Tổ đội, Đạo Lữ Song Tu (`50%–100%`), Bang Hội / Tông Môn / Gia Tộc, bộ hẹn giờ Boss Thế Giới & Đêm Quỷ Dị. |
| **Market & Trade Service** | .NET + PostgreSQL Transactions | Xử lý giao dịch nguyên tử (ACID): Trade 1-1, Chợ Ký Gửi/Đấu Giá (thuế `5%`), giữ tài sản trung gian cho **Thách Đấu Cá Cược PK**. |
| **PostgreSQL** | PostgreSQL `16+` | Lưu trữ bền vững toàn bộ dữ liệu tài khoản, nhân vật, đồ đạc (`int64` + `JSONB`), lịch sử giao dịch chống dupe. |
| **Redis** | Redis `7+` | Lưu Session online, Distributed Lock chống dupe đồ khi chuyển khu/giao dịch, Bảng Xếp Hạng (Sorted Sets) và Pub/Sub Chat/Thông báo Boss. |

---

## 4. Luồng Dữ Liệu Quan Trọng (Critical Flows)

1. **Đăng nhập & Vào Game:** `Client → Auth API (xác thực + lấy Token) → Gateway (gửi Token) → Redis xác nhận (đá phiên đăng nhập cũ nếu đăng nhập thiết bị khác) → Load Nhân Vật từ PG/Redis → Đưa vào Zone Đô Thị Huyền Minh`.
2. **Giao dịch / Đập đồ / Tiến giai:** Mọi thao tác thay đổi tài sản quý đều đi qua **Lock theo CharacterID + PostgreSQL Transaction** và ghi đồng thời **Audit Log** trước khi phản hồi thành công về Client.
3. **Chuyển Map / Đổi Khu:** `Client gửi RequestChangeZone → Zone cũ khóa thao tác giao dịch/kiểm tra không đang PvP → Gỡ nhân vật khỏi Zone cũ → Thêm vào Zone mới → Gửi Snapshot trạng thái Zone mới về Client`.
