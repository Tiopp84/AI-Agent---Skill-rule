---
name: react-forms-validation
description: Sử dụng skill này khi tạo form, xử lý input người dùng, validate dữ liệu client-side, hoặc đồng bộ rule validate với DTO backend. Kích hoạt khi user nói "form", "validate", "react-hook-form", "zod", "yup", "input error".
---

# React Forms & Validation (đồng bộ với DTO backend)

## Nguyên tắc

- Dùng `react-hook-form` + `zod` (qua `@hookform/resolvers/zod`) cho mọi form có từ 2 field trở lên.
- Schema validate Zod phải phản ánh **chính xác** rule validate của DTO backend (class-validator)
  để tránh trường hợp FE cho pass nhưng BE trả lỗi 400, hoặc ngược lại.

## Đối chiếu rule Zod ↔ class-validator

| Backend (class-validator) | Frontend (Zod) |
|---|---|
| `@IsEmail()` | `z.string().email()` |
| `@IsString() @Length(6, 32)` | `z.string().min(6).max(32)` |
| `@IsOptional()` | `.optional()` |
| `@IsEnum(OrderStatus)` | `z.nativeEnum(OrderStatus)` |
| `@Min(0)` | `z.number().min(0)` |
| `@IsNotEmpty()` | `.min(1, 'Trường bắt buộc')` |

- Khi backend đổi rule validate DTO, phải cập nhật schema Zod tương ứng ở FE trong cùng lần thay
  đổi — coi đây là một cặp thay đổi bắt buộc đi cùng nhau.

## Mẫu form

```ts
// order.schema.ts
import { z } from 'zod';

export const createOrderSchema = z.object({
  productId: z.string().min(1, 'Vui lòng chọn sản phẩm'),
  quantity: z.number().min(1, 'Số lượng tối thiểu là 1'),
  note: z.string().max(255).optional(),
});

export type CreateOrderFormValues = z.infer<typeof createOrderSchema>;
```

```tsx
// OrderForm.tsx
const form = useForm<CreateOrderFormValues>({
  resolver: zodResolver(createOrderSchema),
  defaultValues: { quantity: 1 },
});
```

## Xử lý lỗi từ server trong form

- Khi submit thất bại do lỗi 400/422 từ backend (validate phía server bắt được điều FE không có,
  ví dụ trùng email), map `errorCode`/field lỗi trả về vào đúng field tương ứng bằng
  `form.setError('email', { message: ... })`, không chỉ hiện toast chung chung.
- Luôn có trạng thái `isSubmitting` disable nút submit khi đang gọi API, tránh submit trùng lặp.

## Checklist khi tạo form mới

- [ ] Có schema Zod riêng, khớp rule backend chưa?
- [ ] Dùng `react-hook-form`, không tự quản lý state từng input bằng `useState` rời rạc?
- [ ] Có xử lý lỗi trả về từ server, map đúng vào field liên quan?
- [ ] Có disable submit khi đang loading, tránh double-submit?
