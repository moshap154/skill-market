---
name: "emergency-room-beds"
description: "Skill tìm phòng cấp cứu (응급실, ER) gần người dùng tại Hàn Quốc và tra tình trạng giường bệnh cấp cứu (병상): luôn hỏi vị trí hiện tại trước trừ khi người dùng đã cung cấp. Thuộc repo k-skill (NomaDamas),…"
group: "Đời sống & Hỗ trợ"
field: "Công nghệ hỗ trợ"
job: "Tìm phòng cấp cứu và tình trạng giường bệnh (병상) gần vị trí người dùng tại Hàn Quốc."
region: "Hàn Quốc"
language: "ko"
source_url: "https://github.com/NomaDamas/k-skill/blob/main/emergency-room-beds/SKILL.md"
origin: "hunted"
market_id: 667
vault_id: 667
status: live
has_content: true
---

# emergency-room-beds

## Công việc

Tìm phòng cấp cứu và tình trạng giường bệnh (병상) gần vị trí người dùng tại Hàn Quốc.

## Mô tả

Skill tìm phòng cấp cứu (응급실, ER) gần người dùng tại Hàn Quốc và tra tình trạng giường bệnh cấp cứu (병상): luôn hỏi vị trí hiện tại trước trừ khi người dùng đã cung cấp. Thuộc repo k-skill (NomaDamas), giấy phép MIT.

## Điểm mạnh

- Tìm phòng cấp cứu gần nhất theo vị trí thực của người dùng
- Hiển thị cả tình trạng giường bệnh (병상) còn trống
- Luôn hỏi vị trí trước nên không đoán mò địa điểm

## Từ khóa

응급실, phòng cấp cứu, giường bệnh, 병상, ER Hàn Quốc, cấp cứu

## Đầu vào

Vị trí hiện tại của người dùng (skill sẽ hỏi nếu chưa có)

## Đầu ra

Danh sách phòng cấp cứu gần nhất kèm tình trạng giường bệnh còn trống

## Giới hạn

Chỉ áp dụng tại Hàn Quốc; tình trạng giường bệnh thay đổi liên tục theo thời gian thực; đây là thông tin tra cứu, không thay thế gọi cấp cứu 119; cần chạy qua CLI @nomadamas/k-skill

## Nguồn

https://github.com/NomaDamas/k-skill/blob/main/emergency-room-beds/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 07/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (1660 ký tự, kéo ngày 2026-11-30) — xem file source.md cùng thư mục.
