---
name: react-state-management
description: Sử dụng skill này khi quyết định lưu state ở đâu, dùng Context/Zustand/Redux, quản lý global state, hoặc phân biệt server state và client state. Kích hoạt khi user nói "state", "context", "redux", "zustand", "global state", "store".
---

# React State Management

## Phân loại state — quyết định trước khi code

1. **Server state** (dữ liệu từ API: danh sách order, thông tin user...)
   → dùng React Query/TanStack Query. KHÔNG đưa vào Redux/Zustand/Context.
2. **Local UI state** (form input, toggle modal, tab đang chọn...)
   → `useState`/`useReducer` ngay trong component, không đẩy lên global.
3. **Global client state thực sự cần chia sẻ** (theme, ngôn ngữ, thông tin auth user đã login,
   giỏ hàng...)
   → dùng state management nhẹ (Zustand) hoặc Context API cho state ít thay đổi.

## Quy tắc

- Không dùng Redux/Context cho dữ liệu vốn thuộc về server (tránh đồng bộ tay 2 nguồn sự thật).
- Store global chia theo domain (`useAuthStore`, `useCartStore`), không gộp 1 store khổng lồ chứa
  mọi thứ.
- Không lưu object phức tạp/lồng sâu trong Context nếu re-render nhiều — cân nhắc chia nhỏ Context
  hoặc dùng Zustand để tránh re-render toàn bộ cây component con.
- Auth state (user, token) đặt tại một nơi duy nhất (`useAuthStore` hoặc `AuthContext`), mọi nơi
  khác đọc qua hook (`useAuth()`), không đọc trực tiếp localStorage rải rác.

## Mẫu Zustand store

```ts
// src/shared/store/auth.store.ts
import { create } from 'zustand';

interface AuthState {
  user: UserProfile | null;
  isAuthenticated: boolean;
  setUser: (user: UserProfile | null) => void;
  logout: () => void;
}

export const useAuthStore = create<AuthState>((set) => ({
  user: null,
  isAuthenticated: false,
  setUser: (user) => set({ user, isAuthenticated: !!user }),
  logout: () => set({ user: null, isAuthenticated: false }),
}));
```

## Checklist khi thêm state mới

- [ ] Đây là server state hay client state? Đã chọn đúng công cụ tương ứng chưa?
- [ ] State này có thực sự cần global không, hay chỉ local component là đủ?
- [ ] Store có bị gộp quá nhiều domain không liên quan vào 1 chỗ không?
