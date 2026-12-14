<div align="center">

<img src="docs/images/banner.webp" alt="Cloud Battleship Arena" width="100%" />

<br/>

**Game bắn tàu real-time nhiều người chơi, chạy hoàn toàn trên AWS Serverless.**

![React 19](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white) ![Phaser](https://img.shields.io/badge/Phaser-8B5CF6?style=for-the-badge) ![Node.js 24](https://img.shields.io/badge/Node.js_24-339933?style=for-the-badge&logo=nodedotjs&logoColor=white) ![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900?style=for-the-badge) ![API Gateway](https://img.shields.io/badge/API_Gateway-FF4F8B?style=for-the-badge) ![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=for-the-badge) ![Cognito](https://img.shields.io/badge/Cognito-DD344C?style=for-the-badge) ![CloudFront](https://img.shields.io/badge/CloudFront-8C4FFF?style=for-the-badge) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

<a href="#cách-chơi">Cách chơi</a> · <a href="#hệ-thống-rank">Hệ thống rank</a> · <a href="#bên-dưới-là-aws">Kỹ thuật</a> · <a href="#chạy-thử">Chạy thử</a>

<br/>

<img src="docs/images/demo.webp" alt="Demo trận đấu" width="100%" />

</div>

## Cách chơi

<table>
  <tr>
    <td width="33%" valign="top"><img src="docs/images/step-mode.webp" alt="Chọn chế độ" /><h4>1. Chọn chế độ</h4>Đấu Bot với 3 mức độ khó, PvP xếp hạng qua matchmaking, hoặc tạo phòng riêng bằng mã để rủ bạn bè.</td>
    <td width="33%" valign="top"><img src="docs/images/step-fleet.webp" alt="Bố trí hạm đội" /><h4>2. Bố trí hạm đội</h4>Hạm đội 15 ô gồm 2–4 tàu nhiều hình dạng. Kéo thả, xoay, tự động sắp xếp hoặc tự thiết kế ở Custom Shipyard.</td>
    <td width="33%" valign="top"><img src="docs/images/step-battle.webp" alt="Khai hỏa" /><h4>3. Khai hỏa</h4>Bắn từng ô trên vùng biển địch, mỗi lượt 30 giây. Chat và gửi emote với đối thủ ngay trong trận.</td>
  </tr>
</table>

Giao diện song ngữ **EN / VI**, có light / dark theme và âm thanh chiến trường. Đăng nhập bằng email, Google hoặc Facebook qua Amazon Cognito.

## Hệ thống rank

Mỗi trận PvP xếp hạng cộng hoặc trừ **Rank Point** dựa trên kết quả, độ chính xác, số lượt bắn và chênh lệch rank giữa hai người. Leo đủ điểm sẽ được thăng hạng.

<table>
  <tr>
    <td align="center"><img src="FrontEnd/src/assets/badge/bronze.webp" width="64" alt="Bronze" /><br/><b>Bronze</b><br/><sub>200 RP</sub></td>
    <td align="center"><img src="FrontEnd/src/assets/badge/silver.webp" width="64" alt="Silver" /><br/><b>Silver</b><br/><sub>500 RP</sub></td>
    <td align="center"><img src="FrontEnd/src/assets/badge/gold.webp" width="64" alt="Gold" /><br/><b>Gold</b><br/><sub>950 RP</sub></td>
    <td align="center"><img src="FrontEnd/src/assets/badge/platinum.webp" width="64" alt="Platinum" /><br/><b>Platinum</b><br/><sub>1 500 RP</sub></td>
    <td align="center"><img src="FrontEnd/src/assets/badge/diamond.webp" width="64" alt="Diamond" /><br/><b>Diamond</b><br/><sub>2 200 RP</sub></td>
    <td align="center"><img src="FrontEnd/src/assets/badge/master.webp" width="64" alt="Master" /><br/><b>Master</b><br/><sub>3 100 RP</sub></td>
    <td align="center"><img src="FrontEnd/src/assets/badge/admiral.webp" width="64" alt="Admiral" /><br/><b>Admiral</b><br/><sub>4 000 RP</sub></td>
  </tr>
</table>

<img src="docs/images/rank-up.webp" alt="Hiệu ứng thăng hạng" width="100%" />

Bảng xếp hạng **Top Commanders** và trang hồ sơ (lịch sử đấu, tỉ lệ thắng, avatar) đọc thẳng từ DynamoDB.

## Bên dưới là AWS

<img src="docs/images/architecture.webp" alt="Kiến trúc AWS" width="100%" />

Những điểm kỹ thuật đáng chú ý:

1. **Server quyết định mọi thứ.** Lượt đi, trúng / trượt và tính hợp lệ của hạm đội đều do Lambda kiểm tra. Bảng của đối thủ được ẩn trước khi gửi về client nên không thể xem trộm.
2. **WebSocket không cần server.** API Gateway giữ kết nối, mỗi `connectionId` được gắn với `roomCode` trong DynamoDB, Lambda đẩy sự kiện tới đối thủ bằng `postToConnection`.
3. **Dữ liệu tự dọn.** Các bảng tạm (`Rooms`, `Connections`, `ChatMessages`) bật TTL nên DynamoDB tự xóa dữ liệu cũ, không cần job dọn dẹp.
4. **Bảng xếp hạng không scan.** Leaderboard đọc từ GSI `(rank, rankPoints)`.
5. **Infrastructure as Code.** Backend định nghĩa bằng AWS SAM (`BackEnd/template.yaml`), hosting và monitoring bằng CloudFormation (`Infra/`).
6. **Deploy không lưu key.** GitHub Actions đăng nhập AWS qua OIDC, build rồi sync lên S3 và invalidate CloudFront.
7. **Giám sát và giảm cold start.** CloudWatch alarm cho Lambda, DynamoDB, CloudFront gửi email qua SNS. Hàm warm-up chạy mỗi 5 phút.

<details>
<summary><b>Luồng một trận PvP</b></summary>
<br/>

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

</details>

<details>
<summary><b>Bảng DynamoDB</b></summary>
<br/>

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

</details>

<details>
<summary><b>Pipeline CI/CD</b></summary>
<br/>

```mermaid
flowchart LR
    Dev[git push<br/>main / develop] --> GA[GitHub Actions]
    GA -- OIDC AssumeRole --> IAM[IAM Role]
    GA --> B[npm ci + vite build]
    B --> S3[(S3 bucket)]
    S3 --> INV[CloudFront<br/>invalidation]
    INV --> Live([Website])
```

</details>

<details>
<summary><b>Cấu trúc thư mục</b></summary>
<br/>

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

</details>

## Chạy thử

Chế độ **đấu Bot** chạy hoàn toàn ở client, nên có thể chơi ngay mà không cần tài khoản AWS:

```bash
cd FrontEnd
npm install
npm run dev   # http://localhost:5173
```

<details>
<summary><b>Deploy đầy đủ lên AWS (PvP, đăng nhập, xếp hạng)</b></summary>
<br/>

**Yêu cầu:** Node.js 20+, AWS CLI và AWS SAM CLI đã cấu hình profile.

```bash
cd BackEnd
sam build
sam deploy --guided
```

Lấy `HttpApiUrl` và `WebSocketUrl` ở phần **Outputs**, rồi tạo `FrontEnd/.env`:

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

Không commit file `.env`, access key hay token lên Git.

</details>

## Đội ngũ

<table>
  <tr>
    <td align="center"><a href="https://github.com/HaoAboutMe"><img src="https://github.com/HaoAboutMe.png" width="72" /><br/><b>Nguyễn Lê Hoàn Hảo</b></a></td>
    <td align="center"><a href="https://github.com/hungson1002"><img src="https://github.com/hungson1002.png" width="72" /><br/><b>Nguyễn Hùng Sơn</b></a></td>
  </tr>
</table>

Dự án nhóm trong chương trình **AWS First Cloud Journey** (05/2026 – 07/2026).
