---
name: "db"
description: "Skill của Philtz (philtzjp/skills, MIT): chọn database, định nghĩa schema, kết nối và migration — Postgres thì dùng Neon, SQLite thì dùng Cloudflare D1, ORM và công cụ migration thống nhất là Drizzle;…"
group: "Dữ liệu & Phân tích"
field: "Phân tích dữ liệu"
job: "Chọn database, định nghĩa schema, kết nối và migration theo stack Neon/D1/Drizzle của team Nhật."
region: "Nhật Bản"
language: "ja"
source_url: "https://github.com/philtzjp/skills/blob/main/.agents/skills/db/SKILL.md"
origin: "hunted"
market_id: 629
vault_id: 629
status: live
has_content: true
---

# db

## Công việc

Chọn database, định nghĩa schema, kết nối và migration theo stack Neon/D1/Drizzle của team Nhật.

## Mô tả

Skill của Philtz (philtzjp/skills, MIT): chọn database, định nghĩa schema, kết nối và migration — Postgres thì dùng Neon, SQLite thì dùng Cloudflare D1, ORM và công cụ migration thống nhất là Drizzle; tách connection và role bằng app_migrations và app_application. Chuyển đổi dữ liệu theo thứ tự: lấy số lượng, dry-run, kiểm chứng, chạy thật, gỡ API cũ. Dùng khi đổi schema, migration, chuyển đổi hàng loạt bản ghi có sẵn, thêm/sửa/review cấu hình kết nối DB. SKILL.md hoàn toàn bằng tiếng Nhật.

## Điểm mạnh

- Chọn DB theo trường hợp rõ ràng: Postgres → Neon, SQLite → D1, ORM thống nhất Drizzle
- Quy trình migration an toàn 5 bước: đếm số lượng, dry-run, kiểm chứng, chạy thật, gỡ API cũ
- Tách connection/role cho migration và ứng dụng, giảm rủi ro ghi nhầm

## Từ khóa

データベース, Neon, Cloudflare D1, Drizzle, マイグレーション, database migration, cơ sở dữ liệu

## Đầu vào

Yêu cầu thay đổi schema, migration, chuyển đổi dữ liệu hàng loạt, hoặc cấu hình kết nối DB

## Đầu ra

Schema và migration Drizzle, kế hoạch chuyển đổi dữ liệu an toàn, cấu hình kết nối DB

## Giới hạn

Gắn với stack Neon/D1/Drizzle; chỉ viết SQL thuần khi Drizzle không biểu diễn được DDL hoặc chuyển đổi hàng loạt

## Nguồn

https://github.com/philtzjp/skills/blob/main/.agents/skills/db/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 08/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (4431 ký tự, kéo ngày 2026-11-29) — xem file source.md cùng thư mục.
