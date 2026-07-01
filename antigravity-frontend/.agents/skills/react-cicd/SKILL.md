---
name: react-cicd
description: Sử dụng skill này khi cấu hình build, biến môi trường frontend, Docker, CI/CD pipeline, hoặc chuẩn bị deploy production cho React app. Kích hoạt khi user nói "build", "deploy", "env", "docker", "ci/cd", "pipeline", "vite config".
---

# React CI/CD & Build

## Biến môi trường

- Dùng prefix `VITE_` (nếu Vite) cho mọi biến cần expose ra client — không đặt secret thật sự
  nhạy cảm ở đây vì code build ra sẽ public trên browser.
- Có `.env.example` liệt kê đầy đủ biến cần thiết, không chứa giá trị thật.
- Base URL API tách theo môi trường: `.env.development`, `.env.staging`, `.env.production`.

## Build

- Kiểm tra `tsc --noEmit` (type-check) như một bước riêng trong CI trước khi build, không để lỗi
  type lọt qua chỉ vì Vite build vẫn "chạy được".
- Bật code splitting mặc định của bundler (Vite/Webpack), review bundle size định kỳ
  (`vite-bundle-visualizer` hoặc tương tự) tránh phình bundle không kiểm soát.

## Docker (nếu deploy qua container)

- Multi-stage build: stage 1 build static file (`npm run build`), stage 2 dùng nginx nhẹ
  (`nginx:alpine`) chỉ serve file build — không đóng gói `node_modules`/source code vào image
  production.
- Cấu hình nginx redirect toàn bộ route về `index.html` (SPA fallback) nếu dùng client-side
  routing.

## CI Pipeline tối thiểu

```
lint → type-check (tsc --noEmit) → test → build → security scan → docker build → deploy
```

- ESLint + Prettier chạy qua `husky` + `lint-staged` ở pre-commit, đồng bộ convention với backend.
- Test bắt buộc pass trước khi merge vào nhánh chính.

## Đồng bộ với backend khi deploy

- Khi backend đổi version API (`/api/v1` → `/api/v2`), cần có kế hoạch rõ ràng cập nhật
  `VITE_API_URL`/type tương ứng ở FE, tránh deploy lệch version giữa 2 phía.
- CORS: xác nhận domain frontend production đã được backend whitelist trong cấu hình CORS trước
  khi go-live.
