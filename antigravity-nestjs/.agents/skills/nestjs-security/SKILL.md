---
name: nestjs-security
description: Sử dụng skill này khi làm việc liên quan đến authentication, authorization, JWT, password/hash, rate limiting, CORS, helmet, validate/sanitize input, hoặc bất kỳ thay đổi nào có thể ảnh hưởng bảo mật API. Kích hoạt khi user nói "auth", "login", "JWT", "bảo mật", "security", "rate limit", "guard", "permission", "role".
---

# NestJS Security

## Bắt buộc áp dụng

- Bật `helmet()` để set security headers.
- CORS: whitelist domain cụ thể, không dùng `origin: '*'` ở production.
- Rate limiting bằng `@nestjs/throttler` cho endpoint nhạy cảm (login, forgot-password, OTP, register).
- Validate & sanitize toàn bộ input qua DTO + class-validator (chống injection, XSS).
- Global ValidationPipe:
  ```ts
  app.useGlobalPipes(new ValidationPipe({
    whitelist: true,
    forbidNonWhitelisted: true,
    transform: true,
  }));
  ```

## Authentication / Authorization

- JWT access token thời gian sống ngắn (ví dụ 15m); refresh token lưu an toàn (httpOnly cookie hoặc
  hashed trong DB), có cơ chế revoke.
- Password: hash bằng `bcrypt` hoặc `argon2`, không bao giờ lưu plaintext.
- Tách rõ Authentication (xác thực danh tính, ví dụ `JwtAuthGuard`) và Authorization
  (phân quyền, ví dụ `RolesGuard`/`PermissionsGuard`) — không gộp logic vào một guard.
- Không đưa logic kiểm tra quyền vào Controller/Service — dùng Guard + Decorator (`@Roles(...)`).

## Response an toàn

- Không bao giờ trả `password`, `refreshTokenHash`, hoặc field nhạy cảm khác ra API — dùng
  response DTO với `class-transformer` (`@Exclude()`) + `ClassSerializerInterceptor`.
- Không để lộ stack trace/chi tiết lỗi nội bộ ra response ở production.

## Kiểm tra khi review code liên quan security

- [ ] Endpoint nhạy cảm có rate limit chưa?
- [ ] Input đã validate/sanitize đầy đủ chưa?
- [ ] Có leak field nhạy cảm trong response không?
- [ ] Secret/API key có bị hardcode không?
- [ ] Guard phân quyền đã áp đúng route chưa?
