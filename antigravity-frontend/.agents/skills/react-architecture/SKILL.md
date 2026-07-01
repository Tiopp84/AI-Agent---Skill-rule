---
name: react-architecture
description: Sử dụng skill này khi tạo feature mới, thêm component, tổ chức lại thư mục, hoặc quyết định code nên đặt ở đâu trong dự án React. Kích hoạt khi user nói "tạo feature", "tạo component", "cấu trúc thư mục", "page mới", "module mới".
---

# React + TypeScript Architecture

## Nguyên tắc

- Feature-based (giống modular NestJS backend): mỗi feature tự chứa component, hook, api, type,
  test riêng — không tách theo layer toàn cục (`components/`, `hooks/` chứa hết mọi thứ không
  liên quan).
- Component chia 2 loại rõ ràng:
  - **UI component** (dumb/presentational): chỉ nhận props, render, không gọi API, không chứa
    business logic.
  - **Container/feature component**: gọi hook, xử lý state, compose UI component.
- Custom hook đảm nhận toàn bộ logic side-effect (gọi API, subscribe, xử lý state phức tạp),
  không nhồi vào component.
- Type dùng chung với API (request/response) đặt trong `types/` hoặc cạnh file `api.ts` của
  feature, đặt tên khớp với DTO backend để dễ đối chiếu (VD: backend có `CreateOrderDto` thì FE
  có `CreateOrderPayload` hoặc `CreateOrderRequest` phản ánh đúng field).

## Cấu trúc thư mục chuẩn

```
src/
├── main.tsx
├── App.tsx
├── config/                 # env, constants toàn cục, API base URL
├── shared/                 # dùng chung, KHÔNG chứa business logic riêng feature
│   ├── components/         # UI component tái sử dụng (Button, Modal, Input...)
│   ├── hooks/               # hook dùng chung (useDebounce, useLocalStorage...)
│   ├── utils/
│   ├── types/                # type dùng chung toàn app
│   └── lib/                  # cấu hình client (axios instance, query client...)
├── features/
│   └── order/
│       ├── api/
│       │   └── order.api.ts        # gọi API, KHÔNG chứa UI
│       ├── hooks/
│       │   └── useOrders.ts
│       ├── components/
│       │   ├── OrderList.tsx
│       │   └── OrderForm.tsx
│       ├── types/
│       │   └── order.types.ts      # khớp DTO backend
│       ├── schemas/
│       │   └── order.schema.ts     # zod schema validate form
│       └── __tests__/
├── routes/ (hoặc pages/)     # định tuyến, mỗi route compose feature component
└── assets/
```

## Quy tắc khi tạo feature mới

1. Tạo đủ: `api/`, `hooks/`, `components/`, `types/`, `schemas/` (nếu có form), `__tests__/`.
2. Không import chéo trực tiếp internal của feature khác — nếu cần dùng lại, export qua
   `index.ts` (barrel) của feature đó.
3. Component đặt tên PascalCase, file trùng tên component (`OrderList.tsx` chứa `OrderList`).
4. Hook luôn bắt đầu bằng `use` (`useOrders`, `useCreateOrder`).
5. Không để component vượt quá ~200-250 dòng — nếu logic phức tạp, tách hook hoặc chia
   sub-component.

## Naming convention

| Đối tượng | Convention | Ví dụ |
|---|---|---|
| Component file | PascalCase | `OrderList.tsx` |
| Hook file | camelCase, prefix `use` | `useOrders.ts` |
| Type/Interface | PascalCase | `OrderResponse`, `CreateOrderPayload` |
| API function | camelCase, động từ rõ nghĩa | `getOrders()`, `createOrder()` |
| Constant | UPPER_SNAKE_CASE | `MAX_UPLOAD_SIZE` |
| CSS class (nếu dùng module) | kebab-case | `order-list-item` |
