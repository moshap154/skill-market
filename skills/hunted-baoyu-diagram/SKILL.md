---
name: "baoyu-diagram"
description: "Skill tạo sơ đồ SVG sẵn sàng xuất bản từ tài liệu nguồn: sơ đồ luồng (flowchart), sơ đồ trình tự/giao thức (sequence), sơ đồ cấu trúc/kiến trúc (structural), sơ đồ minh họa trực quan (illustrative) và…"
group: "Sáng tạo & Media"
field: "Thiết kế & Media"
job: "Vẽ sơ đồ SVG chuẩn xuất bản (flowchart, sequence, kiến trúc...) từ chủ đề hoặc bài viết."
region: "Trung Quốc"
language: "en"
source_url: "https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-diagram/SKILL.md"
origin: "hunted"
market_id: 591
vault_id: 591
status: live
has_content: true
---

# baoyu-diagram

## Công việc

Vẽ sơ đồ SVG chuẩn xuất bản (flowchart, sequence, kiến trúc...) từ chủ đề hoặc bài viết.

## Mô tả

Skill tạo sơ đồ SVG sẵn sàng xuất bản từ tài liệu nguồn: sơ đồ luồng (flowchart), sơ đồ trình tự/giao thức (sequence), sơ đồ cấu trúc/kiến trúc (structural), sơ đồ minh họa trực quan (illustrative) và sơ đồ lớp (class). Phân tích tài liệu để gợi ý loại sơ đồ và cách chia nhỏ, xác nhận kế hoạch một lần rồi tạo toàn bộ. Claude viết trực tiếp mã SVG theo một design system thống nhất; file .svg tự chứa (embedded styles) và tự đổi dark-mode theo hệ thống.

## Điểm mạnh

- Không gọi model tạo ảnh — Claude viết tay mã SVG nên sơ đồ bám đúng design system
- File SVG tự chứa, hiển thị đúng cả sáng lẫn tối ở mọi nơi nhúng
- Tự gợi ý loại sơ đồ theo nhu cầu người đọc (quy trình/giao thức/kiến trúc/trực giác)

## Từ khóa

diagram, sơ đồ, SVG, flowchart, architecture, kiến trúc

## Đầu vào

Chuỗi chủ đề (ví dụ 'how JWT authentication works', '微服务架构') hoặc đường dẫn file bài viết; tùy chọn --type, --lang, --out

## Đầu ra

Một hoặc nhiều file .svg tự chứa, kèm dark-mode

## Giới hạn

Không phải skill tạo ảnh bằng model; chất lượng bố cục phụ thuộc vào khả năng tính toán layout tay của model; mỗi lần --out chỉ tạo đúng một sơ đồ tập trung vào khía cạnh quan trọng nhất

## Nguồn

https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-diagram/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 12/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (16106 ký tự, kéo ngày 2026-11-28) — xem file source.md cùng thư mục.
