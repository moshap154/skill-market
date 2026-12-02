---
name: "persian"
description: "Skill của KiaroSama/Revayat-Novel-Skill (trong repo Revayat-Novel-Skill, thư mục skills/persian). Hai việc: Craft — dịch EN↔FA đúng như dịch giả giỏi (đúng ngữ điệu/register, đầy đủ, trung thực, xoá d…"
group: "Nội dung & Viết lách"
field: "Dịch thuật"
job: "Dịch Anh↔Ba Tư như dịch giả chuyên nghiệp và sửa lỗi cơ học của văn bản Ba Tư (RTL, ZWNJ, chữ ی/ک, số, dấu câu)."
region: "Iran"
language: "en"
source_url: "https://github.com/KiaroSama/Revayat-Novel-Skill/blob/main/skills/persian/SKILL.md"
origin: "hunted"
market_id: 694
vault_id: 694
status: live
has_content: true
---

# persian

## Công việc

Dịch Anh↔Ba Tư như dịch giả chuyên nghiệp và sửa lỗi cơ học của văn bản Ba Tư (RTL, ZWNJ, chữ ی/ک, số, dấu câu).

## Mô tả

Skill của KiaroSama/Revayat-Novel-Skill (trong repo Revayat-Novel-Skill, thư mục skills/persian). Hai việc: Craft — dịch EN↔FA đúng như dịch giả giỏi (đúng ngữ điệu/register, đầy đủ, trung thực, xoá dấu vết AI) và Mechanics — các chi tiết khiến văn Ba Tư trông đúng: RTL, ZWNJ (نیم‌فاصله), chữ ی/ک đúng, số, dấu câu. Có 5 tuyến (A: Anh→Ba Tư, B: Ba Tư→Anh, C: chỉ sửa lỗi, D: viết/sửa cho tự nhiên, E: tra thành ngữ), quy trình 5 bước (chuẩn bị – nháp – rà soát bằng 6 ống kính – tổng hợp – giao), 56 quy tắc pitfalls với ví dụ, checklist 'machine-Persian' (bị động → chủ động, bỏ it-cleft, hội thoại phải nghe như nói thật), và công cụ linter dòng lệnh revayat-novel persian-lint (sửa chữ Ả Rập → Ba Tư, dấu câu ، ؛ ؟, ZWNJ, số Ba Tư).

## Điểm mạnh

- Quy trình dịch 5 bước + 6 ống kính rà soát (dịch ngược, thuật ngữ, giọng AI, trôi chảy...)
- 56 quy tắc pitfalls với ví dụ EN↔FA cụ thể, xoá dấu vết 'văn AI'
- Linter dòng lệnh revayat-novel persian-lint kiểm tra/sửa cơ học (chữ, ZWNJ, dấu câu, số)

## Từ khóa

persian, dịch Anh-Ba Tư, EN-FA translation, RTL, ZWNJ, نیم‌فاصله, dịch giả

## Đầu vào

Văn bản tiếng Anh hoặc Ba Tư cần dịch/sửa (câu ngắn, bài viết, chương truyện tranh)

## Đầu ra

Bản dịch Ba Tư/Anh tự nhiên như dịch giả chuyên nghiệp, đã qua linter, kèm 2–3 câu giải thích lựa chọn quan trọng

## Giới hạn

Nằm trong repo Revayat-Novel-Skill (GPL-3.0-or-later theo frontmatter của skill chị em revayat-novel); một số tuyến cần chạy binary revayat-novel (persian-lint, persian-lookup) — nếu không chạy được script thì áp dụng tay theo references/typography-and-rtl.md. Dịch trung thực cả nội dung nhạy cảm như văn bản gốc, không tự kiểm duyệt.

## Nguồn

https://github.com/KiaroSama/Revayat-Novel-Skill/blob/main/skills/persian/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 02/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (9201 ký tự, kéo ngày 2026-12-01) — xem file source.md cùng thư mục.
