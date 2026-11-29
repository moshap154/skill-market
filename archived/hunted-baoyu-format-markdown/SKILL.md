---
name: "baoyu-format-markdown"
description: "Skill định dạng văn bản thuần hoặc file Markdown với frontmatter đầy đủ, tiêu đề, tóm tắt, heading, in đậm, danh sách và khối code. Quy trình: đọc file nguồn và phân tích cấu trúc, kiểm tra/tạo frontm…"
group: "Nội dung & Viết lách"
field: "Viết & Giao tiếp"
job: "Định dạng văn bản/bài Markdown chuẩn: frontmatter, tiêu đề, tóm tắt, in đậm, danh sách."
region: "Trung Quốc"
language: "en"
source_url: "https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-format-markdown/SKILL.md"
origin: "archived"
market_id: 603
vault_id: 603
status: archived
has_content: true
---

# baoyu-format-markdown

## Công việc

Định dạng văn bản/bài Markdown chuẩn: frontmatter, tiêu đề, tóm tắt, in đậm, danh sách.

## Mô tả

Skill định dạng văn bản thuần hoặc file Markdown với frontmatter đầy đủ, tiêu đề, tóm tắt, heading, in đậm, danh sách và khối code. Quy trình: đọc file nguồn và phân tích cấu trúc, kiểm tra/tạo frontmatter YAML (title, slug, summary, coverImage), xử lý tiêu đề (dùng sẵn, lấy từ H1 hoặc gợi ý), áp dụng định dạng rồi lưu thành file {filename}-formatted.md, cuối cùng chạy script typography (dấu ngoặc ASCII sang fullwidth, khoảng cách CJK, tự sửa lỗi).

## Điểm mạnh

- Tự tạo frontmatter đầy đủ (title, slug, summary, coverImage)
- Tự gợi ý tiêu đề khi bài chưa có tiêu đề
- Có bước chuẩn hóa typography riêng cho văn bản CJK

## Từ khóa

Markdown, formatting, định dạng, frontmatter, typography, CJK

## Đầu vào

File Markdown hoặc bản nháp cần định dạng

## Đầu ra

File {filename}-formatted.md đã định dạng đầy đủ frontmatter và cấu trúc

## Giới hạn

Chỉ xử lý văn bản/Markdown; tiêu đề và tóm tắt tự tạo có thể cần người xem lại; không tạo nội dung mới, chỉ định dạng lại

## Nguồn

https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-format-markdown/SKILL.md

## Ghi chú

- Tình trạng link: Tự lưu trữ ngày 29/11/2026: link nguồn lỗi 2 lần kiểm liên tiếp (Link nguồn trả mã 503.)
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (10254 ký tự, kéo ngày 2026-11-28) — xem file source.md cùng thư mục.
