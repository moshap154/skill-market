---
name: "baoyu-post-to-wechat"
description: "Skill đăng nội dung lên WeChat Official Account (微信公众号) với hai chế độ: 贴图 (nhiều ảnh kèm tiêu đề/nội dung ngắn, tối đa 9 ảnh) và 文章 (bài viết đầy đủ từ Markdown/HTML/văn bản thuần, có theme và màu). …"
group: "Tự động hoá ứng dụng"
field: "Ứng dụng phổ biến"
job: "Đăng bài lên tài khoản WeChat Official Account (微信公众号) qua API hoặc trình duyệt."
region: "Trung Quốc"
language: "en"
source_url: "https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-post-to-wechat/SKILL.md"
origin: "hunted"
market_id: 597
vault_id: 597
status: live
has_content: true
---

# baoyu-post-to-wechat

## Công việc

Đăng bài lên tài khoản WeChat Official Account (微信公众号) qua API hoặc trình duyệt.

## Mô tả

Skill đăng nội dung lên WeChat Official Account (微信公众号) với hai chế độ: 贴图 (nhiều ảnh kèm tiêu đề/nội dung ngắn, tối đa 9 ảnh) và 文章 (bài viết đầy đủ từ Markdown/HTML/văn bản thuần, có theme và màu). Ba phương thức đăng: API (khuyến nghị, nhanh), trình duyệt Chrome (chậm, quét mã QR đăng nhập) và Remote API (đi qua máy chủ có IP trong whitelist qua SSH SOCKS5). Hỗ trợ đa tài khoản, tự tạo tiêu đề/tóm tắt/ảnh bìa khi thiếu, và mặc định chuyển link ngoài trong Markdown thành chú thích cuối bài cho hợp định dạng WeChat.

## Điểm mạnh

- Cả 2 chế độ 贴图 và 文章, 3 phương thức đăng linh hoạt theo điều kiện IP
- Hỗ trợ đa tài khoản WeChat với cấu hình riêng từng tài khoản
- Tự tạo metadata thiếu và chuyển link ngoài thành chú thích cuối bài đúng chuẩn WeChat

## Từ khóa

WeChat, 微信公众号, 公众号, post to wechat, đăng bài WeChat

## Đầu vào

File Markdown/HTML hoặc văn bản thuần, ảnh; AppID/AppSecret WeChat (cho phương thức API, IP máy phải trong whitelist) hoặc phiên đăng nhập Chrome (cho phương thức trình duyệt); tùy chọn --theme, --color, --account

## Đầu ra

Bài nháp đã lưu vào WeChat Official Account (kèm media_id với phương thức API) hoặc nội dung đã điền sẵn trong trình duyệt

## Giới hạn

Phương thức API yêu cầu IP máy trong whitelist của WeChat và cần ảnh bìa; phương thức trình duyệt cần Chrome và quét mã QR đăng nhập lần đầu; AppSecret không được rời khỏi máy local (phương thức remote chỉ chuyển tiếp HTTPS qua SSH)

## Nguồn

https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-post-to-wechat/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 07/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (12654 ký tự, kéo ngày 2026-11-28) — xem file source.md cùng thư mục.
