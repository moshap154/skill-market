---
name: "baoyu-translate"
description: "Skill dịch bài viết và tài liệu giữa các ngôn ngữ với 3 chế độ: quick (dịch trực tiếp), normal mặc định (phân tích rồi dịch) và refined (quy trình đầy đủ phân tích → dịch → soát lại → trau chuốt, đạt …"
group: "Nội dung & Viết lách"
field: "Viết & Giao tiếp"
job: "Dịch bài viết/tài liệu giữa các ngôn ngữ với 3 mức: nhanh, thường, tinh chỉnh xuất bản."
region: "Trung Quốc"
language: "en"
source_url: "https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-translate/SKILL.md"
origin: "hunted"
market_id: 605
vault_id: 605
status: live
has_content: true
---

# baoyu-translate

## Công việc

Dịch bài viết/tài liệu giữa các ngôn ngữ với 3 mức: nhanh, thường, tinh chỉnh xuất bản.

## Mô tả

Skill dịch bài viết và tài liệu giữa các ngôn ngữ với 3 chế độ: quick (dịch trực tiếp), normal mặc định (phân tích rồi dịch) và refined (quy trình đầy đủ phân tích → dịch → soát lại → trau chuốt, đạt chất lượng xuất bản). Hỗ trợ chọn đối tượng đọc (general/technical/academic/business), phong cách dịch (storytelling, formal, technical, literal, academic, business, humorous, conversational, elegant), từ điển thuật ngữ riêng (--glossary, có sẵn từ điển EN→ZH), tự chia nhỏ tài liệu dài trên 4000 từ để dịch song song bằng subagent, và dịch cả URL. Ngôn ngữ đích mặc định là zh-CN. Dịch xong chế độ normal có thể nhắn '继续润色' để tiếp tục soát và trau chuốt.

## Điểm mạnh

- 3 chế độ từ dịch nhanh đến quy trình soát + trau chuốt chuẩn xuất bản
- Dịch theo đối tượng đọc và phong cách, có từ điển thuật ngữ EN→ZH sẵn
- Tự chia nhỏ tài liệu dài 4000+ từ để dịch song song

## Từ khóa

translate, dịch thuật, translation, EN-ZH, dịch bài viết, glossary

## Đầu vào

File, URL hoặc văn bản cần dịch; ngôn ngữ đích --to (mặc định zh-CN); tùy chọn --mode (quick/normal/refined), --from, --audience, --style, --glossary

## Đầu ra

Tài liệu đã dịch (chế độ refined giữ lại cả file trung gian trong thư mục đầu ra)

## Giới hạn

Chất lượng dịch phụ thuộc model; tài liệu dài được chia nhỏ nên cần kiểm tra tính liền mạch; chế độ refined chậm hơn nhiều vì có bước soát và trau chuốt

## Nguồn

https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-translate/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 01/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (12792 ký tự, kéo ngày 2026-11-28) — xem file source.md cùng thư mục.
