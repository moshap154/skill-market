---
name: "cheap-gas-nearby"
description: "Skill tìm cây xăng rẻ nhất gần người dùng: luôn hỏi vị trí hiện tại trước, sau đó dùng Kakao Map để xác định vị trí và tra cứu giá nhiên liệu qua API chính thức của Opinet (trang thông tin giá dầu của…"
group: "Đời sống & Hỗ trợ"
field: "Giao thông & Di chuyển"
job: "Tìm cây xăng rẻ nhất gần vị trí hiện tại của người dùng theo giá xăng chính thức của Opinet."
region: "Hàn Quốc"
language: "ko"
source_url: "https://github.com/NomaDamas/k-skill/blob/main/cheap-gas-nearby/SKILL.md"
origin: "hunted"
market_id: 657
vault_id: 657
status: live
has_content: true
---

# cheap-gas-nearby

## Công việc

Tìm cây xăng rẻ nhất gần vị trí hiện tại của người dùng theo giá xăng chính thức của Opinet.

## Mô tả

Skill tìm cây xăng rẻ nhất gần người dùng: luôn hỏi vị trí hiện tại trước, sau đó dùng Kakao Map để xác định vị trí và tra cứu giá nhiên liệu qua API chính thức của Opinet (trang thông tin giá dầu của Hàn Quốc). Thuộc repo k-skill (NomaDamas), giấy phép MIT.

## Điểm mạnh

- Dùng API giá nhiên liệu chính thức của Opinet nên giá đáng tin
- Kết hợp Kakao Map để xác định vị trí và cây xăng gần nhất
- Luôn hỏi vị trí trước nên không đoán mò địa điểm

## Từ khóa

주유소, giá xăng, cây xăng rẻ nhất, Opinet, Kakao Map, Hàn Quốc

## Đầu vào

Vị trí hiện tại của người dùng (skill sẽ hỏi nếu chưa có)

## Đầu ra

Danh sách cây xăng gần nhất xếp theo giá rẻ nhất, kèm giá nhiên liệu và vị trí

## Giới hạn

Chỉ áp dụng cho cây xăng tại Hàn Quốc (dữ liệu Opinet); cần người dùng cung cấp vị trí; cần chạy qua CLI @nomadamas/k-skill

## Nguồn

https://github.com/NomaDamas/k-skill/blob/main/cheap-gas-nearby/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 07/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (1648 ký tự, kéo ngày 2026-11-30) — xem file source.md cùng thư mục.
