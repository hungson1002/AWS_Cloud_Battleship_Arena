<div align="center">

<img src="FrontEnd/public/logo.png" alt="Cloud Battleship Arena logo" width="96" />

# Cloud Battleship Arena

**Game bắn tàu real-time nhiều người chơi, chạy hoàn toàn trên AWS Serverless**

![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Phaser](https://img.shields.io/badge/Phaser-8B5CF6?style=flat-square) ![Node.js](https://img.shields.io/badge/Node.js_24-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900?style=flat-square&logo=awslambda&logoColor=white) ![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=flat-square&logo=amazondynamodb&logoColor=white) ![API Gateway](https://img.shields.io/badge/API_Gateway-FF4F8B?style=flat-square&logo=amazonapigateway&logoColor=white) ![Cognito](https://img.shields.io/badge/Cognito-DD344C?style=flat-square&logo=amazoncognito&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

<img src="docs/images/home.webp" alt="Trang chủ Cloud Battleship Arena" width="100%" />

</div>

---

## Mục lục

- [Giới thiệu](#giới-thiệu)
- [Ảnh chụp màn hình](#ảnh-chụp-màn-hình)
- [Tính năng](#tính-năng)
- [Kiến trúc hệ thống](#kiến-trúc-hệ-thống)
- [Luồng một trận PvP](#luồng-một-trận-pvp)
- [Dữ liệu & hệ thống Rank](#dữ-liệu--hệ-thống-rank)
- [CI/CD & Giám sát](#cicd--giám-sát)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [Cài đặt & chạy](#cài-đặt--chạy)
- [Thành viên](#thành-viên)

---

## Giới thiệu

**Cloud Battleship Arena** là phiên bản hiện đại của trò bắn tàu cổ điển. Người chơi tự bố trí hạm đội 15 ô gồm 2–4 con tàu nhiều hình dạng, rồi đấu với **bot AI** hoặc **người chơi khác theo thời gian thực** (xếp hạng hoặc phòng riêng).

Toàn bộ backend là **Serverless trên AWS**: 19 hàm Lambda đứng sau API Gateway (HTTP + WebSocket), dữ liệu lưu ở DynamoDB, đăng nhập bằng Cognito. Frontend được host trên S3 + CloudFront và deploy tự động bằng GitHub Actions (đăng nhập AWS qua OIDC, không lưu access key).

## Ảnh chụp màn hình

<table>
  <tr>
    <td width="50%"><img src="docs/images/game-modes.webp" alt="Các chế độ chơi" /><br/><sub><b>Chọn chế độ:</b> đấu Bot, PvP xếp hạng, phòng riêng</sub></td>
    <td width="50%"><img src="docs/images/fleet-placement.webp" alt="Bố trí hạm đội" /><br/><sub><b>Bố trí hạm đội:</b> kéo thả, xoay tàu, tự động sắp xếp</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/battle.webp" alt="Màn hình chiến đấu" /><br/><sub><b>Chiến đấu:</b> hạm đội của mình, vùng biển địch và log trận đấu</sub></td>
    <td width="50%"><img src="docs/images/rank-up.webp" alt="Hiệu ứng thăng hạng" /><br/><sub><b>Thăng hạng:</b> hiệu ứng khi lên rank Admiral</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/login.webp" alt="Đăng nhập" /><br/><sub><b>Đăng nhập:</b> Cognito (email, Google, Facebook)</sub></td>
    <td width="50%" valign="middle" align="center">
      <b>Giao diện song ngữ EN / VI</b><br/>
      Light / Dark theme · Responsive<br/>
      Âm thanh chiến trường (Howler.js)
    </td>
  </tr>
</table>

## Tính năng

| Nhóm | Tính năng |
|---|---|
| 🎮 **Chế độ chơi** | Đấu Bot (3 mức độ khó) · PvP xếp hạng qua matchmaking · Phòng riêng bằng mã phòng · Rematch |
| ⚓ **Hạm đội** | Fleet 15 ô, 2–4 tàu nhiều hình dạng · Custom Shipyard · Kéo thả, xoay, auto-arrange |
| ⚡ **Real-time** | WebSocket cho bắn, chat, emote, đồng bộ trạng thái · Server kiểm tra hạm đội, lượt đi và kết quả bắn (chống gian lận từ client) |
| 🏆 **Xếp hạng** | 7 bậc rank từ Bronze đến Admiral · Rank Point tính theo độ chính xác, số lượt, kết quả và chênh lệch rank · Bảng xếp hạng Top Commanders |
| 👤 **Hồ sơ** | Lịch sử đấu, tỉ lệ thắng · Đổi username · Upload avatar có crop (S3 pre-signed URL) |
| 🔐 **Xác thực** | Amazon Cognito: email/mật khẩu, Google, Facebook, khôi phục mật khẩu |

## Kiến trúc hệ thống

```mermaid
flowchart LR
    U([👤 Người chơi])

    subgraph Edge["🌐 Frontend hosting"]
        CF[CloudFront CDN]
        S3W[(S3<br/>static website)]
    end

    subgraph Auth["🔐 Xác thực"]
        COG[Amazon Cognito<br/>User Pool + OAuth]
    end

    subgraph API["🚪 Amazon API Gateway"]
        HTTP[HTTP API<br/>REST + JWT]
        WS[WebSocket API<br/>connect · default · disconnect]
    end

    subgraph Compute["⚡ AWS Lambda · Node.js 24"]
        RL[Room handlers<br/>create · join · matchmake<br/>ready · rematch · leave]
        UL[User handlers<br/>profile · avatar · history<br/>leaderboard]
        WL[WebSocket handlers<br/>connect · message · disconnect]
        WU[Warm-up<br/>mỗi 5 phút]
    end

    subgraph Data["🗄️ Lưu trữ"]
        DDB[(DynamoDB<br/>Rooms · Connections · ChatMessages<br/>User · EmailIndex · MatchHistory)]
        S3A[(S3<br/>Avatar)]
    end

    subgraph Ops["📈 Vận hành"]
        CW[CloudWatch<br/>Dashboard + Alarms]
        SNS[SNS<br/>Email cảnh báo]
    end

    U --> CF --> S3W
    U -- đăng nhập --> COG
    U -- REST + JWT --> HTTP
    U <-- WebSocket --> WS
    HTTP --> RL & UL
    WS --> WL
    RL & UL & WL --> DDB
    UL -- pre-signed URL --> S3A
    WL -- postToConnection --> WS
    WU -.-> RL & WL
    Compute -.-> CW --> SNS
```

- **Frontend** (React 19 + Vite, bàn cờ vẽ bằng Phaser) được build rồi đẩy lên S3, phân phối qua CloudFront.
- **HTTP API** dùng cho các thao tác một lần: tạo/vào phòng, matchmaking, nộp hạm đội, hồ sơ, lịch sử đấu, bảng xếp hạng.
- **WebSocket API** dùng trong trận. Mỗi kết nối được lưu `connectionId ↔ roomCode` trong bảng `Connections`, rồi Lambda đẩy sự kiện tới đối thủ bằng `postToConnection`.
- **Infrastructure as Code:** backend định nghĩa bằng AWS SAM (`BackEnd/template.yaml`); hosting frontend và monitoring CloudFront bằng CloudFormation (`Infra/`).

## Luồng một trận PvP

```mermaid
sequenceDiagram
    autonumber
    actor A as Người chơi A
    actor B as Người chơi B
    participant H as HTTP API + Lambda
    participant W as WebSocket API + Lambda
    participant D as DynamoDB

    A->>H: POST /api/matchmaking
    H->>D: Tạo phòng chờ (có TTL)
    B->>H: POST /api/matchmaking
    H->>D: Ghép B vào phòng của A
    A->>W: connect + SUBSCRIBE_ROOM
    B->>W: connect + SUBSCRIBE_ROOM
    W->>D: Lưu connectionId ↔ roomCode
    A->>H: POST /api/rooms/{code}/ready (hạm đội)
    B->>H: POST /api/rooms/{code}/ready (hạm đội)
    H->>D: Kiểm tra hạm đội hợp lệ → IN_PROGRESS
    loop Mỗi lượt bắn
        A->>W: SHOOT {row, col}
        W->>D: Kiểm tra đúng lượt, tính trúng/trượt trên bảng của B
        W-->>A: Kết quả bắn
        W-->>B: Kết quả bắn + đổi lượt
    end
    W->>D: Kết thúc trận → lưu MatchHistory, cập nhật Rank Point
    W-->>A: Kết quả trận + RP thay đổi
    W-->>B: Kết quả trận + RP thay đổi
```

> Server là nơi duy nhất quyết định trúng/trượt và lượt đi. Bảng của đối thủ được ẩn trước khi gửi về client, nên người chơi không thể xem trộm hay sửa kết quả từ trình duyệt.

## Dữ liệu & hệ thống Rank

```mermaid
erDiagram
    USER ||--o{ MATCH_HISTORY : "có"
    USER ||--|| EMAIL_INDEX : "tra cứu theo email"
    ROOMS ||--o{ CONNECTIONS : "gồm các kết nối"
    ROOMS ||--o{ CHAT_MESSAGES : "chứa"

    USER {
        string userId PK
        string username "GSI"
        string rank "GSI (rank, rankPoints)"
        number rankPoints
        string avatarUrl
    }
    EMAIL_INDEX {
        string email PK
        string userId
    }
    ROOMS {
        string roomCode PK
        string status
        list players
        string currentTurnUserId
        number ttl
    }
    CONNECTIONS {
        string connectionId PK
        string roomCode "GSI"
        string userId
        number ttl
    }
    CHAT_MESSAGES {
        string roomCode PK
        string messageKey "sort key"
        number ttl
    }
    MATCH_HISTORY {
        string userId PK
        string endedAt "sort key"
        string matchId
        string mode
        string winnerId
        number player1Shots
        number player2Shots
    }
```

Các bảng tạm (`Rooms`, `Connections`, `ChatMessages`) bật **TTL** để DynamoDB tự xóa dữ liệu cũ, không cần job dọn dẹp. Bảng xếp hạng đọc từ GSI `(rank, rankPoints)` nên không phải scan cả bảng.

**Các bậc rank** (theo Rank Point):

| Bậc | RP tối thiểu | | Bậc | RP tối thiểu |
|---|---|---|---|---|
| Unranked | 0 | | Diamond | 2 200 |
| Bronze | 200 | | Master | 3 100 |
| Silver | 500 | | **Admiral** | **4 000** |
| Gold | 950 | | | |
| Platinum | 1 500 | | | |

<p>
  <img src="FrontEnd/src/assets/badge/bronze.webp" width="56" alt="Bronze" />
  <img src="FrontEnd/src/assets/badge/silver.webp" width="56" alt="Silver" />
  <img src="FrontEnd/src/assets/badge/gold.webp" width="56" alt="Gold" />
  <img src="FrontEnd/src/assets/badge/platinum.webp" width="56" alt="Platinum" />
  <img src="FrontEnd/src/assets/badge/diamond.webp" width="56" alt="Diamond" />
  <img src="FrontEnd/src/assets/badge/master.webp" width="56" alt="Master" />
  <img src="FrontEnd/src/assets/badge/admiral.webp" width="56" alt="Admiral" />
</p>

## CI/CD & Giám sát

```mermaid
flowchart LR
    Dev[git push<br/>main / develop] --> GA[GitHub Actions]
    GA -- OIDC AssumeRole --> IAM[IAM Role]
    GA --> B[npm ci + vite build]
    B --> S3[(S3 bucket)]
    S3 --> INV[CloudFront<br/>invalidation]
    INV --> Live([🌐 Website])
```

- **Deploy frontend:** mỗi lần push thay đổi trong `FrontEnd/**`, workflow `deploy-frontend.yml` tự build, sync lên S3 rồi invalidate CloudFront. Workflow đăng nhập AWS bằng **OIDC** nên không cần lưu access key trong GitHub.
- **Giám sát:** CloudWatch Dashboard cho Lambda, DynamoDB và CloudFront. Có alarm cho lỗi Lambda, throttle Lambda, throttle đọc/ghi DynamoDB và lỗi của CloudFront; cảnh báo được gửi qua email bằng SNS.
- **Giảm cold start:** hàm `WarmUpController` được gọi theo lịch mỗi 5 phút để giữ các Lambda chính luôn sẵn sàng.

## Cấu trúc thư mục

```text
AWS_Cloud_Battleship_Arena/
├── BackEnd/                 # AWS SAM application
│   ├── template.yaml        # Lambda, API Gateway, DynamoDB, S3, alarms
│   └── src/
│       ├── handlers/        # Room + WebSocket handlers
│       │   └── users/       # Profile, avatar, history, leaderboard
│       ├── services/        # roomService, connectionService, rankService
│       └── lib/             # DynamoDB client, HTTP helpers, room sanitizer
├── FrontEnd/                # React 19 + Vite
│   └── src/
│       ├── pages/           # Home, Lobby, Game, Profile, Leaderboard, Auth
│       ├── game/            # Phaser scene, game logic, bot AI, rank config
│       ├── components/      # UI components
│       └── services/        # REST / WebSocket / sound services
├── Infra/                   # CloudFormation: S3 + CloudFront hosting, monitoring
├── .github/workflows/       # Deploy frontend (OIDC)
└── docs/images/             # Ảnh dùng trong README
```

## Cài đặt & chạy

**Yêu cầu:** Node.js 20+, AWS CLI và AWS SAM CLI đã cấu hình profile.

### 1. Deploy backend

```bash
cd BackEnd
sam build
sam deploy --guided
```

Sau khi deploy, lấy `HttpApiUrl` và `WebSocketUrl` ở phần **Outputs**.

### 2. Chạy frontend

```bash
cd FrontEnd
npm install
```

Tạo file `FrontEnd/.env`:

```env
VITE_API_BASE_URL=https://xxxx.execute-api.<region>.amazonaws.com
VITE_WS_BASE_URL=wss://xxxx.execute-api.<region>.amazonaws.com/<stage>
VITE_AWS_USER_POOL_ID=<region>_xxxxxxxx
VITE_AWS_USER_POOL_CLIENT_ID=xxxxxxxxxxxxxxxxxxxx
VITE_CLOUDFRONT_DOMAIN=xxxx.cloudfront.net
# Tuỳ chọn: đăng nhập Google / Facebook
VITE_AWS_COGNITO_DOMAIN=your-domain.auth.<region>.amazoncognito.com
VITE_FRONTEND_APP_URL=http://localhost:5173
```

```bash
npm run dev   # http://localhost:5173
```

> Chế độ **đấu Bot** chạy hoàn toàn ở client, nên có thể chơi thử ngay cả khi chưa deploy backend.

> ⚠️ Không commit file `.env`, access key hay token lên Git.

## Thành viên

- **Nguyễn Lê Hoàn Hảo** · [@HaoAboutMe](https://github.com/HaoAboutMe)
- **Nguyễn Hùng Sơn** · [@hungson1002](https://github.com/hungson1002)

Dự án nhóm thực hiện trong chương trình **AWS First Cloud Journey** (05/2026 – 07/2026).
