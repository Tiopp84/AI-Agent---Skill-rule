---
name: nestjs-cicd
description: Sử dụng skill này khi cấu hình CI/CD pipeline, Dockerfile, biến môi trường (.env), health check, hoặc chuẩn bị deploy production. Kích hoạt khi user nói "CI/CD", "docker", "deploy", "env", "health check", "pipeline", "production config".
---

# NestJS CI/CD & Environment

## Config & biến môi trường

- Dùng `@nestjs/config` với schema validation (Joi/Zod) — fail fast khi thiếu/sai env lúc khởi động.
- Không hardcode secret, connection string trong code.
- Có file `.env.example` liệt kê đầy đủ biến cần thiết (không chứa giá trị thật).
- Không commit `.env` thật vào git.
- Tách config theo module: `database.config.ts`, `jwt.config.ts`, `redis.config.ts`... gộp vào
  `configuration.ts`.

## Đa môi trường

- `development`, `staging`, `production` tách biệt hoàn toàn — không share DB/secret giữa các
  môi trường.

## Docker

- Dockerfile multi-stage build: build stage riêng, runtime stage nhẹ, không chứa devDependencies.
- Graceful shutdown: xử lý `SIGTERM` đóng kết nối DB/queue an toàn trước khi container dừng.

## Health check

- Có endpoint `/health` dùng `@nestjs/terminus` phục vụ load balancer/k8s readiness-liveness probe.

## CI Pipeline tối thiểu

```
lint → build → test → security scan (npm audit/Snyk) → docker build → deploy
```

- ESLint + Prettier chạy qua `husky` + `lint-staged` ở pre-commit.
- Commit message theo Conventional Commits (`feat:`, `fix:`, `refactor:`, `chore:`...).
- Test bắt buộc pass trước khi merge vào nhánh chính; coverage dưới ngưỡng → fail build.
