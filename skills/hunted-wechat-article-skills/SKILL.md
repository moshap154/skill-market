---
name: "wechat-article-skills"
description: "Trợ lý AI vận hành tài khoản công chúng WeChat (WeChat Official Account) theo quy trình đầy đủ bằng 9 skill phối hợp: chọn đề tài, viết bài, duyệt bài (từ nhạy cảm, lỗi chính tả, giọng AI),排版 (Markdow…"
group: "Nội dung & Viết lách"
field: "Viết & Giao tiếp"
job: "Làm trợ lý AI vận hành tài khoản công chúng WeChat từ chọn đề tới đăng bài"
region: "Trung Quốc"
language: "zh-CN"
source_url: "https://github.com/aiworkskills/wechat-article-skills"
origin: "hunted"
market_id: 871
vault_id: 878
status: live
has_content: true
---

# wechat-article-skills

## Công việc

Làm trợ lý AI vận hành tài khoản công chúng WeChat từ chọn đề tới đăng bài

## Mô tả

Trợ lý AI vận hành tài khoản công chúng WeChat (WeChat Official Account) theo quy trình đầy đủ bằng 9 skill phối hợp: chọn đề tài, viết bài, duyệt bài (từ nhạy cảm, lỗi chính tả, giọng AI),排版 (Markdown sang HTML WeChat, 8 mẫu nhân 3 phối màu và 9 thành phần bố cục),配图 (ảnh bìa 12 dạng và ảnh minh hoạ 8 dạng) rồi đưa vào hộp nháp để đăng. Chỉ cần nói một câu yêu cầu là AI làm toàn bộ; hỗ trợ OpenClaw, Claude Code, Cursor, Codex và nhiều model Trung Quốc (DeepSeek, Tongyi Qianwen, Kimi, Doubao, iFlytek Spark).

## Điểm mạnh

- Quy trình đầy đủ 9 skill: chọn đề, viết, duyệt,排版,配图 rồi đưa vào hộp nháp
- Mỗi bước dừng lại chờ người dùng xác nhận, cố ý không tự đăng; có cấu hình trực quan và gói cấu hình dùng lại được
- Hỗ trợ nhiều model Trung Quốc; API key và thông tin tài khoản WeChat chỉ lưu trên máy local, không tải lên server

## Từ khóa

wechat-article-skills, 微信公众号, vận hành tài khoản WeChat, viết bằng AI, 排版 WeChat, ảnh bìa, hộp nháp

## Đầu vào

Một câu yêu cầu (ví dụ viết bài về kỹ thuật prompt AI), cấu hình tài khoản/văn phong, API key của model viết và vẽ

## Đầu ra

3–5 thẻ đề tài, bản thảo theo văn phong, báo cáo duyệt bài, HTML排版 WeChat, ảnh bìa và ảnh minh hoạ, bài trong hộp nháp

## Giới hạn

Cần Python 3.10+ (và PyYAML; Pillow tuỳ chọn cho nén/cắt ảnh); không dùng cho đăng tự động không người giám sát — mọi bước đều cần xác nhận; chất lượng配图 phụ thuộc model hình ảnh được cấu hình.

## Nguồn

https://github.com/aiworkskills/wechat-article-skills

## Ghi chú

- Tình trạng link: Kiểm tra 12/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (14824 ký tự, kéo ngày 2026-12-07) — xem file source.md cùng thư mục.
