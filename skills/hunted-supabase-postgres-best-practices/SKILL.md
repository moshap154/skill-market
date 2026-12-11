---
name: "supabase-postgres-best-practices"
description: "Skill do Supabase duy trì: best practices Postgres dùng được cho Postgres chạy ở bất cứ đâu. Bắt buộc nạp trước khi tạo/sửa bảng, cột (kể cả chọn kiểu cột), thiết kế schema, migration và file schema k…"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Áp dụng best practices Postgres của Supabase trước khi viết hoặc sửa bất cứ thứ gì trong database."
region: "Toàn cầu"
language: "en"
source_url: "https://github.com/supabase/agent-skills/blob/main/skills/supabase-postgres-best-practices/SKILL.md"
origin: "hunted"
market_id: 861
vault_id: 868
status: live
has_content: true
---

# supabase-postgres-best-practices

## Công việc

Áp dụng best practices Postgres của Supabase trước khi viết hoặc sửa bất cứ thứ gì trong database.

## Mô tả

Skill do Supabase duy trì: best practices Postgres dùng được cho Postgres chạy ở bất cứ đâu. Bắt buộc nạp trước khi tạo/sửa bảng, cột (kể cả chọn kiểu cột), thiết kế schema, migration và file schema khai báo, chính sách RLS kèm test kiểm chứng, index, trigger, function, hàng đợi và job định kỳ (pg_cron, pgmq), tìm kiếm vector/ngữ nghĩa (pgvector), khôi phục dump (pg_restore) hoặc import dữ liệu. Cũng dùng khi chẩn đoán query chậm, CPU cao, timeout, EXPLAIN plan, cạn connection, lock, bloat hoặc row hiển thị sai.

## Điểm mạnh

- Bao phủ toàn bộ vòng đời Postgres: schema, migration, RLS, index, trigger, queue, pgvector
- Có quy tắc phân loại theo mức ưu tiên và yêu cầu test kiểm chứng cho RLS
- Do Supabase duy trì nên bám sát thực tiễn vận hành thật, kèm mục References

## Từ khóa

supabase-postgres-best-practices, Postgres, PostgreSQL, Supabase, RLS, database, cơ sở dữ liệu

## Đầu vào

Yêu cầu thay đổi database (tạo/sửa bảng, schema, migration, RLS, index) hoặc triệu chứng query chậm/lỗi

## Đầu ra

Schema/migration/index/RLS đúng best practices, kèm test kiểm chứng và chẩn đoán nguyên nhân query chậm

## Giới hạn

Chỉ áp dụng cho Postgres; một số tính năng (pg_cron, pgmq, pgvector) cần extension được cài; cần quyền truy cập database để chẩn đoán. Giấy phép MIT (ghi trong frontmatter). Skill thuộc hệ sinh thái Hugging Face (phát hiện qua tag agent-skills trên Hub).

## Nguồn

https://github.com/supabase/agent-skills/blob/main/skills/supabase-postgres-best-practices/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 11/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (3228 ký tự, kéo ngày 2026-12-07) — xem file source.md cùng thư mục.
