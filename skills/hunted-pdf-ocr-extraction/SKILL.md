---
name: "pdf-ocr-extraction"
description: "Skill trích xuất văn bản dự phòng cho sao kê Nordea dạng scan không có text layer: phát hiện trang thiếu text layer (dưới 50 ký tự/trang), render trang sang PNG 300 DPI bằng PyMuPDF, gửi ảnh tới endpo…"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Trích xuất chữ từ các trang PDF sao kê ngân hàng Nordea dạng scan/ảnh bằng GLM-OCR, khi chuyển text thường cho kết quả rỗng."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/datasets/techprotrade/nordea-pdf-skills/resolve/main/01-document-processing/pdf-ocr-extraction/SKILL.md"
origin: "hunted"
market_id: 737
vault_id: 737
status: live
has_content: true
---

# pdf-ocr-extraction

## Công việc

Trích xuất chữ từ các trang PDF sao kê ngân hàng Nordea dạng scan/ảnh bằng GLM-OCR, khi chuyển text thường cho kết quả rỗng.

## Mô tả

Skill trích xuất văn bản dự phòng cho sao kê Nordea dạng scan không có text layer: phát hiện trang thiếu text layer (dưới 50 ký tự/trang), render trang sang PNG 300 DPI bằng PyMuPDF, gửi ảnh tới endpoint GLM-OCR (ZhipuAI, qua ModelScope), hậu xử lý bằng skill text-normalization, và gắn cờ các trang có độ tin cậy dưới 0.85 để kiểm tra lỗi. Chỉ dùng khi pdf-text-conversion cho kết quả rỗng/rác; không dùng cho PDF sinh ra từ máy tính đã có text layer.

## Điểm mạnh

- Chỉ chạy OCR khi thật sự cần (phát hiện text layer trước), tiết kiệm chi phí gọi API
- Có ngưỡng tin cậy 0.85 và gắn cờ trang kém chất lượng thay vì đoán chữ
- Nối sẵn vào pipeline: nhận từ pdf-text-conversion, đưa sang transaction-parsing và text-normalization

## Từ khóa

OCR, pdf-ocr-extraction, GLM-OCR, trích xuất chữ, scanned PDF, Nordea, PyMuPDF, sao kê ngân hàng

## Đầu vào

Đường dẫn file PDF (pdf_path), danh sách số trang cần OCR (tùy chọn).

## Đầu ra

Danh sách OcrPage — mỗi trang gồm số trang, văn bản trích xuất và độ tin cậy (confidence).

## Giới hạn

Thuộc hệ sinh thái Hugging Face, dataset techprotrade/nordea-pdf-skills (50 lượt tải), giấy phép ghi là other (không rõ loại cụ thể — cần kiểm tra README của dataset trước khi dùng thương mại). Cần endpoint GLM-OCR (ZhipuAI/ModelScope) và khóa truy cập; code mẫu trong skill có đoạn chưa hoàn thiện — cần tự nối ModelScope client. Chuyên cho sao kê Nordea; ký tự tiếng Phần Lan (ä, ö) độ tin cậy thấp cần gắn cờ, không đoán.

## Nguồn

https://huggingface.co/datasets/techprotrade/nordea-pdf-skills/resolve/main/01-document-processing/pdf-ocr-extraction/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 02/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (2088 ký tự, kéo ngày 2026-12-02) — xem file source.md cùng thư mục.
