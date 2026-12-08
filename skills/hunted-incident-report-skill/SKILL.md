---
name: "incident-report-skill"
description: "Skill của OEN-Tech: tạo báo cáo sự cố an ninh mạng theo đúng mẫu chính thức của chính phủ Đài Loan (個人資料侵害事故通報與紀錄表 — mẫu thông báo vi phạm dữ liệu cá nhân theo Luật Bảo vệ Dữ liệu Cá nhân, Bộ Số hóa Đ…"
group: "Kỹ thuật & Code"
field: "An toàn thông tin & Tuân thủ"
job: "Tạo báo cáo sự cố an ninh mạng theo mẫu chính thức của Đài Loan"
region: "Đài Loan"
language: "zh-TW"
source_url: "https://github.com/OEN-Tech/incident-report-skill/blob/main/SKILL.md"
origin: "hunted"
market_id: 842
vault_id: 849
status: live
has_content: true
---

# incident-report-skill

## Công việc

Tạo báo cáo sự cố an ninh mạng theo mẫu chính thức của Đài Loan

## Mô tả

Skill của OEN-Tech: tạo báo cáo sự cố an ninh mạng theo đúng mẫu chính thức của chính phủ Đài Loan (個人資料侵害事故通報與紀錄表 — mẫu thông báo vi phạm dữ liệu cá nhân theo Luật Bảo vệ Dữ liệu Cá nhân, Bộ Số hóa Đài Loan), xuất file .docx.

## Điểm mạnh

- Bám đúng biểu mẫu chính thức: tên doanh nghiệp, thời gian thông báo, loại sự cố, số bản ghi ảnh hưởng, thiệt hại, biện pháp ứng phó
- Có script generate.py kèm example-config.json để sinh báo cáo nhanh
- Đúng nhu cầu tuân thủ pháp lý thật của doanh nghiệp Đài Loan

## Từ khóa

資安事件, incident report, 個人資料侵害, data breach, PDPA, 台灣法規

## Đầu vào

Thông tin sự cố (thời gian, loại, số bản ghi, nguyên nhân, thiệt hại, biện pháp)

## Đầu ra

Báo cáo .docx theo mẫu 通報與紀錄表

## Giới hạn

Chỉ đúng mẫu Đài Loan, không dùng cho quy định nước khác; nội dung báo cáo do người dùng cung cấp, skill không tự điều tra sự cố; cần kiểm tra mẫu mới nhất của cơ quan chức năng

## Nguồn

https://github.com/OEN-Tech/incident-report-skill/blob/main/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 08/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (8535 ký tự, kéo ngày 2026-12-07) — xem file source.md cùng thư mục.
