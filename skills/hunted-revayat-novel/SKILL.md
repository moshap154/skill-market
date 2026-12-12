---
name: "revayat-novel"
description: "Skill của KiaroSama/Revayat-Novel-Skill (GPL-3.0-or-later). Quy trình 6 giai đoạn: (1) dịch ban đầu bằng skill persian đi kèm, giữ giọng người kể và hội thoại tự nhiên, khoá thuật ngữ qua glossary; (2…"
group: "Nội dung & Viết lách"
field: "Dịch thuật"
job: "Dịch cả cuốn sách hoặc truyện web sang tiếng Ba Tư theo quy trình 6 giai đoạn và giao file Word chỉnh sửa được, giữ nguyên hình ảnh, chú thích và mục lục."
region: "Iran"
language: "en"
source_url: "https://github.com/KiaroSama/Revayat-Novel-Skill/blob/main/skills/revayat-novel/SKILL.md"
origin: "hunted"
market_id: 695
vault_id: 695
status: live
has_content: true
---

# revayat-novel

## Công việc

Dịch cả cuốn sách hoặc truyện web sang tiếng Ba Tư theo quy trình 6 giai đoạn và giao file Word chỉnh sửa được, giữ nguyên hình ảnh, chú thích và mục lục.

## Mô tả

Skill của KiaroSama/Revayat-Novel-Skill (GPL-3.0-or-later). Quy trình 6 giai đoạn: (1) dịch ban đầu bằng skill persian đi kèm, giữ giọng người kể và hội thoại tự nhiên, khoá thuật ngữ qua glossary; (2) dàn trang: gộp chunk, chuẩn hoá typography bằng falint, build DOCX RTL với font Vazirmatn nhúng, giữ nguyên ảnh, kích thước trang, chú thích thật và mục lục bấm được; (3) rà soát độc lập (độ trung thực + trôi chảy); (4) áp dụng sửa; (5) kiểm tra lại file bằng falint/qa/doc-qa/render-qa; (6) nghiệm thu và bàn giao kèm nhật ký workflow. Nhận PDF, EPUB, DOCX, văn bản thuần, link web và chương đã lưu; OCR bằng Tesseract khi cần; hỏi trước khi dùng subagent song song và trước khi OCR sách dài trên ~200.000 ký tự.

## Điểm mạnh

- Quy trình 6 giai đoạn khép kín: dịch – dàn trang – rà soát độc lập – sửa – kiểm tra lại – nghiệm thu
- Giữ nguyên hình ảnh, chú thích thật, mục lục bấm được, font Vazirmatn nhúng trong DOCX RTL
- Khoá thuật ngữ qua glossary + nhật ký workflow để có thể tiếp tục dịch dở

## Từ khóa

revayat-novel, dịch sách, book translation, dịch sang Ba Tư, DOCX RTL, Vazirmatn, OCR

## Đầu vào

Sách/truyện web cần dịch (PDF, EPUB, DOCX, văn bản, link web, chương đã lưu)

## Đầu ra

File Word (.docx) tiếng Ba Tư đã dịch, RTL, giữ ảnh/chú thích/mục lục, kèm nhật ký workflow

## Giới hạn

Giấy phép GPL-3.0-or-later. Cần binary revayat-novel và công cụ phụ (Tesseract cho OCR, Word/LibreOffice để kiểm chứng trực quan); hỏi trước khi dùng subagent song song hoặc OCR sách dài; bản dịch chưa kiểm chứng không được gọi là bản cuối.

## Nguồn

https://github.com/KiaroSama/Revayat-Novel-Skill/blob/main/skills/revayat-novel/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 12/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (7963 ký tự, kéo ngày 2026-12-01) — xem file source.md cùng thư mục.
