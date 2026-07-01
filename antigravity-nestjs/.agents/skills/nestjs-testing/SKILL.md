---
name: nestjs-testing
description: Sử dụng skill này khi viết, sửa hoặc review unit test, integration test, e2e test cho NestJS, hoặc khi user yêu cầu "viết test", "test coverage", "mock", "jest", "supertest". Kích hoạt cho mọi task tạo/sửa file .spec.ts hoặc .e2e-spec.ts.
---

# NestJS Testing

## Phân loại test

- **Unit test**: cho service/use case, mock repository/dependency qua interface. Đặt cạnh file gốc
  dạng `user.service.spec.ts`.
- **Integration test**: test module với DB thật (test container) hoặc in-memory DB.
- **E2E test**: test toàn bộ flow qua HTTP dùng `supertest` + `@nestjs/testing`, đặt trong `test/`.

## Quy tắc bắt buộc

- Business logic chính (service, use case) phải có unit test khi tạo mới hoặc sửa đổi.
- Test phải độc lập: không phụ thuộc thứ tự chạy, không phụ thuộc dữ liệu thật của môi trường khác.
- Mock dependency qua interface (repository pattern), không mock trực tiếp implementation ORM.
- Coverage business logic tối thiểu 70-80% (thống nhất theo ngưỡng team).
- Đặt tên test rõ ràng theo pattern: `should <expected behavior> when <condition>`.

## Mẫu unit test service

```ts
describe('UserService', () => {
  let service: UserService;
  let repository: jest.Mocked<IUserRepository>;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [
        UserService,
        { provide: USER_REPOSITORY, useValue: createMockRepository() },
      ],
    }).compile();

    service = module.get(UserService);
    repository = module.get(USER_REPOSITORY);
  });

  it('should throw NotFoundException when user does not exist', async () => {
    repository.findOne.mockResolvedValue(null);
    await expect(service.findOne('id')).rejects.toThrow(NotFoundException);
  });
});
```

## E2E test

- Dùng `@nestjs/testing` tạo app instance thật, gọi qua `supertest`.
- Test happy path + các case lỗi chính (400, 401, 403, 404, 409).
- Reset/seed DB test trước mỗi suite, không phụ thuộc data còn lại từ lần chạy trước.

## CI

- Test bắt buộc chạy trong CI trước khi merge; fail build nếu test fail hoặc coverage dưới ngưỡng.
