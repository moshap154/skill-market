---
name: "better-auth-best-practices"
description: "Skill hướng dẫn tích hợp Better Auth (TypeScript auth): cấu hình server và client, gắn database adapter, quản lý session, thêm plugin, xử lý biến môi trường. Kích hoạt khi người dùng nhắc Better Auth/…"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Cấu hình Better Auth đúng chuẩn: server, client, database adapter, session, plugin và biến môi trường."
region: "Toàn cầu"
language: "en"
source_url: "https://github.com/better-auth/skills/blob/main/better-auth/best-practices/SKILL.md"
origin: "hunted"
market_id: 862
vault_id: 869
status: live
has_content: true
---

# better-auth-best-practices

## Công việc

Cấu hình Better Auth đúng chuẩn: server, client, database adapter, session, plugin và biến môi trường.

## Mô tả

Skill hướng dẫn tích hợp Better Auth (TypeScript auth): cấu hình server và client, gắn database adapter, quản lý session, thêm plugin, xử lý biến môi trường. Kích hoạt khi người dùng nhắc Better Auth/betterauth/auth.ts hoặc cần dựng đăng nhập TypeScript bằng email/password, OAuth hay cấu hình plugin. Nội dung theo đúng phiên bản Better Auth đã cài trong project (đối chiếu lockfile), có quick reference, các lựa chọn config lõi, email flows, bảo mật, hooks, client, type safety và mục Common Gotchas; khi có Better Auth MCP thì tra cứu doc qua get_doc.

## Điểm mạnh

- Bám đúng phiên bản Better Auth trong project, tránh lệch API giữa các release
- Bao trọn server + client + DB + session + plugin + bảo mật trong một hướng dẫn
- Có mục Common Gotchas và tra cứu doc qua MCP để tránh lỗi thường gặp

## Từ khóa

better-auth-best-practices, Better Auth, authentication, xác thực, OAuth, session, TypeScript

## Đầu vào

Project TypeScript cần thêm đăng nhập, phiên bản better-auth trong lockfile, phương thức auth mong muốn (email/password, OAuth, plugin)

## Đầu ra

Cấu hình Better Auth server/client hoàn chỉnh, database adapter, session và plugin đã gắn

## Giới hạn

Chỉ dùng cho Better Auth, không áp dụng cho Auth.js/Clerk…; API và tên plugin khác nhau giữa các release nên phải đối chiếu đúng version; repo không ghi license SPDX rõ ràng. Skill thuộc hệ sinh thái Hugging Face (phát hiện qua tag agent-skills trên Hub).

## Nguồn

https://github.com/better-auth/skills/blob/main/better-auth/best-practices/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 11/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (8216 ký tự, kéo ngày 2026-12-07) — xem file source.md cùng thư mục.
