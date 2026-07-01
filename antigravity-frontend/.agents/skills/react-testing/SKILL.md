---
name: react-testing
description: Sử dụng skill này khi viết, sửa, hoặc review unit test, component test cho React. Kích hoạt khi user nói "viết test", "test component", "jest", "testing library", "vitest", "coverage".
---

# React Testing

## Công cụ chuẩn

- **Vitest** (hoặc Jest) + **React Testing Library (RTL)** cho unit/component test.
- **MSW (Mock Service Worker)** để mock API call trong test — không mock trực tiếp `axios`/`fetch`
  bằng tay rải rác.

## Nguyên tắc

- Test hành vi người dùng thấy được (render ra gì, click vào đâu, hiện lỗi gì) — không test chi
  tiết implementation nội bộ (không assert state/props nội bộ component).
- Query element theo cách người dùng thật sự tương tác: ưu tiên `getByRole`, `getByLabelText`,
  hạn chế `getByTestId` (chỉ dùng khi không còn cách nào khác).
- Mỗi feature có `__tests__/` riêng, đặt tên `<Component>.test.tsx`.
- Custom hook có logic phức tạp (gọi API, side-effect) nên có test riêng dùng
  `renderHook` từ `@testing-library/react`.

## Mẫu test component

```tsx
// OrderForm.test.tsx
import { render, screen, userEvent } from '@testing-library/react';
import { OrderForm } from './OrderForm';

describe('OrderForm', () => {
  it('shows validation error when quantity is empty', async () => {
    render(<OrderForm onSubmit={vi.fn()} />);
    await userEvent.click(screen.getByRole('button', { name: /submit/i }));
    expect(await screen.findByText(/số lượng tối thiểu/i)).toBeInTheDocument();
  });
});
```

## Mock API bằng MSW

```ts
// mocks/handlers.ts
export const handlers = [
  http.get('/api/v1/orders', () => HttpResponse.json({ data: mockOrders })),
  http.post('/api/v1/orders', () =>
    HttpResponse.json({ statusCode: 400, errorCode: 'INVALID_QUANTITY' }, { status: 400 }),
  ),
];
```

## Checklist

- [ ] Component có logic (form, điều kiện hiển thị, gọi API) đã có test chưa?
- [ ] Test dùng query theo role/label thay vì testId khi có thể?
- [ ] API call trong test được mock qua MSW, không gọi network thật?
- [ ] Có test cả case lỗi (validate fail, API trả lỗi), không chỉ happy path?
