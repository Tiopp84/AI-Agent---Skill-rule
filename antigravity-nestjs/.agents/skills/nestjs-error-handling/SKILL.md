---
name: nestjs-error-handling
description: Sử dụng skill này khi xử lý exception, tạo custom error, viết Exception Filter, hoặc cấu hình logging. Kích hoạt khi user nói "exception", "error handling", "throw lỗi", "filter", "logging", "log", "try catch".
---

# NestJS Error Handling & Logging

## Exception

- Tạo custom exception kế thừa `HttpException` cho từng loại lỗi domain, ví dụ:
  `BusinessException`, `UserNotFoundException`, `DuplicateEmailException`.
- Không throw `Error` thô trong service — luôn throw exception có status code + message rõ ràng.
- Định nghĩa `errorCode` dạng enum/constant (VD: `USER_NOT_FOUND`, `EMAIL_ALREADY_EXISTS`) để
  client/FE xử lý theo mã lỗi thay vì parse message.

## Global Exception Filter

- Bắt buộc có filter thống nhất format lỗi trả về:
  ```json
  {
    "statusCode": 400,
    "message": "Validation failed",
    "errorCode": "USER_INVALID_EMAIL",
    "timestamp": "2026-07-01T10:00:00.000Z",
    "path": "/api/v1/users"
  }
  ```
- Production: không trả stack trace hoặc chi tiết lỗi nội bộ ra response.
- Log đầy đủ lỗi (stack trace, context, requestId) ở server dù response client tối giản.

## Logging

- Dùng logger có cấu trúc (`pino`/`winston`), output JSON để dễ ingest ELK/Datadog/CloudWatch.
- Log tối thiểu: method, path, status code, response time, userId (nếu có), correlation/request ID.
- Dùng Interceptor log request/response tự động — không log thủ công rải rác trong từng service.
- Không log dữ liệu nhạy cảm: password, token, thông tin thẻ, PII không cần thiết.
- Log level: `error`, `warn`, `info`, `debug` — production mặc định `info` trở lên.

## Checklist khi thêm exception mới

- [ ] Có status code HTTP đúng chuẩn (400/401/403/404/409/422...)?
- [ ] Có errorCode riêng, không trùng lặp?
- [ ] Message rõ ràng, không lộ chi tiết nội bộ (query, stack, tên bảng DB)?
- [ ] Đã được Global Exception Filter xử lý đúng format chưa?
