---
name: "html-report-generation"
description: "Skill của HHC225/Japanese-Client-Breaker (MIT): biên soạn toàn bộ dữ liệu pipeline thành một file HTML độc lập, thiết kế business-minimal, để chuẩn bị 'phòng thủ' trước khách hàng Nhật — người đọc mở …"
group: "Tài liệu & Hồ sơ"
field: "Xử lý tài liệu"
job: "Gom kết quả phân tích thành một file báo cáo HTML duy nhất, đẹp và in được, để chuẩn bị gặp khách hàng Nhật."
region: "Nhật Bản"
language: "en"
source_url: "https://github.com/HHC225/Japanese-Client-Breaker/blob/main/.claude/skills/08_html-report-generation/skill.md"
origin: "hunted"
market_id: 632
vault_id: 632
status: live
has_content: true
---

# html-report-generation

## Công việc

Gom kết quả phân tích thành một file báo cáo HTML duy nhất, đẹp và in được, để chuẩn bị gặp khách hàng Nhật.

## Mô tả

Skill của HHC225/Japanese-Client-Breaker (MIT): biên soạn toàn bộ dữ liệu pipeline thành một file HTML độc lập, thiết kế business-minimal, để chuẩn bị 'phòng thủ' trước khách hàng Nhật — người đọc mở ra là tìm ngay được mục của mình, thấy lời phê bình và tập dượt lập luận trong vài giây. Gom kết quả phân tích, phê bình, kịch bản thuyết phục và kiểm chứng QA thành báo cáo có điều hướng, in được. Kích hoạt bắt buộc với mọi tác vụ tạo báo cáo/đầu ra HTML trong pipeline. File skill.md bằng tiếng Anh, nội dung phục vụ khách hàng Nhật.

## Điểm mạnh

- Một file HTML duy nhất: toàn bộ CSS/JS nhúng trong, chỉ phụ thuộc ngoài là Google Fonts (Inter + Noto Sans JP)
- Dữ liệu điều khiển hiển thị: mọi nội dung render từ biến REPORT_DATA, dễ kiểm tra
- Có script kiểm chứng sau khi ghi file (exit 0 là hợp lệ) và quy tắc escape JSON chặt

## Từ khóa

HTML report, Japanese client, business report, single-file HTML, báo cáo khách hàng Nhật, 防衛

## Đầu vào

Các file JSON kết quả phân tích/phê bình/kịch bản thuyết phục/QA trong thư mục workspace theo timestamp + template HTML của skill

## Đầu ra

Một file HTML báo cáo hoàn chỉnh, đã kiểm chứng, xem được ngay và in được

## Giới hạn

Chỉ chạy trong pipeline defense của repo này — cần đúng các file JSON đầu vào theo định dạng của nó; phụ thuộc Google Fonts CDN khi hiển thị

## Nguồn

https://github.com/HHC225/Japanese-Client-Breaker/blob/main/.claude/skills/08_html-report-generation/skill.md

## Ghi chú

- Tình trạng link: Kiểm tra 29/11/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (5989 ký tự, kéo ngày 2026-11-29) — xem file source.md cùng thư mục.
