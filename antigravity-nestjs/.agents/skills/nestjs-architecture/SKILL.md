---
name: nestjs-architecture
description: Sử dụng skill này khi tạo module mới, thêm feature mới, tổ chức lại thư mục, tạo Controller/Service/Repository/DTO, hoặc khi cần quyết định code nên đặt ở đâu trong dự án NestJS. Kích hoạt khi user nói "tạo module", "thêm feature", "cấu trúc thư mục", "controller", "service", "repository", "DTO".
---

# NestJS Architecture & Module Structure

## Nguyên tắc kiến trúc

- Modular theo domain/feature, không theo layer.
- Mỗi module là bounded context: tự chứa DTO, entity, service, controller, interface, test riêng.
- Dependency Injection triệt để, không `new` trực tiếp service/repository trong code nghiệp vụ.
- Tách 3 tầng: Presentation (Controller, DTO, Guard, Pipe) → Application/Domain (Service, UseCase)
  → Infrastructure (Repository, ORM, external API, cache, queue).
- Service phụ thuộc abstraction (interface repository), không phụ thuộc trực tiếp Prisma/TypeORM.

## Cấu trúc thư mục chuẩn

```
src/
├── main.ts
├── app.module.ts
├── config/
├── common/          # stateless: decorators, filters, guards, interceptors, pipes
├── shared/           # có state/provider: database, cache, logger, queue
├── modules/
│   └── user/
│       ├── dto/
│       ├── entities/
│       ├── interfaces/
│       ├── user.controller.ts
│       ├── user.service.ts
│       ├── user.repository.ts
│       ├── user.module.ts
│       └── __tests__/
└── database/
    ├── migrations/
    └── seeds/
```

## Quy tắc khi tạo module mới

1. Tạo đủ: `dto/`, `entities/` (hoặc schema), `<name>.controller.ts`, `<name>.service.ts`,
   `<name>.repository.ts`, `<name>.module.ts`.
2. Controller: chỉ nhận request → validate → gọi service → trả response.
3. Service: method bắt đầu bằng động từ (`create`, `findOne`, `findAll`, `update`, `remove`);
   không nhận `Request`/`Response` trực tiếp; nếu logic phức tạp, tách UseCase riêng.
4. Repository: chứa toàn bộ query phức tạp; interface hóa (`IUserRepository`) để dễ test/swap infra.
5. Không import chéo trực tiếp giữa 2 module cùng cấp — khai báo qua `imports`/`exports` trong module.
6. Nếu module lớn (>10 file), thêm `index.ts` (barrel file) export public API.
7. Fat service (>300-400 dòng) → tách nhỏ theo sub-domain.

## Naming convention

| Đối tượng | Convention | Ví dụ |
|---|---|---|
| File | kebab-case + suffix loại | `create-user.dto.ts` |
| Class | PascalCase | `UserService` |
| Module | `<Feature>Module` | `UserModule` |
| DTO | `<Action><Entity>Dto` | `CreateOrderDto` |
| Enum | PascalCase, giá trị UPPER_SNAKE_CASE | `enum OrderStatus { PENDING = 'PENDING' }` |
| Route | danh từ số nhiều, REST chuẩn | `GET /users/:id` |
