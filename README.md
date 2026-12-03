# MultiMart — Thương mại điện tử và quản lý tồn kho đa kho

**MultiMart** kết nối cửa hàng trực tuyến với hệ thống vận hành nhiều kho. Khách hàng chọn sản phẩm, đặt hàng và theo dõi đơn. Nhân viên quản lý hàng hóa trong phạm vi kho được giao. Quản trị viên theo dõi đơn hàng, tồn kho, tài khoản và thanh toán.

Điểm trọng tâm của dự án là giữ chỗ hàng trong PostgreSQL để tránh bán vượt tồn khi nhiều khách đặt cùng lúc. Sau khi giao dịch tồn kho được commit, Redis Pub/Sub và Socket.IO chuyển cập nhật đến các giao diện liên quan.

**Bản triển khai trực tuyến**

- Cửa hàng MultiMart tại [multimart.io.vn](https://multimart.io.vn/).
- API tại [api.multimart.io.vn](https://api.multimart.io.vn/) và điểm kiểm tra trạng thái tại [/health](https://api.multimart.io.vn/health).

Với cấu hình mặc định khi chạy toàn bộ hệ thống bằng Docker Compose, các dịch vụ có địa chỉ sau.

| Dịch vụ | Địa chỉ |
| --- | --- |
| Cửa hàng | [http://localhost:3000](http://localhost:3000) |
| Đăng nhập | [http://localhost:3000/login](http://localhost:3000/login) |
| Cổng quản trị | [http://localhost:3000/admin](http://localhost:3000/admin) |
| Cổng nhân viên kho | [http://localhost:3000/staff](http://localhost:3000/staff) |
| REST API | `http://localhost:3001` |
| Kiểm tra API, PostgreSQL, pgvector và Redis | [http://localhost:3001/health](http://localhost:3001/health) |
| PostgreSQL và Redis từ máy host | `127.0.0.1:5433` và `127.0.0.1:6379` |

## 1. Chức năng chính

### 1.1 Tài khoản và phân quyền

- Khách đăng ký bằng Gmail, mở liên kết xác thực để đặt mật khẩu rồi đăng nhập bằng Gmail hoặc tên đăng nhập.
- Người dùng có thể làm mới phiên, đăng xuất, đổi mật khẩu và yêu cầu liên kết đặt lại mật khẩu.
- Quản trị viên có thể mời nhân viên, phân công kho, khóa hoặc mở khóa tài khoản. Đăng ký công khai tạo tài khoản `CUSTOMER`. Các vai trò vận hành là `WAREHOUSE_STAFF` và `ADMIN`.

### 1.2 Mua sắm và đặt hàng

- Tìm sản phẩm theo tên hoặc SKU, lọc theo danh mục, giá và tình trạng còn hàng. Giỏ hàng kiểm tra lại số lượng khả dụng khi dữ liệu sản phẩm thay đổi.
- Nhập thông tin nhận hàng, lưu địa chỉ yêu thích, chọn kho giao hàng hoặc để hệ thống tự phân bổ.
- Kiểm tra tổng tiền trước khi đặt và áp dụng khuyến mãi phù hợp. Backend tính lại giá, khuyến mãi và tồn kho khi tiếp nhận đơn.
- Xem lịch sử, chi tiết và tiến trình của đơn hàng trong tài khoản. Khách có thể hủy đơn đủ điều kiện.

### 1.3 Thanh toán và theo dõi đơn

- Đặt hàng bằng COD hoặc chuyển khoản VietQR khi đã cấu hình tài khoản nhận.
- Với VietQR, đơn chờ thanh toán được giữ hàng trong một thời hạn. SePay có thể tự xác nhận giao dịch khớp, khách có thể gửi yêu cầu đối soát và quản trị viên có thể xử lý dựa trên sao kê.
- Luồng giao hàng đi qua `CONFIRMED` → `SHIPPING` → `DELIVERED`. Đơn VietQR bắt đầu ở `PENDING_PAYMENT` trước khi xác nhận. Đơn có thể chuyển sang `CANCELLED` theo quy tắc nghiệp vụ.

### 1.4 Vận hành kho và quản trị

- Quản trị viên quản lý sản phẩm, danh mục, kho, tồn kho, đơn hàng và khuyến mãi. Dashboard có thống kê bán hàng và cảnh báo tồn thấp.
- Nhân viên nhập hàng, xem lịch sử biến động và xử lý đơn theo phạm vi kho được giao. Quyền cập nhật đơn phụ thuộc kho xuất của đơn.
- PostgreSQL khóa dòng tồn kho khi giữ hàng để tránh bán vượt tồn. Tác vụ định kỳ giải phóng các lượt giữ hàng hết hạn. Thay đổi tồn kho được ghi nhật ký và phát sự kiện sau commit.

### 1.5 Chatbot và dữ liệu demo

- Chatbot trả lời câu hỏi về mua sắm, chính sách, sản phẩm và hàng còn trong kho. Tra cứu đơn qua chatbot yêu cầu đăng nhập và kiểm tra quyền sở hữu đơn.
- Quản trị viên có thể xem hội thoại và cập nhật kho tri thức. Demo chạy được với dữ liệu mẫu và tìm kiếm từ khóa. Claude, Gemini và tìm kiếm ngữ nghĩa là các tích hợp tùy chọn.
- Seed tạo tài khoản cho ba vai trò, các kho, sản phẩm, tồn kho và tài liệu cho chatbot.

## 2. Phạm vi của bản demo

| Có thể trình diễn ngay sau khi seed | Cần cấu hình thêm |
| --- | --- |
| Đăng nhập ba vai trò, đặt hàng COD, nhập kho, cảnh báo và nhật ký tồn kho | Gmail SMTP cho xác thực, lời mời nhân viên và đặt lại mật khẩu |
| Xem sản phẩm, đặt hàng, theo dõi đơn và hỏi chatbot bằng kho tri thức mẫu | VietQR và SePay cho chuyển khoản, Claude hoặc Gemini cho sinh câu trả lời và Voyage AI cho tìm kiếm ngữ nghĩa |

Các luồng ngoài phạm vi demo gồm thanh toán thẻ hoặc ví điện tử qua cổng thật, hoàn tiền tự động, quản lý trả hàng chuyên biệt và theo dõi vị trí tài xế bằng GPS.

## 3. Công nghệ và tổ chức mã nguồn

| Thành phần | Công nghệ |
| --- | --- |
| Giao diện | Next.js 16 App Router, React 19, TypeScript, Bootstrap, Tailwind CSS, Zustand |
| Backend | Node.js 24, NestJS 11, TypeScript |
| Cơ sở dữ liệu và ORM | PostgreSQL 16, pgvector, Prisma 7 |
| Cập nhật thời gian thực | Redis 7 Pub/Sub và Socket.IO |
| Email và xác thực | Nodemailer qua Gmail SMTP, JWT và phân quyền theo vai trò |
| Chạy và kiểm tra | Docker Compose v2, GitHub Actions |

```text
backend/
  src/                  API, tài khoản, đơn hàng, thanh toán, tồn kho và chatbot
  prisma/
    schema.prisma       Mô hình dữ liệu
    migrations/         Lịch sử thay đổi cơ sở dữ liệu
    seed.ts             Tài khoản, kho, sản phẩm và kho tri thức mẫu
frontend/
  app/                  Trang cửa hàng, quản trị và nhân viên kho
  components/           Thành phần giao diện theo nghiệp vụ
  public/               Ảnh sản phẩm và tài nguyên tĩnh
scripts/
  admin-local.cjs       Khởi động backend và frontend từ thư mục gốc
docker-compose.yml      Cấu hình PostgreSQL, Redis, backend và frontend
.env.example            Mẫu biến môi trường
```

## 4. Khởi động bằng Docker Compose trên Windows

### Bước 1 — Chuẩn bị máy

Cài Git, Node.js 24 kèm npm và Docker Desktop có Docker Compose v2. Docker chạy PostgreSQL, Redis và hai ứng dụng. Node.js trên máy host chạy Prisma CLI để tạo dữ liệu lần đầu.

```powershell
git --version
node --version
docker compose version
```

### Bước 2 — Lấy mã nguồn

Chạy lệnh sau từ thư mục muốn lưu dự án. Nếu đã tải mã nguồn, mở PowerShell tại thư mục chứa `docker-compose.yml`.

```powershell
git clone --branch project https://github.com/MinhLe2508/Multi-Warehouse-E-Commerce-And-Inventory-Control-System.git
Set-Location Multi-Warehouse-E-Commerce-And-Inventory-Control-System
```

### Bước 3 — Tạo cấu hình cục bộ

Khối lệnh sau tạo `.env` từ mẫu nếu chưa có file. Mật khẩu PostgreSQL và các khóa JWT được sinh riêng trên máy. Giữ `.env` trên máy và dùng `.env.example` khi chia sẻ cấu hình.

```powershell
if (!(Test-Path -LiteralPath '.env')) {
  $config = Get-Content -LiteralPath '.env.example' -Raw -Encoding utf8
  foreach ($key in @('CHANGE_ME_DB', 'CHANGE_ME_JWT', 'CHANGE_ME_ACCESS', 'CHANGE_ME_REFRESH')) {
    $value = node -p "require('node:crypto').randomBytes(32).toString('hex')"
    $config = $config.Replace($key, $value)
  }
  Set-Content -LiteralPath '.env' -Value $config -Encoding utf8
}
```

### Bước 4 — Dựng cơ sở dữ liệu và nạp mẫu

Khởi động Docker Desktop rồi chạy các lệnh sau. Áp dụng migrations trước khi khởi động backend để `/health` kiểm tra được PostgreSQL và pgvector.

```powershell
docker compose up -d --wait postgres redis
Push-Location backend
npm.cmd ci
npx.cmd prisma migrate deploy
npx.cmd prisma generate
$env:ALLOW_DEMO_SEED = 'true'
npx.cmd prisma db seed
Remove-Item Env:ALLOW_DEMO_SEED
Pop-Location
```

### Bước 5 — Mở ứng dụng

```powershell
docker compose --profile full up -d --build --wait
docker compose --profile full ps
Invoke-RestMethod http://localhost:3001/health
```

Khi `/health` trả `status: ok`, mở [trang đăng nhập](http://localhost:3000/login). Lần đầu cần tải Docker image và dependencies nên bước build có thể lâu hơn.

Các tài khoản dưới đây dành cho database demo vừa nạp bằng seed.

| Vai trò | Tên đăng nhập | Mật khẩu mẫu |
| --- | --- | --- |
| Quản trị viên | `admin` | `admin` |
| Nhân viên kho | `staff` | `staff` |
| Khách hàng | `customer` | `customer` |

## 5. Gửi email xác thực bằng Gmail

Dùng Gmail của người gửi có bật xác minh hai bước và tạo App Password. Điền hai giá trị sau trong `.env`, rồi khởi động lại backend. `FRONTEND_ORIGIN` cần là địa chỉ web mà người nhận có thể mở.

```dotenv
GMAIL_USER=
GMAIL_APP_PASSWORD=
FRONTEND_ORIGIN=http://localhost:3000
```

Ứng dụng gửi liên kết để xác thực khách hàng, kích hoạt tài khoản nhân viên hoặc đặt lại mật khẩu. Có thể chỉnh thời hạn qua `EMAIL_VERIFICATION_TTL_SECONDS`, `STAFF_INVITATION_TTL_SECONDS` và `PASSWORD_RESET_TTL_SECONDS`. Các giá trị mặc định trong file mẫu lần lượt là 60, 60 và 900 giây.

Nếu chạy backend bằng Docker, áp dụng thay đổi cấu hình bằng lệnh sau. Với `npm run dev`, dừng và chạy lại launcher.

```powershell
docker compose --profile full up -d --force-recreate backend
```

## 6. Thực hành theo từng vai trò

### 6.1 Khách hàng

1. Đăng nhập `customer`, chọn sản phẩm còn hàng và thêm vào giỏ.
2. Nhập địa chỉ nhận, để hệ thống tự chọn kho hoặc chọn kho có hàng, rồi đặt đơn bằng COD.
3. Mở **Đơn hàng của tôi** để xem mã đơn, sản phẩm, tổng tiền và lịch sử trạng thái.
4. Thử hỏi chatbot về chính sách giao hàng hoặc trạng thái của đơn vừa đặt.

### 6.2 Quản trị viên

1. Đăng nhập `admin` và mở [dashboard quản trị](http://localhost:3000/admin/dashboard).
2. Tìm đơn vừa tạo trong **Đơn hàng** và xem các kho xuất. Vào **Nhân viên** để kiểm tra hoặc thay đổi kho được giao cho `staff`.
3. Mở **Tồn kho** và **Cảnh báo tồn kho**. Sau khi nhân viên nhập thêm hàng, xem số lượng khả dụng và nhật ký.
4. Mở **Thanh toán** để xem khoản chuyển đã ghi nhận hoặc **Kho tri thức RAG** để xem dữ liệu của chatbot.

### 6.3 Nhân viên kho

1. Đăng nhập `staff` và mở [cổng nhân viên](http://localhost:3000/staff/dashboard).
2. Chọn **Nhập kho**, chọn kho được giao và sản phẩm, nhập số lượng rồi xác nhận.
3. Kiểm tra số tồn mới và nhật ký. Mở **Đơn hàng** để xem đơn trong phạm vi được phép và cập nhật tác vụ giao hàng tương ứng.

## 7. Chạy ứng dụng bằng npm

Sau khi tạo `.env`, khởi động PostgreSQL và Redis rồi chạy migrations và seed như các bước 3–4. Nếu đã chạy cả stack Docker, dừng hai container ứng dụng bằng `docker compose --profile full stop frontend backend`. Chạy các lệnh từ thư mục gốc để mở backend và frontend bằng launcher.

```powershell
npm.cmd --prefix frontend ci
npm.cmd run dev
```

Mở địa chỉ ở dòng `[MultiMart] Mở .../login` trong terminal. Launcher chọn cổng cục bộ còn trống, đưa địa chỉ API vào frontend và đặt CORS theo địa chỉ web của phiên. Nếu cần giữ cổng backend để thử tích hợp, đặt `MWH_ADMIN_BACKEND_PORT` trong `.env` rồi khởi động lại launcher.

## 8. Lệnh kiểm tra mã nguồn

Sau khi cài dependencies và có `.env`, chạy từ thư mục gốc.

```powershell
Push-Location backend
npx.cmd prisma validate
npx.cmd prisma generate
npx.cmd eslint "src/**/*.ts"
npm.cmd run build
Pop-Location
npm.cmd --prefix frontend run lint
npm.cmd --prefix frontend run build
```

GitHub Actions chạy lint và build hai ứng dụng, áp dụng migrations trên PostgreSQL, dựng Docker Compose và kiểm tra frontend, `/health`, Redis cùng yêu cầu JWT trên tuyến quản trị. [Workflow CI](.github/workflows/ci.yml)

## 9. Tích hợp tùy chọn

### 9.1 VietQR và SePay

- Đặt `VIETQR_BANK`, `VIETQR_ACCOUNT_NUMBER` và `VIETQR_ACCOUNT_NAME` trong `.env` để hiện chuyển khoản VietQR tại checkout. Tài khoản hoặc nội dung chuyển khoản ảo dùng các biến tương ứng trong file mẫu.
- Để nhận xác nhận tự động, cấu hình webhook tiền vào từ SePay tới đường dẫn HTTPS `/payments/sepay/webhook` trên backend, dùng HMAC với cùng `SEPAY_WEBHOOK_SECRET` dài ít nhất 32 ký tự và giữ `SEPAY_STRICT_AUTH=1`. Có thể cấu hình thêm `SEPAY_API_TOKEN` và `SEPAY_BANK_ACCOUNT_ID` để đối soát định kỳ.
- Trên database cục bộ, có thể dùng `SEPAY_ALLOW_SIMULATE=1` với `npm run dev` để hiện nút **[DEV TEST] Giả lập SePay nhận tiền**. Giao dịch tạo bằng nút này được đánh dấu là giả lập.

### 9.2 Mô hình AI và embeddings

- Đặt `ANTHROPIC_API_KEY` hoặc `GEMINI_API_KEY` để dùng mô hình sinh câu trả lời. Tên mô hình được cấu hình qua `ANTHROPIC_MODEL` hoặc `GEMINI_MODEL`.
- Đặt `VOYAGE_API_KEY` để sinh embeddings. Có thể đồng bộ từ trang **Kho tri thức RAG** hoặc chạy lệnh sau tại thư mục gốc sau khi seed.

```powershell
npm.cmd --prefix backend run sync:kb
```

## 10. Xem log và dừng hệ thống

```powershell
docker compose --profile full ps
docker compose --profile full logs --tail 80 backend frontend
docker compose logs --tail 80 postgres redis
```

Dùng `docker compose --profile full down` để dừng stack Docker và giữ Docker volumes. Nếu chạy bằng npm, nhấn `Ctrl+C` trong terminal launcher rồi chạy `docker compose stop postgres redis` để dừng hai dịch vụ dữ liệu.

## 11. Khắc phục lỗi thường gặp

| Triệu chứng | Cách kiểm tra |
| --- | --- |
| Docker Compose báo lỗi kết nối engine | Mở Docker Desktop và kiểm tra bằng `docker compose version` cùng `docker info`. |
| `/health` trả `503` hoặc Prisma không kết nối được | Xem log PostgreSQL và Redis, kiểm tra `POSTGRES_PORT`, `DATABASE_URL`, `REDIS_PORT` và `REDIS_URL` trong `.env`. Chạy `npx prisma migrate status` trong `backend/` để xem trạng thái migrations. |
| Cổng mặc định đã được dùng | Đổi `POSTGRES_PORT` cùng `DATABASE_URL`, hoặc `REDIS_PORT` cùng `REDIS_URL`. Nếu đổi cổng web/API Docker, cập nhật cả `FRONTEND_ORIGIN` và `NEXT_PUBLIC_API_URL` tương ứng rồi build lại frontend. |
| Đăng nhập mẫu thất bại | Xác nhận đã seed đúng database. Nếu đang dùng database cũ, dùng mật khẩu đã cấu hình cho tài khoản đó. |
| Không nhận email | Kiểm tra `GMAIL_USER`, Google App Password, thời hạn liên kết và log backend. |
| Checkout chưa hiện VietQR | Kiểm tra mã ngân hàng, số tài khoản, tên chủ tài khoản và khởi động lại backend. Demo COD dùng được với cấu hình mặc định. |
| API trả `401` hoặc `403` | `401` là yêu cầu cần phiên hợp lệ. Với `403`, kiểm tra vai trò, kho được giao và yêu cầu đổi mật khẩu lần đầu. |

## 12. Tài liệu và mã nguồn liên quan

- [Cấu hình dịch vụ và cổng mặc định](docker-compose.yml) · [Mẫu biến môi trường](.env.example)
- [Mô hình dữ liệu Prisma](backend/prisma/schema.prisma) · [Lịch sử migrations](backend/prisma/migrations) · [Dữ liệu mẫu](backend/prisma/seed.ts)
- [Xử lý đơn hàng](backend/src/orders) · [Giữ chỗ tồn kho](backend/src/stock-reservation) · [Đối soát thanh toán](backend/src/payments)
- [Chatbot và kho tri thức](backend/src/chatbot) · [Workflow kiểm tra tự động](.github/workflows/ci.yml)
