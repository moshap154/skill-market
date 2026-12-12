---
name: "baoyu-xhs-images"
description: "Skill tạo chuỗi thẻ ảnh infographic từ nội dung bài viết, phục vụ đăng Tiểu Hồng Thư (小红书) và WeChat 图文. Hệ thống 3 chiều Style × Layout × Palette: 12 phong cách (cute, fresh, warm, bold, minimal, ret…"
group: "Sáng tạo & Media"
field: "Thiết kế & Media"
job: "Tạo bộ thẻ ảnh infographic 1–10 ảnh phong cách hoạt hình cho bài đăng Tiểu Hồng Thư (小红书)."
region: "Trung Quốc"
language: "en"
source_url: "https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-xhs-images/SKILL.md"
origin: "hunted"
market_id: 589
vault_id: 589
status: live
has_content: true
---

# baoyu-xhs-images

## Công việc

Tạo bộ thẻ ảnh infographic 1–10 ảnh phong cách hoạt hình cho bài đăng Tiểu Hồng Thư (小红书).

## Mô tả

Skill tạo chuỗi thẻ ảnh infographic từ nội dung bài viết, phục vụ đăng Tiểu Hồng Thư (小红书) và WeChat 图文. Hệ thống 3 chiều Style × Layout × Palette: 12 phong cách (cute, fresh, warm, bold, minimal, retro, pop, notion, chalkboard, study-notes, screen-print, sketch-notes), 8 bố cục (sparse, balanced, dense, list, comparison, flow, mindmap, quadrant), 3 bảng màu ghi đè (macaron, warm, neon), kèm 26 preset theo kịch bản và 3 chiến lược dàn ý (kể chuyện, thông tin dày, hình ảnh làm chủ). Hỗ trợ ảnh tham chiếu làm neo cho ảnh đầu tiên, tạo hàng loạt tối đa 4 ảnh/lượt, chế độ --yes bỏ qua xác nhận.

## Điểm mạnh

- 12 phong cách × 8 bố cục × 3 bảng màu, tổ hợp tự do theo nội dung
- Tự chọn phong cách/bố cục theo tín hiệu nội dung, có 26 preset theo kịch bản
- Chuỗi neo ảnh 1: ảnh đầu làm chuẩn tham chiếu cho các ảnh sau, giữ nhất quán cả bộ

## Từ khóa

小红书, xiaohongshu, image cards, thẻ ảnh, infographic, social media

## Đầu vào

File bài viết .md hoặc chuỗi chủ đề trực tiếp; tùy chọn --style, --layout, --palette, --preset, --ref (ảnh tham chiếu), --yes

## Đầu ra

Bộ 1–10 ảnh thẻ PNG trong thư mục image-cards/<slug>/ kèm file phân tích, dàn ý và prompt từng ảnh (thư mục prompts/)

## Giới hạn

Chỉ tạo ảnh raster, không thay thế bằng SVG/HTML/CSS; không vá chữ trên ảnh đã tạo bằng công cụ ngoài — sai chữ phải tạo lại; mặc định hỏi xác nhận trước khi tạo; cần có backend tạo ảnh (baoyu-image-gen hoặc công cụ native của agent)

## Nguồn

https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-xhs-images/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 12/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (22915 ký tự, kéo ngày 2026-11-28) — xem file source.md cùng thư mục.
