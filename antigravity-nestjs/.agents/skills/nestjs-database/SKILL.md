---
name: nestjs-database
description: Sử dụng skill này khi làm việc với database, ORM (Prisma/TypeORM/Mongoose), viết migration, seed data, tối ưu query, transaction, hoặc caching với Redis. Kích hoạt khi user nói "database", "migration", "prisma", "typeorm", "query", "transaction", "cache", "redis", "N+1".
---

# NestJS Database, Migration & Caching

## Data access

- Interface hóa repository (`IUserRepository`) — service phụ thuộc abstraction, không phụ thuộc
  trực tiếp Prisma/TypeORM/Mongoose.
- Toàn bộ query phức tạp (raw query, aggregation) đặt trong repository, không rải rác trong service.
- Tránh N+1 query: dùng `include`/`join`/`relations` hợp lý; review kỹ khi loop gọi DB.
- Dùng `select`/`projection` chỉ lấy field cần thiết, tránh over-fetching.
- Bọc các thao tác ghi liên quan nhiều bảng trong transaction, đặt logic transaction ở tầng
  service/application.

## Migration

- Dùng migration tool chính thức (Prisma Migrate / TypeORM migration).
- **Không** dùng `synchronize: true` ở production.
- Migration phải có mô tả rõ ràng, review kỹ, kèm rollback script khi cần.
- Index hóa các trường thường xuyên query/filter/sort.

## Seed data

- Seed tách riêng theo môi trường (dev/staging) — không seed data giả vào production.

## Caching (Redis)

- Cache dữ liệu đọc nhiều, ít đổi; đặt TTL hợp lý, có chiến lược invalidate rõ ràng khi data thay đổi.
- Dùng Interceptor chuẩn hóa cache thay vì cache thủ công rải rác trong service.
- Tác vụ nặng/async (gửi email, xử lý file, notification) đưa qua queue (BullMQ/RabbitMQ),
  không chạy đồng bộ chặn request.

## Pagination

- Mọi API trả list bắt buộc có pagination (limit/offset hoặc cursor), không trả toàn bộ
  dữ liệu không giới hạn.
