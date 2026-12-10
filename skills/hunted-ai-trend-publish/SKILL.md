---
name: "ai-trend-publish"
description: "TrendPublish là hệ thống tự lưu trữ (self-hosted) tạo và phát hành nội dung AI hoàn toàn tự động: thu thập dữ liệu đa nguồn (Twitter/X, website, RSS), phân tích và xếp hạng bằng model AI (DeepSeek, To…"
group: "Tự động hoá ứng dụng"
field: "Ứng dụng phổ biến"
job: "Tự động tạo nội dung AI theo trend và phân phối lên 34 nền tảng"
region: "Trung Quốc"
language: "zh-CN"
source_url: "https://github.com/liyown/ai-trend-publish"
origin: "hunted"
market_id: 869
vault_id: 876
status: live
has_content: true
---

# ai-trend-publish

## Công việc

Tự động tạo nội dung AI theo trend và phân phối lên 34 nền tảng

## Mô tả

TrendPublish là hệ thống tự lưu trữ (self-hosted) tạo và phát hành nội dung AI hoàn toàn tự động: thu thập dữ liệu đa nguồn (Twitter/X, website, RSS), phân tích và xếp hạng bằng model AI (DeepSeek, Tongyi Qianwen, iFlytek…), viết bài có trích dẫn đối chiếu từng câu với nguồn gốc, rồi tự viết lại theo phong cách từng nền tảng và phân phối lên 34 kênh gồm 14 API chính thức (tài khoản công chúng WeChat, Zhihu, Bilibili, Ghost, WordPress…) và 20 kênh qua browser extension (Xiaohongshu, Douyin, Toutiao, Baijiahao…).

## Điểm mạnh

- Phủ 34 kênh, một bản thảo tự viết lại theo phong cách và định dạng từng nền tảng
- Chống bịa nguồn: đọc kỹ văn bản gốc, mọi trích dẫn đối chiếu từng câu với gốc, kèm chuẩn chống giọng văn AI
- An toàn tài khoản: cookie mã hoá AES-GCM-256 chỉ lưu trên máy local, kiểm tra ID tài khoản trước mỗi lần đăng để chống đăng nhầm; hỗ trợ đa tài khoản và chạy 24/7 bằng Docker/CLI

## Từ khóa

ai-trend-publish, TrendPublish, 微信公众号自动化, tự động hoá tài khoản WeChat, phân phối nội dung, đa nền tảng, viết bằng AI, tự lưu trữ

## Đầu vào

Nguồn tin (RSS, X/Twitter, web, PDF, video, bảng xếp hạng), cấu hình model, tài khoản các nền tảng

## Đầu ra

Bài viết có trích dẫn nguồn, đăng hoặc đẩy vào hộp nháp của tối đa 34 nền tảng theo lịch hẹn

## Giới hạn

Cần Node.js 20.11+ (khuyên dùng 22+), cần tự có API key của model và tài khoản từng nền tảng; kênh tài khoản công chúng WeChat nối trực tiếp có thể cần IP whitelist hoặc dùng Relay; bản v4 không tương thích dữ liệu v1–v3.

## Nguồn

https://github.com/liyown/ai-trend-publish

## Ghi chú

- Tình trạng link: Kiểm tra 10/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (16751 ký tự, kéo ngày 2026-12-07) — xem file source.md cùng thư mục.
