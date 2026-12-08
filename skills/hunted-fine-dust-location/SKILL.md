---
name: "fine-dust-location"
description: "Skill tra cứu bụi mịn và bụi siêu mịn (미세먼지/초미세먼지) theo tên khu vực hoặc gợi ý vị trí, dựa trên dữ liệu 에어코리아 (Air Korea — hệ thống quan trắc chất lượng không khí của Hàn Quốc). Đường dẫn mặc định đi …"
group: "Đời sống & Hỗ trợ"
field: "Thời tiết & Môi trường"
job: "Tra cứu bụi mịn (미세먼지/초미세먼지) theo tên khu vực hoặc vị trí, dựa trên dữ liệu Air Korea."
region: "Hàn Quốc"
language: "ko"
source_url: "https://github.com/NomaDamas/k-skill/blob/main/fine-dust-location/SKILL.md"
origin: "hunted"
market_id: 659
vault_id: 659
status: live
has_content: true
---

# fine-dust-location

## Công việc

Tra cứu bụi mịn (미세먼지/초미세먼지) theo tên khu vực hoặc vị trí, dựa trên dữ liệu Air Korea.

## Mô tả

Skill tra cứu bụi mịn và bụi siêu mịn (미세먼지/초미세먼지) theo tên khu vực hoặc gợi ý vị trí, dựa trên dữ liệu 에어코리아 (Air Korea — hệ thống quan trắc chất lượng không khí của Hàn Quốc). Đường dẫn mặc định đi qua report endpoint của k-skill-proxy. Thuộc repo k-skill (NomaDamas), giấy phép MIT.

## Điểm mạnh

- Dữ liệu chính thức từ Air Korea
- Tra cứu chỉ bằng tên khu vực hoặc gợi ý vị trí
- Đi qua k-skill-proxy nên người dùng không cần tự xin khóa API

## Từ khóa

미세먼지, bụi mịn, chất lượng không khí, Air Korea, 초미세먼지, Hàn Quốc

## Đầu vào

Tên khu vực hoặc gợi ý vị trí cần tra bụi mịn

## Đầu ra

Chỉ số bụi mịn/buổi siêu mịn tại khu vực đó (theo dữ liệu Air Korea)

## Giới hạn

Chỉ áp dụng cho khu vực tại Hàn Quốc (Air Korea); phụ thuộc k-skill-proxy; cần chạy qua CLI @nomadamas/k-skill

## Nguồn

https://github.com/NomaDamas/k-skill/blob/main/fine-dust-location/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 08/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (1544 ký tự, kéo ngày 2026-11-30) — xem file source.md cùng thư mục.
