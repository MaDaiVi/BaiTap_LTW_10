# LTW_BT_10 – Spring Boot Web Application with JWT Authentication

## 1. Công nghệ sử dụng

| Công nghệ | Vai trò |
|---|---|
| Java 21 | Ngôn ngữ lập trình |
| Spring Boot | Xây dựng Backend |
| Spring Security | Xác thực và phân quyền |
| Nimbus JOSE + JWT | Tạo và xác thực JWT |
| Spring Data JPA | Tương tác với Database |
| Hibernate | ORM và quản lý bảng |
| Microsoft SQL Server | Lưu trữ dữ liệu |
| Thymeleaf | Xây dựng giao diện Web |
| Maven | Quản lý dependencies |
| PowerShell / cURL | Kiểm thử API |

## 2. Các chức năng chính

### 2.1. Xác thực và phân quyền

- Đăng nhập bằng Username hoặc Email.
- Xác thực người dùng bằng Access Token.
- Phân quyền theo Role: ADMIN và USER.
- Kiểm tra trạng thái tài khoản trước khi xác thực.
- Bảo vệ các API bằng JWT Authentication Filter.

### 2.2. Access Token

- Sử dụng thuật toán HS256.
- Thời hạn: 15 phút.
- Chứa thông tin người dùng và quyền truy cập.
- Được gửi trong HTTP Authorization Header theo định dạng Bearer Token.

### 2.3. Refresh Token

- Sử dụng chuỗi ngẫu nhiên thay vì JWT.
- Thời hạn: 7 ngày.
- Lưu SHA-256 Hash của Refresh Token trong SQL Server.
- Hỗ trợ Refresh Token Rotation: mỗi lần làm mới sẽ thu hồi Token cũ và cấp Token mới.
- Hỗ trợ thu hồi Token khi đăng xuất.

### 2.4. Quản lý phiên đăng nhập

- Xem danh sách các phiên đăng nhập còn hiệu lực.
- Đăng xuất khỏi một phiên.
- Đăng xuất khỏi tất cả các phiên.
- Tự động dọn dẹp Refresh Token hết hạn theo lịch.

### 2.5. Duy trì cơ chế Session truyền thống

Dự án sử dụng hai cơ chế xác thực độc lập:

- Session + Form Login: phục vụ các trang giao diện Web.
- JWT Authentication: phục vụ các API thuộc `/api/**`.

Việc tích hợp JWT không thay thế cơ chế đăng nhập Session hiện có.

## 3. Cấu trúc các thành phần JWT

Các thành phần chính được tổ chức trong package `vn.iotstar`:

| Package | Thành phần | Chức năng |
|---|---|---|
| configs | SecurityConfig | Cấu hình các Security Filter Chain |
| configs | JacksonConfig | Cấu hình ObjectMapper |
| controller | JwtAuthController | Xử lý API xác thực |
| controller | UserApiController | API người dùng |
| controller | JwtApiExceptionHandler | Xử lý lỗi API |
| dto | Các DTO | Đối tượng trao đổi dữ liệu |
| entity | RefreshToken | Entity quản lý Refresh Token |
| repository | RefreshTokenRepository | Truy vấn Refresh Token |
| security | JwtAuthenticationFilter | Xác thực JWT |
| security | JwtAuthenticationEntryPoint | Xử lý lỗi 401 |
| security | JwtAccessDeniedHandler | Xử lý lỗi 403 |
| services | JwtService | Tạo và xác thực JWT |
| services | JwtAuthService | Xử lý đăng nhập, refresh và logout |
| services | TokenCleanupService | Dọn dẹp Token hết hạn |

## 4. Cấu hình Database

Database sử dụng Microsoft SQL Server.

Tên database: `webst4`

Bảng `refresh_tokens` được Hibernate tự động tạo thông qua Entity `RefreshToken` khi ứng dụng khởi động, nếu cấu hình DDL phù hợp.

Các trường dữ liệu chính:

| Cột | Mô tả |
|---|---|
| id | ID phiên đăng nhập |
| token_hash | SHA-256 Hash của Refresh Token |
| user_id | ID người dùng |
| expiry_date | Thời điểm hết hạn |
| revoked | Trạng thái thu hồi |
| created_at | Thời điểm tạo |

