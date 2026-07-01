---
name: react-api-integration
description: Sử dụng skill này khi gọi API backend, tạo API client/service, xử lý response/error từ server, refresh token, hoặc đồng bộ type với DTO backend NestJS. BẮT BUỘC áp dụng skill này bất cứ khi nào tạo hoặc sửa component/trang/giao diện có hiển thị hoặc thao tác dữ liệu nghiệp vụ (danh sách, chi tiết, dashboard, form...), kể cả khi user chỉ nói "tạo giao diện", "dựng UI", "tạo trang", "thiết kế màn hình" mà không nhắc tới từ "API" — mặc định phải nối API thật, không dùng data giả. Kích hoạt khi user nói "gọi API", "fetch data", "axios", "interceptor", "kết nối backend", "refresh token", "tạo giao diện", "tạo trang", "dựng UI".
---

# React API Integration (đồng bộ với backend NestJS)

## Nguyên tắc bắt buộc

- Toàn bộ gọi API đi qua một **HTTP client tập trung** (axios instance hoặc fetch wrapper) đặt
  tại `src/shared/lib/http-client.ts` — không tạo `axios.create()` rải rác nhiều nơi.
- Base URL đọc từ biến môi trường, có version prefix khớp backend: `VITE_API_URL=https://api.example.com/api/v1`.
- Mỗi feature có file `*.api.ts` riêng chứa các hàm gọi API của feature đó — component/hook không
  gọi trực tiếp `axios.get(...)`.

## Cấu hình HTTP client mẫu

```ts
// src/shared/lib/http-client.ts
import axios from 'axios';

export const httpClient = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  timeout: 15000,
});

httpClient.interceptors.request.use((config) => {
  const token = getAccessToken();
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

httpClient.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      // gọi refresh token, retry request 1 lần, nếu fail thì logout
    }
    return Promise.reject(normalizeApiError(error));
  },
);
```

## Đồng bộ format lỗi với backend

Backend trả lỗi theo format cố định (xem skill `nestjs-error-handling` phía backend):
```json
{
  "statusCode": 400,
  "message": "Validation failed",
  "errorCode": "USER_INVALID_EMAIL",
  "timestamp": "...",
  "path": "/api/v1/users"
}
```

FE phải có type + hàm chuẩn hóa lỗi tương ứng, KHÔNG tự parse `error.message` string thô:

```ts
// src/shared/types/api-error.ts
export interface ApiErrorResponse {
  statusCode: number;
  message: string;
  errorCode: string;
  timestamp: string;
  path: string;
}

export function normalizeApiError(error: unknown): ApiErrorResponse {
  // map AxiosError -> ApiErrorResponse, có fallback khi network lỗi/không có response
}
```

- UI hiển thị lỗi cho user nên map theo `errorCode` (dùng switch/dictionary), không hiển thị
  thẳng `message` kỹ thuật từ server cho end-user khi có thể dịch sang thông báo thân thiện.

## Đồng bộ type với DTO backend

- Response DTO backend trả field nào, FE định nghĩa type khớp chính xác field đó (tên, kiểu,
  optional/required). Tránh dùng `any` hoặc suy đoán field.
- Khi backend đổi DTO (thêm/xóa field), phải rà soát và cập nhật type FE tương ứng — coi type FE
  là "hợp đồng" phải khớp backend, không tự ý thêm field không tồn tại.
- Field ngày giờ backend trả ISO string → FE nhận type `string`, convert sang `Date` ở lớp
  hiển thị, không đổi type gốc thành `Date` trong response type.

## Data fetching layer

- Ưu tiên dùng thư viện quản lý server state (React Query/TanStack Query) thay vì tự quản lý
  loading/error/cache bằng `useState` + `useEffect` thủ công.
- Đặt `queryKey` nhất quán theo pattern `[feature, action, params]`, ví dụ `['orders', 'list', filters]`.
- Không gọi API trong `useEffect` không cần thiết nếu React Query có thể đảm nhiệm (cache, retry,
  refetch).

## Checklist khi thêm API call mới

- [ ] Đặt trong file `*.api.ts` của đúng feature, không rải trong component?
- [ ] Type request/response khớp DTO backend?
- [ ] Có xử lý lỗi qua `normalizeApiError`, không throw string thô?
- [ ] Endpoint có đúng version prefix (`/api/v1`) chưa?
- [ ] Token/Authorization được interceptor xử lý tự động, không set tay từng request?
