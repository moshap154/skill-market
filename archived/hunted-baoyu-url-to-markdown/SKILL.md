---
name: "baoyu-url-to-markdown"
description: "Skill lấy nội dung bất kỳ URL nào qua Chrome CDP rồi chuyển thành Markdown sạch. Lưu kèm bản snapshot HTML đã render, tự dùng bộ trích xuất dự phòng khi Defuddle thất bại. Hai chế độ: Auto (chụp ngay …"
group: "Tài liệu & Hồ sơ"
field: "Xử lý tài liệu"
job: "Lấy nội dung bất kỳ trang web nào qua Chrome rồi chuyển thành Markdown sạch."
region: "Trung Quốc"
language: "en"
source_url: "https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-url-to-markdown/SKILL.md"
origin: "archived"
market_id: 601
vault_id: 601
status: archived
has_content: true
---

# baoyu-url-to-markdown

## Công việc

Lấy nội dung bất kỳ trang web nào qua Chrome rồi chuyển thành Markdown sạch.

## Mô tả

Skill lấy nội dung bất kỳ URL nào qua Chrome CDP rồi chuyển thành Markdown sạch. Lưu kèm bản snapshot HTML đã render, tự dùng bộ trích xuất dự phòng khi Defuddle thất bại. Hai chế độ: Auto (chụp ngay khi trang tải xong, cho trang công khai) và Wait (--wait, chờ tín hiệu người dùng rồi mới chụp, cho trang cần đăng nhập hoặc nội dung động).

## Điểm mạnh

- Render bằng Chrome thật nên lấy được cả trang JS động
- Có bộ trích xuất dự phòng khi Defuddle thất bại
- Chế độ --wait xử lý được trang cần đăng nhập

## Từ khóa

URL to Markdown, web scraping, lấy nội dung web, Markdown, Chrome CDP

## Đầu vào

URL cần lấy; tùy chọn đường dẫn file đầu ra (-o), --wait, --timeout (mặc định 30000ms)

## Đầu ra

File Markdown sạch + file snapshot HTML đã render

## Giới hạn

Cần Chrome; trang cần đăng nhập phải dùng --wait và đăng nhập tay trước; trang chống bot hoặc yêu cầu xác minh có thể không lấy được

## Nguồn

https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-url-to-markdown/SKILL.md

## Ghi chú

- Tình trạng link: Tự lưu trữ ngày 29/11/2026: link nguồn lỗi 2 lần kiểm liên tiếp (Link nguồn trả mã 503.)
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (6170 ký tự, kéo ngày 2026-11-28) — xem file source.md cùng thư mục.
