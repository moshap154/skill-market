---
name: "muse-grok-x-search"
description: "Skill chuyên dụng bổ sung khả năng tìm kiếm X (Twitter) cho Muse — thứ mà tìm kiếm mạng xã hội tích hợp sẵn của Muse (Instagram, Facebook, Threads) không có. Skill gọi CLI của Grok Build (coding agent…"
group: "Dữ liệu & Phân tích"
field: "Tìm kiếm & Tin tức"
job: "Tìm kiếm bài đăng, phản hồi và trích dẫn trên X (Twitter) qua Grok Build"
region: "Toàn cầu"
language: "en"
source_url: "https://github.com/kgmkm/muse-grok-x-search/blob/main/SKILL.md"
origin: "imported"
market_id: 744
vault_id: 751
status: live
has_content: true
---

# muse-grok-x-search

## Công việc

Tìm kiếm bài đăng, phản hồi và trích dẫn trên X (Twitter) qua Grok Build

## Mô tả

Skill chuyên dụng bổ sung khả năng tìm kiếm X (Twitter) cho Muse — thứ mà tìm kiếm mạng xã hội tích hợp sẵn của Muse (Instagram, Facebook, Threads) không có. Skill gọi CLI của Grok Build (coding agent của xAI) và dùng công cụ x_search tích hợp sẵn của nó để tìm bài đăng công khai trên X: bài thịnh hành, trả lời và trích dẫn kèm ngày, tài khoản và URL. Chỉ đọc: prompt tìm kiếm cấm rõ mọi thao tác ghi như đăng bài, trả lời, thích, đăng lại hay theo dõi. Tác giả đã kiểm chứng đầu-cuối trong môi trường thật (đăng nhập device-code bằng tài khoản X Premium, một lần tìm kiếm mất khoảng 26 giây).

## Điểm mạnh

- Lấy phản hồi thật trên X kèm ngày, tài khoản và URL từng bài
- Chỉ đọc theo thiết kế: cấm đăng bài, thích, đăng lại và theo dõi
- Đã kiểm chứng đầu-cuối thật, không cần hợp đồng API riêng — chạy trong gói Grok Build sẵn có

## Từ khóa

X, Twitter, Grok, tìm kiếm X, mạng xã hội, phản hồi

## Đầu vào

Chủ đề, tên hoặc hashtag cần tìm trên X, kèm khoảng ngày khi cần tin mới; yêu cầu bằng lời nói thường

## Đầu ra

Danh sách bài đăng đại diện trên X, mỗi bài kèm ngày, tài khoản, tóm tắt ngắn và URL x.com trực tiếp; trả lời 'không tìm thấy' trung thực thay vì bịa bài đăng

## Giới hạn

Cần CLI Grok Build bản 1.x (bản 2.x 'unified' không hỗ trợ X search); cần gói SuperGrok/X Premium hoặc XAI_API_KEY; mỗi lần tìm tốn hạn mức gói Grok; kết quả là bản tóm tắt do Grok tạo nên cần đối chiếu bài gốc qua URL khi quyết định quan trọng; phiên đăng nhập hết hạn theo thời gian và phải đăng nhập lại bằng device-code

## Nguồn

https://github.com/kgmkm/muse-grok-x-search/blob/main/SKILL.md

## Ghi chú

- Tình trạng link: Link nguồn mở được ở lần kiểm khi nhập về.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (4790 ký tự, kéo ngày 2026-12-03) — xem file source.md cùng thư mục.
