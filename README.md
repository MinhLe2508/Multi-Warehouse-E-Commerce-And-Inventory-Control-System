# MultiMart

MultiMart là hệ thống thương mại điện tử và quản lý tồn kho đa kho. Khách hàng mua hàng và theo dõi đơn. Nhân viên nhập kho và xử lý đơn trong phạm vi kho được giao. Quản trị viên quản lý danh mục, sản phẩm, tồn kho, đơn hàng và tài khoản.

Frontend dùng Next.js và TypeScript. Backend dùng NestJS và Prisma. PostgreSQL lưu dữ liệu giao dịch và kho tri thức `pgvector`. Redis Pub/Sub và Socket.IO chuyển sự kiện tồn kho đến giao diện.

## Chạy trên Windows

Cài Node.js 24, npm và Docker Desktop có Docker Compose v2. Bật Docker Desktop, mở PowerShell tại thư mục chứa `docker-compose.yml` và chạy từng khối lệnh.

Tạo `.env` cho lần chạy đầu tiên. Mật khẩu PostgreSQL và khóa JWT được sinh trên máy đang chạy.

```powershell
if (!(Test-Path -LiteralPath '.env')) {
  $config = Get-Content -LiteralPath '.env.example' -Raw
  foreach ($key in @('CHANGE_ME_DB', 'CHANGE_ME_JWT', 'CHANGE_ME_ACCESS', 'CHANGE_ME_REFRESH')) {
    $value = node -p "require('node:crypto').randomBytes(32).toString('hex')"
    $config = $config.Replace($key, $value)
  }
  Set-Content -LiteralPath '.env' -Value $config -Encoding utf8
}
```

Khởi động PostgreSQL và Redis, áp dụng migrations rồi nạp dữ liệu mẫu cho database cục bộ.

```powershell
docker compose up -d --wait postgres redis
Push-Location backend
npm ci
npx prisma migrate deploy
npx prisma generate
$env:ALLOW_DEMO_SEED = 'true'
npx prisma db seed
Remove-Item Env:ALLOW_DEMO_SEED
Pop-Location
```

Cài frontend và chạy cả hai ứng dụng. Mở địa chỉ ở dòng `[MultiMart] Mở .../login` khi Next.js đã sẵn sàng.

```powershell
npm --prefix frontend ci
npm run dev
```

Nhấn `Ctrl+C` để dừng ứng dụng. Chạy `docker compose stop postgres redis` để dừng PostgreSQL và Redis. Dữ liệu mẫu được lưu trong Docker volumes.

Nếu cổng PostgreSQL hoặc Redis đã được dùng, đổi `POSTGRES_PORT` cùng `DATABASE_URL`, hoặc `REDIS_PORT` cùng `REDIS_URL` trong `.env`, rồi khởi động lại các dịch vụ.

## Tài khoản và luồng demo

Các tài khoản dưới đây do lệnh seed tạo cho môi trường cục bộ.

| Vai trò | Tên đăng nhập | Mật khẩu |
| --- | --- | --- |
| Quản trị viên | `admin` | `admin` |
| Nhân viên kho | `staff` | `staff` |
| Khách hàng | `customer` | `customer` |

1. Đăng nhập `customer`, chọn sản phẩm còn hàng và đặt đơn bằng COD.
2. Đăng nhập `admin` để xem đơn, tồn kho và phân công kho cho nhân viên.
3. Đăng nhập `staff` để xem và nhập hàng ở kho được giao. Dùng dashboard admin để quan sát thay đổi tồn kho.

COD và chatbot dùng dữ liệu kho tri thức mẫu có thể trình diễn với cấu hình cục bộ ở trên. Gửi email, thanh toán VietQR/SePay và các dịch vụ AI bên ngoài dùng cấu hình tương ứng trong `.env.example`.

## Cấu trúc mã nguồn

- `frontend/` chứa cửa hàng, cổng quản trị và cổng nhân viên.
- `backend/src/` chứa API, phân quyền, xử lý đơn hàng, tồn kho và chatbot.
- `backend/prisma/` chứa schema, lịch sử migrations và dữ liệu mẫu.
- `scripts/admin-local.cjs` khởi động ứng dụng từ thư mục gốc.
- `docker-compose.yml` định nghĩa PostgreSQL, Redis và cấu hình Docker cho hai ứng dụng.
