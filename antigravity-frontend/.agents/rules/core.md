# Core Rules – Frontend React + TypeScript (luôn áp dụng)

Nguyên tắc bắt buộc cho mọi thay đổi code frontend. Chi tiết đầy đủ nằm trong `.agents/skills/`.

1. Kiến trúc theo feature/domain (`src/features/<feature>/`), không gom code theo loại file toàn cục
   (tránh 1 thư mục `components/` chứa hết mọi component không liên quan nhau).
2. TypeScript strict mode bắt buộc; không dùng `any`. Type/interface request-response phải khớp
   chính xác với DTO của backend NestJS (cùng tên field, cùng kiểu dữ liệu, cùng optional/required).
3. Component không tự gọi `fetch`/`axios` trực tiếp — luôn qua tầng API service riêng
   (`src/services/` hoặc `src/features/<feature>/api/`).
4. Không hardcode API URL, key, secret trong code — dùng biến môi trường (`import.meta.env` /
   `.env`).
5. Xử lý lỗi API phải đọc đúng format lỗi chuẩn từ backend (`statusCode`, `message`, `errorCode`,
   `timestamp`, `path`) — không tự chế format lỗi khác.
6. Mọi form nhập liệu phải có validate phía client bằng schema (Zod/Yup), đồng bộ rule với
   class-validator phía backend (VD: backend yêu cầu email hợp lệ, độ dài tối thiểu... thì FE
   validate y hệt để tránh round-trip lỗi 400 không cần thiết).
7. Logic nghiệp vụ/side-effect phức tạp tách khỏi component UI — đưa vào custom hook hoặc service,
   component chỉ lo render + gọi hook.
8. Trước khi thực hiện task liên quan tới: kiến trúc feature mới, gọi API, quản lý state, form,
   testing, styling, performance, hoặc build/deploy — kiểm tra Skill tương ứng trong
   `.agents/skills/` và áp dụng.
9. CẤM dùng mock/dummy/hardcoded data khi tạo hoặc sửa component hiển thị dữ liệu nghiệp vụ
   (danh sách, chi tiết, form submit...) — trừ khi user nói rõ "dùng data giả"/"mock tạm". Mặc
   định LUÔN kết nối API thật qua tầng service (xem skill `react-api-integration`), kể cả khi task
   chỉ được mô tả là "tạo giao diện", "dựng UI". Nếu API backend chưa sẵn sàng/chưa rõ endpoint,
   phải hỏi lại thay vì tự bịa data để hiển thị.
10. Khi tạo component mới có hiển thị/thao tác dữ liệu, luôn tự kiểm tra và áp dụng đồng thời cả
    `react-architecture` + `react-api-integration`, không chỉ dừng ở phần UI.

Nếu yêu cầu của user mâu thuẫn với các rule trên, hỏi lại trước khi code thay vì tự ý bỏ qua.
