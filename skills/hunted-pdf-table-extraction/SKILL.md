---
name: "pdf-table-extraction"
description: "Skill tách vùng bảng giao dịch (các cột Kirjaandpaev | Maksepaev | Selgitus | Summa | Saldo) khỏi đầu trang/chân trang trên sao kê Nordea: mở trang bằng pdfplumber, định vị bảng qua neo tọa độ X của t…"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Tách bảng giao dịch từ trang sao kê Nordea bằng pdfplumber, định vị cột theo tọa độ để lấy dòng sạch trước khi phân tích giao dịch."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/datasets/techprotrade/nordea-pdf-skills/resolve/main/01-document-processing/pdf-table-extraction/SKILL.md"
origin: "hunted"
market_id: 738
vault_id: 738
status: live
has_content: true
---

# pdf-table-extraction

## Công việc

Tách bảng giao dịch từ trang sao kê Nordea bằng pdfplumber, định vị cột theo tọa độ để lấy dòng sạch trước khi phân tích giao dịch.

## Mô tả

Skill tách vùng bảng giao dịch (các cột Kirjaandpaev | Maksepaev | Selgitus | Summa | Saldo) khỏi đầu trang/chân trang trên sao kê Nordea: mở trang bằng pdfplumber, định vị bảng qua neo tọa độ X của từng cột trên khổ A4, trích các dòng trong khoảng Y=170–800 theo thứ tự đọc, gom từ thành dòng theo cụm ~5pt và gán vào đúng cột. Dùng sau bước trích xuất text, trước bước transaction-parsing.

## Điểm mạnh

- Dùng tọa độ cột cố định nên tách bảng ổn định, không phụ thuộc heuristic đoán bảng
- Xử lý được mô tả nhiều dòng (gộp dòng thiếu ô ngày) và dòng nối tiếp qua trang
- Code Python mẫu đầy đủ, chạy được ngay với pdfplumber

## Từ khóa

pdf-table-extraction, trích xuất bảng, pdfplumber, Nordea, sao kê ngân hàng, table extraction, transaction table

## Đầu vào

Đường dẫn file PDF (pdf_path), số trang (page_no).

## Đầu ra

Danh sách TableRow — chuỗi ô thô theo từng cột (ngày, ngày giá trị, mô tả, số tiền, số dư), giữ nguyên thứ tự đọc.

## Giới hạn

Thuộc hệ sinh thái Hugging Face, dataset techprotrade/nordea-pdf-skills (50 lượt tải), giấy phép other (không rõ loại cụ thể). Tọa độ cột gắn cứng với layout sao kê Nordea khổ A4 — đổi mẫu sao kê khác có thể sai cột. Cần tọa độ từ skill document-structure-analysis; cần Python + pdfplumber.

## Nguồn

https://huggingface.co/datasets/techprotrade/nordea-pdf-skills/resolve/main/01-document-processing/pdf-table-extraction/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 06/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (2279 ký tự, kéo ngày 2026-12-02) — xem file source.md cùng thư mục.
