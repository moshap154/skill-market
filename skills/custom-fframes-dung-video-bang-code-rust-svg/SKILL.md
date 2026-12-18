---
name: "fframes — dựng video bằng code Rust/SVG"
description: "Framework dựng video bằng code của dmtrKovalenko (MIT): mỗi khung hình là cây SVG do hàm Rust trả về qua macro svgr!, timeline khai báo trong code, preview thời gian thực, có sẵn skill cho agent. Đã c…"
group: "Sáng tạo & Media"
field: "Video & Hoạt hình"
job: "Render video/motion graphics chương trình hoá bằng Rust + SVG, thay Remotion, hợp AI agent viết cảnh"
region: "Toàn cầu"
language: "vi"
source_url: "https://github.com/dmtrKovalenko/fframes"
origin: "custom"
market_id: 896
vault_id: 897
status: live
has_content: true
---

# fframes — dựng video bằng code Rust/SVG

## Công việc

Render video/motion graphics chương trình hoá bằng Rust + SVG, thay Remotion, hợp AI agent viết cảnh

## Mô tả

Framework dựng video bằng code của dmtrKovalenko (MIT): mỗi khung hình là cây SVG do hàm Rust trả về qua macro svgr!, timeline khai báo trong code, preview thời gian thực, có sẵn skill cho agent. Đã cài và kiểm chứng trên máy ảo Linux của XU ngày 14/12/2026: dựng clip promo HomeTechVN dọc 1080x1920 30 giây, chữ tiếng Việt có dấu đúng với font Noto Sans nhúng kèm. Chi tiết cách cài, bài học và số đo nằm ở custom skill fframes-video trong workspace.

## Điểm mạnh

- Timeline khai báo trong code, AI agent sửa cảnh dễ, vòng lặp trích khung PNG kiểm tra nhanh
- Render thật trên VM không GPU (Vulkan phần mềm lavapipe): 900 khung 1080x1920 trong 100,7 giây
- Chữ tiếng Việt có dấu hiển thị đúng khi nhúng Noto Sans vào media/
- Giấy phép MIT, ví dụ sẵn captions/TikTok dọc/podcast/Lottie/shader/3D

## Từ khóa

fframes, video, motion graphics, rust, svg, remotion, render, promo

## Đầu vào

Kịch bản cảnh, chữ/màu thương hiệu, font có dấu, nhạc nền tuỳ chọn

## Đầu ra

File MP4 H.264 (dọc 1080x1920, ngang 1920x1080, vuông, UHD)

## Giới hạn

Build lần đầu trên VM mất 48 phút (biên dịch FFmpeg từ mã nguồn); VM không GPU phải cài mesa-vulkan-drivers cho lavapipe; Windows hỗ trợ yếu hơn Linux; tuyên bố nhanh hơn Remotion 30 lần là của tác giả, chưa kiểm chứng độc lập.

## Nguồn

https://github.com/dmtrKovalenko/fframes

## Ghi chú

- Tình trạng link: Kiểm tra 18/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (17693 ký tự, kéo ngày 2026-12-14) — xem file source.md cùng thư mục.
