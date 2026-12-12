---
name: "openclaw-wechat"
description: "Plugin kênh WeChat cho OpenClaw, giúp OpenClaw kết nối ổn định với tài khoản WeChat cá nhân của người dùng. Sau khi đăng nhập bằng cách quét mã QR, OpenClaw có thể nhận và gửi tin nhắn riêng lẫn tin n…"
group: "Tự động hoá ứng dụng"
field: "Giao tiếp"
job: "Nối tài khoản WeChat cá nhân vào OpenClaw để nhận và trả lời tin nhắn"
region: "Trung Quốc"
language: "zh-CN"
source_url: "https://github.com/freestylefly/openclaw-wechat"
origin: "hunted"
market_id: 870
vault_id: 877
status: live
has_content: true
---

# openclaw-wechat

## Công việc

Nối tài khoản WeChat cá nhân vào OpenClaw để nhận và trả lời tin nhắn

## Mô tả

Plugin kênh WeChat cho OpenClaw, giúp OpenClaw kết nối ổn định với tài khoản WeChat cá nhân của người dùng. Sau khi đăng nhập bằng cách quét mã QR, OpenClaw có thể nhận và gửi tin nhắn riêng lẫn tin nhắn nhóm, cả văn bản và hình ảnh; hỗ trợ đa tài khoản. Tài liệu có cả tiếng Anh và tiếng Trung, cấu hình rõ ràng (apiKey, proxyUrl, webhook host/port).

## Điểm mạnh

- Đưa tài khoản WeChat cá nhân thật thành kênh của OpenClaw: nhận/gửi tin nhắn riêng và nhóm, văn bản và hình ảnh
- Đăng nhập bằng quét mã QR, hỗ trợ đa tài khoản
- Tài liệu tiếng Anh và tiếng Trung, cấu hình rõ ràng

## Từ khóa

openclaw-wechat, OpenClaw, 微信, plugin WeChat, WeChat cá nhân, đăng nhập quét mã, đa tài khoản

## Đầu vào

API key (mua từ bên cung cấp dịch vụ của plugin), địa chỉ proxy server, webhook host/port, tài khoản WeChat quét mã QR

## Đầu ra

OpenClaw nhận và trả lời tin nhắn WeChat (riêng và nhóm, text và ảnh)

## Giới hạn

Bắt buộc cần API key trả phí từ bên cung cấp dịch vụ của dự án và một proxy server tự vận hành; cần mở webhook port ra Internet nếu triển khai trên cloud; README ghi rõ chỉ dùng cho học tập/nghiên cứu, tự chịu trách nhiệm nếu dùng sai mục đích; repo còn ít commit.

## Nguồn

https://github.com/freestylefly/openclaw-wechat

## Ghi chú

- Tình trạng link: Kiểm tra 12/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (3954 ký tự, kéo ngày 2026-12-07) — xem file source.md cùng thư mục.
