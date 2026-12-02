---
name: "bok-ecos-stats"
description: "Skill tra cứu thống kê kinh tế qua ECOS Open API của 한국은행 (Ngân hàng Trung ương Hàn Quốc): lấy chuỗi thời gian của lãi suất cơ bản (기준금리), tỷ giá (환율), chỉ số giá tiêu dùng (소비자물가지수), cung tiền (통화량) …"
group: "Dữ liệu & Phân tích"
field: "Phân tích dữ liệu"
job: "Tra cứu thống kê kinh tế Hàn Quốc từ hệ thống ECOS của Ngân hàng Trung ương Hàn Quốc (BOK)."
region: "Triều Tiên"
language: "ko"
source_url: "https://github.com/NomaDamas/k-skill/blob/main/bok-ecos-stats/SKILL.md"
origin: "hunted"
market_id: 721
vault_id: 721
status: live
has_content: true
---

# bok-ecos-stats

## Công việc

Tra cứu thống kê kinh tế Hàn Quốc từ hệ thống ECOS của Ngân hàng Trung ương Hàn Quốc (BOK).

## Mô tả

Skill tra cứu thống kê kinh tế qua ECOS Open API của 한국은행 (Ngân hàng Trung ương Hàn Quốc): lấy chuỗi thời gian của lãi suất cơ bản (기준금리), tỷ giá (환율), chỉ số giá tiêu dùng (소비자물가지수), cung tiền (통화량) và 100 chỉ số kinh tế cốt lõi (100대 핵심지표).

## Điểm mạnh

- Nguồn chính thức từ Ngân hàng Trung ương Hàn Quốc
- Bao phủ cả chuỗi thời gian dài lẫn bộ 100 chỉ số cốt lõi
- Dùng Open API nên dữ liệu có cấu trúc, dễ đối chiếu

## Từ khóa

ECOS, 한국은행, BOK, thống kê kinh tế, lãi suất, tỷ giá, CPI, 100대 핵심지표

## Đầu vào

Tên chỉ số kinh tế hoặc nhóm chỉ số; khoảng thời gian cần tra.

## Đầu ra

Chuỗi số liệu thống kê theo thời gian của chỉ số yêu cầu.

## Giới hạn

Chỉ thống kê kinh tế Hàn Quốc; cần hiểu tên chỉ số ECOS để tra đúng; không phân tích hay dự báo, chỉ trả số liệu. Repo k-skill giấy phép MIT.

## Nguồn

https://github.com/NomaDamas/k-skill/blob/main/bok-ecos-stats/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 02/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (1644 ký tự, kéo ngày 2026-12-02) — xem file source.md cùng thư mục.
