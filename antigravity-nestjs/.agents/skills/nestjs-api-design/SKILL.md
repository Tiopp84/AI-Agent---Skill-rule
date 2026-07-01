---
name: nestjs-api-design
description: Sử dụng skill này khi thiết kế endpoint mới, chọn HTTP method/status code, viết Swagger doc, versioning API, hoặc chuẩn hóa response format. Kích hoạt khi user nói "API", "endpoint", "REST", "swagger", "versioning", "response format".
---

# NestJS API Design

## REST chuẩn

- Route là danh từ số nhiều: `GET /users`, `GET /users/:id`, `POST /users`, `PATCH /users/:id`,
  `DELETE /users/:id`.
- HTTP status code đúng ngữ nghĩa: `200` (OK), `201` (Created), `204` (No Content),
  `400` (Bad Request), `401` (Unauthorized), `403` (Forbidden), `404` (Not Found),
  `409` (Conflict), `422` (Unprocessable Entity), `500` (Internal Server Error).

## Versioning

- Version hóa API ngay từ đầu: `/api/v1/...` (dùng `VersioningType.URI` của NestJS).

## DTO & Response

- Request luôn qua DTO có validate (`class-validator`); không nhận `any`/object thô.
- Response luôn qua Response DTO — không trả entity ORM trực tiếp ra ngoài.
- Response format thống nhất toàn hệ thống, áp dụng qua Interceptor chung, không tự format tay
  từng controller.
- Idempotency key cho API tạo tài nguyên quan trọng (payment, order) khi cần.

## Swagger/OpenAPI

- Mọi endpoint có đầy đủ `@ApiTags`, `@ApiOperation`, `@ApiResponse`.
- Doc tự động sync với code qua decorator, không viết doc tay tách rời code.

## Checklist khi thêm endpoint mới

- [ ] Đúng HTTP method & status code?
- [ ] Có DTO validate input?
- [ ] Có Response DTO, không leak field nhạy cảm?
- [ ] Có version prefix `/api/v1`?
- [ ] Có Swagger annotation đầy đủ?
- [ ] List endpoint có pagination?
