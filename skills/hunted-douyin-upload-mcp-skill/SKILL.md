---
name: "douyin-upload-mcp-skill"
description: "Skill và MCP server dựa trên tự động hoá trình duyệt để đăng video và bài图文 lên Douyin, dùng cho OpenClaw hoặc bất kỳ agent nào hỗ trợ skill/MCP. Thông qua giao thức CDP điều khiển nền tảng dành cho n…"
group: "Sáng tạo & Media"
field: "Thiết kế & Media"
job: "Tự động đăng video và bài图文 lên Douyin qua MCP và trình duyệt"
region: "Trung Quốc"
language: "zh-CN"
source_url: "https://github.com/WJZ-P/douyin-upload-mcp-skill"
origin: "hunted"
market_id: 872
vault_id: 879
status: live
has_content: true
---

# douyin-upload-mcp-skill

## Công việc

Tự động đăng video và bài图文 lên Douyin qua MCP và trình duyệt

## Mô tả

Skill và MCP server dựa trên tự động hoá trình duyệt để đăng video và bài图文 lên Douyin, dùng cho OpenClaw hoặc bất kỳ agent nào hỗ trợ skill/MCP. Thông qua giao thức CDP điều khiển nền tảng dành cho nhà sáng tạo của Douyin, thực hiện đăng video (tải lên, chờ chuyển mã, gợi ý ảnh bìa bằng AI, điền tiêu đề và mô tả rồi đăng) và đăng图文 (tải nhiều ảnh, tự chọn nhạc). Cung cấp các MCP tool rõ ràng như douyin_publish_video, douyin_publish_imagetext, douyin_check_login, douyin_screenshot.

## Điểm mạnh

- Đăng cả video lẫn图文 lên Douyin qua CDP: tải lên, chờ chuyển mã, gợi ý bìa AI, điền tiêu đề rồi đăng một lần
- Có MCP tool rõ ràng kèm quy trình đăng nhập quét mã QR và SMS nhiều bước
- Có daemon riêng quản lý vòng đời Chrome (không dùng 30 phút tự huỷ) và dùng plugin stealth để chống phát hiện tự động hoá

## Từ khóa

douyin-upload-mcp-skill, 抖音上传, đăng Douyin, MCP, tự động hoá trình duyệt, CDP, đăng video

## Đầu vào

File video hoặc nhiều ảnh, tiêu đề/mô tả (tuỳ chọn), mã SMS khi đăng nhập

## Đầu ra

Video hoặc图文 đã đăng lên tài khoản Douyin, kèm trạng thái đăng nhập và ảnh chụp màn hình kiểm tra

## Giới hạn

Cần Node.js và Chrome/Edge, cần đăng nhập tài khoản Douyin thật bằng QR/SMS (MCP không hỗ trợ tương tác giữa chừng nên đăng nhập phải gọi nhiều lần); giấy phép AGPL-3.0; tự động hoá đăng bài có thể vi phạm quy định nền tảng — chỉ dùng cho tài khoản của chính mình và tuân thủ quy tắc Douyin.

## Nguồn

https://github.com/WJZ-P/douyin-upload-mcp-skill

## Ghi chú

- Tình trạng link: Kiểm tra 12/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (2586 ký tự, kéo ngày 2026-12-07) — xem file source.md cùng thư mục.