Refresh Token gốc không được lưu trực tiếp trong Database.

## 7. Cấu hình môi trường

Trong `application.properties`:

```properties
security.jwt.issuer=iotstar-shop
security.jwt.expiration-time=900000
security.jwt.secret=${JWT_SECRET}
security.jwt.refresh-expiration-time=604800000
```

Cần cấu hình biến môi trường `JWT_SECRET` trước khi chạy ứng dụng.

Ví dụ tạo Secret ngẫu nhiên bằng PowerShell:

```powershell
$bytes = New-Object byte[] 32
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$rng.GetBytes($bytes)
$env:JWT_SECRET = [Convert]::ToBase64String($bytes)
$rng.Dispose()
```

Không chia sẻ hoặc commit JWT Secret lên GitHub.

## 8. Hướng dẫn chạy dự án

### Bước 1: Clone Repository

```bash
git clone https://github.com/MaDaiVi/BaiTap_LTW_10.git
```

### Bước 2: Mở dự án

Mở project bằng Spring Tool Suite, IntelliJ IDEA hoặc IDE hỗ trợ Maven.

### Bước 3: Cấu hình Database

Cấu hình thông tin kết nối SQL Server trong `application.properties` phù hợp với môi trường của bạn.

Đảm bảo database `webst4` đã tồn tại.

### Bước 4: Cấu hình JWT Secret

Thiết lập biến môi trường `JWT_SECRET` theo hướng dẫn ở mục 6.

### Bước 5: Chạy ứng dụng

```bash
mvn spring-boot:run
```

Ứng dụng mặc định chạy tại:

```text
http://localhost:8088
```

Trang đăng nhập:

```text
http://localhost:8088/login
```

## 9. API Authentication

Base URL:

```text
http://localhost:8088
```

| Method | Endpoint | Chức năng |
|---|---|---|
| POST | `/api/auth/login` | Đăng nhập |
| POST | `/api/auth/refresh` | Làm mới Token |
| POST | `/api/auth/logout` | Đăng xuất một phiên |
| POST | `/api/auth/logout-all` | Đăng xuất tất cả phiên |
| GET | `/api/auth/sessions` | Xem các phiên đăng nhập |

### API User

| Method | Endpoint | Quyền truy cập |
|---|---|---|
| GET | `/api/users/me` | ADMIN, USER |
| GET | `/api/users` | ADMIN |

### Ví dụ đăng nhập

Request:

```json
{
    "usernameOrEmail": "admin@example.com",
    "password": "your-password"
}
```

Response minh họa:

```json
{
    "tokenType": "Bearer",
    "accessToken": "<access-token>",
    "refreshToken": "<refresh-token>",
    "expiresIn": 900
}
```

Khi gọi API cần xác thực, sử dụng Header:

```http
Authorization: Bearer <access-token>
```

## 10. Tài khoản Demo

Tài khoản ADMIN được sử dụng để trình diễn các chức năng quản trị.

| Thông tin | Giá trị |
|---|---|
| Email | daivi7993@gmail.com |
| Username | user1 |
| Password | 123456789 |
| Role | ADMIN |

Tài khoản USER phục vụ kiểm thử phân quyền:

| Thông tin | Giá trị |
|---|---|
| Email | user01@gmail.com |
| Username | user01 |
| Password | 123456 |
| Role | USER |

**Lưu ý:** Chỉ sử dụng tài khoản demo trên dữ liệu thử nghiệm. Không công khai mật khẩu thật trong repository.

## 11. Luồng hoạt động JWT

1. Người dùng gửi Username/Email và Password đến API Login.
2. Spring Security xác thực thông tin đăng nhập.
3. JwtAuthService tạo Access Token và Refresh Token.
4. Refresh Token được băm SHA-256 và lưu vào SQL Server.
5. Client sử dụng Access Token để truy cập các API được bảo vệ.
6. Khi Access Token hết hạn, Client gửi Refresh Token để xin cặp Token mới.
7. Hệ thống thu hồi Refresh Token cũ và lưu Hash của Refresh Token mới.
8. Khi Logout, Refresh Token tương ứng bị thu hồi.

**Repository:** https://github.com/MaDaiVi/BaiTap_LTW_10

**Project:** LTW_BT_09 – Spring Boot Web Application with JWT Authentication
