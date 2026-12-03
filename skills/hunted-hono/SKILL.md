---
name: "hono"
description: "Skill của Philtz (philtzjp/skills, MIT): thiết kế và triển khai HTTP API bằng Hono — dùng @hono/zod-openapi để sinh OpenAPI từ một nguồn duy nhất (không giữ file YAML viết tay riêng), lỗi theo RFC 945…"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Thiết kế và triển khai HTTP API bằng Hono theo chuẩn OpenAPI, lỗi problem+json và Bearer auth."
region: "Nhật Bản"
language: "ja"
source_url: "https://github.com/philtzjp/skills/blob/main/.agents/skills/hono/SKILL.md"
origin: "hunted"
market_id: 627
vault_id: 627
status: live
has_content: true
---

# hono

## Công việc

Thiết kế và triển khai HTTP API bằng Hono theo chuẩn OpenAPI, lỗi problem+json và Bearer auth.

## Mô tả

Skill của Philtz (philtzjp/skills, MIT): thiết kế và triển khai HTTP API bằng Hono — dùng @hono/zod-openapi để sinh OpenAPI từ một nguồn duy nhất (không giữ file YAML viết tay riêng), lỗi theo RFC 9457 problem+json, path versioning, Bearer auth kèm kiểm tra Origin cho loopback service, health check, Spectral lint và @hono/mcp. Thống nhất một framework HTTP duy nhất trong dự án. Dùng khi thêm/sửa/review endpoint, routing, OpenAPI schema, cách xác thực, error response hoặc MCP server. SKILL.md hoàn toàn bằng tiếng Nhật.

## Điểm mạnh

- Một nguồn sinh route + schema + tài liệu OpenAPI, không quản lý trùng 2 nơi
- Chuẩn lỗi RFC 9457 problem+json, Bearer auth, health check và Spectral lint đầy đủ
- Kèm @hono/mcp để mở API thành MCP server

## Từ khóa

Hono, OpenAPI, zod-openapi, API設計, problem+json, MCP, thiết kế API

## Đầu vào

Yêu cầu endpoint, routing, OpenAPI schema, phương thức xác thực, error response hoặc MCP server

## Đầu ra

Code API Hono, OpenAPI schema sinh từ code, cấu hình auth, health check và lint

## Giới hạn

Gắn với stack Hono + @hono/zod-openapi; Hono cập nhật nhanh nên khi bí về API/middleware phải tra tài liệu mới thay vì dựa vào trí nhớ

## Nguồn

https://github.com/philtzjp/skills/blob/main/.agents/skills/hono/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 03/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (5822 ký tự, kéo ngày 2026-11-29) — xem file source.md cùng thư mục.
