---
name: "baoyu-wechat-summary"
description: "Skill tóm tắt tin nổi bật của nhóm chat WeChat thành bản tin (digest) có cấu trúc: trích xuất chủ đề, trích dẫn và thống kê từ tin nhắn nhóm bằng công cụ wx-cli. Duy trì lịch sử từng nhóm, hồ sơ từng …"
group: "Nội dung & Viết lách"
field: "Viết & Giao tiếp"
job: "Tóm tắt tin nổi bật của nhóm chat WeChat thành bản tin có chủ đề, trích dẫn và thống kê."
region: "Trung Quốc"
language: "en"
source_url: "https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-wechat-summary/SKILL.md"
origin: "archived"
market_id: 606
vault_id: 606
status: archived
has_content: true
---

# baoyu-wechat-summary

## Công việc

Tóm tắt tin nổi bật của nhóm chat WeChat thành bản tin có chủ đề, trích dẫn và thống kê.

## Mô tả

Skill tóm tắt tin nổi bật của nhóm chat WeChat thành bản tin (digest) có cấu trúc: trích xuất chủ đề, trích dẫn và thống kê từ tin nhắn nhóm bằng công cụ wx-cli. Duy trì lịch sử từng nhóm, hồ sơ từng người dùng và bộ nhớ sự thật từng nhóm qua các lần chạy. Hỗ trợ tóm tắt tăng dần (từ lần digest trước), bản thường và bản roast 毒舌 (châm biếm), và trả lời câu hỏi @bot trong nhóm.

## Điểm mạnh

- Có bộ nhớ sự thật từng nhóm và hồ sơ từng người, càng dùng càng hiểu nhóm
- Chế độ tăng dần không tóm tắt trùng tin đã tóm tắt
- Có cả bản thường và bản roast 毒舌, kèm bảng xếp hạng tin nhắn

## Từ khóa

WeChat, 微信, group chat, tóm tắt nhóm chat, digest, chat summary

## Đầu vào

Tên nhóm WeChat và khoảng thời gian (ví dụ '最近 1 天', '最近 7 天'); cần wx-cli và WeChat 4.x đã đăng nhập trên macOS

## Đầu ra

Bản tin digest có cấu trúc: chủ đề, trích dẫn, thống kê, bảng xếp hạng và hồ sơ người dùng

## Giới hạn

Chỉ chạy trên macOS với WeChat 4.x đã đăng nhập và cần cài wx-cli (npm install -g @jackwener/wx-cli); chỉ đọc được nhóm chat mà tài khoản WeChat đó tham gia

## Nguồn

https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-wechat-summary/SKILL.md

## Ghi chú

- Tình trạng link: Tự lưu trữ ngày 29/11/2026: link nguồn lỗi 2 lần kiểm liên tiếp (Link nguồn trả mã 503.)
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (25565 ký tự, kéo ngày 2026-11-28) — xem file source.md cùng thư mục.
