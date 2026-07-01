# Core Rules – NestJS Backend (luôn áp dụng)

Đây là nguyên tắc bắt buộc, áp dụng cho MỌI thay đổi code trong project này.
Chi tiết đầy đủ theo từng chủ đề nằm trong `.agents/skills/` — agent tự nạp khi cần.

1. Kiến trúc modular theo domain (`src/modules/<feature>/`), không gom code theo layer toàn cục.
2. Controller không chứa business logic — chỉ nhận request, validate qua DTO, gọi service.
3. Không dùng `any`; bật TypeScript strict mode.
4. Không hardcode secret/API key/connection string trong code.
5. Mọi API input phải có DTO + class-validator; response nhạy cảm phải ẩn field qua class-transformer.
6. Lỗi nghiệp vụ dùng custom exception, không throw `Error` thô; có Global Exception Filter.
7. Business logic chính phải có unit test đi kèm khi tạo/sửa.
8. Trước khi thực hiện task liên quan tới: kiến trúc module mới, bảo mật, testing, database/migration,
   thiết kế API, hoặc CI/CD — hãy xem có Skill tương ứng trong `.agents/skills/` phù hợp không và áp dụng.

Nếu yêu cầu của user mâu thuẫn với các rule trên, hỏi lại trước khi code thay vì tự ý bỏ qua.
