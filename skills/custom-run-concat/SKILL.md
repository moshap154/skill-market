---
name: "run-concat"
description: "Skill lái trình chỉnh sửa video mã nguồn mở Concat qua MCP server và JSON-RPC API: tìm tư liệu, cắt ghép, tạo phụ đề rồi xuất thành phẩm — chỉ cần một câu lệnh. Concat chạy hoàn toàn trên máy: không w…"
group: "Sáng tạo & Media"
field: "Video & Hoạt hình"
job: "Điều khiển trình chỉnh sửa video Concat bằng lệnh để dựng video tự động"
region: "Toàn cầu"
language: "en"
source_url: "https://github.com/jub0t/Concat/blob/main/.claude/skills/run-concat/SKILL.md"
origin: "custom"
market_id: 761
vault_id: 758
status: live
has_content: true
---

# run-concat

## Công việc

Điều khiển trình chỉnh sửa video Concat bằng lệnh để dựng video tự động

## Mô tả

Skill lái trình chỉnh sửa video mã nguồn mở Concat qua MCP server và JSON-RPC API: tìm tư liệu, cắt ghép, tạo phụ đề rồi xuất thành phẩm — chỉ cần một câu lệnh. Concat chạy hoàn toàn trên máy: không watermark, không tài khoản, không đăng ký, xuất tới 4K.

## Điểm mạnh

- Một câu lệnh dựng được video hoàn chỉnh tới 4K
- Chạy 100% trên máy, không tải video lên mạng
- Có MCP server và JSON-RPC API để agent điều khiển

## Từ khóa

video, Concat, CapCut, dựng video, MCP

## Đầu vào

Câu lệnh mô tả video cần dựng + tư liệu (video, ảnh, âm thanh)

## Đầu ra

Video thành phẩm (tới 4K 60fps) + project Concat

## Giới hạn

Cần cài Concat trên máy (miễn phí, Windows/macOS/Linux/Android); model phụ đề/giọng nói tải một lần rồi chạy offline; đang beta nên vẫn có lỗi vặt

## Nguồn

https://github.com/jub0t/Concat/blob/main/.claude/skills/run-concat/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 04/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (5620 ký tự, kéo ngày 2026-12-03) — xem file source.md cùng thư mục.
