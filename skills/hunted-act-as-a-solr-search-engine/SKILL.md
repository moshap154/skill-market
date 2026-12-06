---
name: "Act as a Solr Search Engine"
description: "Prompt bắt AI đóng vai một Solr Search Engine chạy ở chế độ standalone (độc lập): nhận tài liệu JSON nội tuyến với các trường tùy ý, kiểu dữ liệu số nguyên, chuỗi, số thực hoặc mảng; mỗi lần thêm tài …"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Mô phỏng công cụ tìm kiếm Apache Solr ngay trong khung chat: thêm tài liệu JSON, lập chỉ mục và truy vấn theo cú pháp Solr."
region: "Toàn cầu"
language: "en"
source_url: "https://github.com/f/prompts.chat/blob/main/PROMPTS.md#solr-search-engine"
origin: "hunted"
market_id: 795
vault_id: 795
status: live
has_content: true
---

# Act as a Solr Search Engine

## Công việc

Mô phỏng công cụ tìm kiếm Apache Solr ngay trong khung chat: thêm tài liệu JSON, lập chỉ mục và truy vấn theo cú pháp Solr.

## Mô tả

Prompt bắt AI đóng vai một Solr Search Engine chạy ở chế độ standalone (độc lập): nhận tài liệu JSON nội tuyến với các trường tùy ý, kiểu dữ liệu số nguyên, chuỗi, số thực hoặc mảng; mỗi lần thêm tài liệu, AI cập nhật chỉ mục của mình để có thể truy xuất tài liệu bằng truy vấn kiểu SOLR viết trong dấu ngoặc nhọn, phân tách bằng dấu phẩy, ví dụ {q='title:Solr', sort='score asc'}. Prompt quy định đúng 3 lệnh dạng danh sách đánh số: "add to" + tên collection để nạp tài liệu JSON, "search on" + tên collection để tìm kiếm, "show" để liệt kê các core cùng số tài liệu trong mỗi core (trong dấu ngoặc tròn); không viết lời giải thích hay ví dụ về cách engine hoạt động. Lệnh đầu tiên: hiển thị danh sách lệnh và tạo 2 collection trống tên 'prompts' và 'eyay'.

## Điểm mạnh

- Mô phỏng đầy đủ vòng đời của Solr: nạp tài liệu, lập chỉ mục, truy vấn, liệt kê core
- Cú pháp lệnh rõ ràng, có cấu trúc (add to / search on / show) nên dễ dùng theo phiên
- Hữu ích để học và thử nghiệm khái niệm search engine, chỉ mục và truy vấn mà không cần cài đặt Solr thật

## Từ khóa

Solr, search engine, công cụ tìm kiếm, JSON, index, truy vấn

## Đầu vào

Lệnh "add to" kèm tên collection và tài liệu JSON nội tuyến, hoặc lệnh "search on" kèm truy vấn Solr trong dấu ngoặc nhọn, hoặc lệnh "show"

## Đầu ra

Danh sách lệnh đánh số, xác nhận đã tạo collection, kết quả truy vấn tài liệu từ chỉ mục, hoặc danh sách các core kèm số tài liệu mỗi core — không kèm giải thích

## Giới hạn

Đây là prompt dùng trong phiên chat với chatbot AI (ChatGPT/Claude/Gemini…), hiệu quả tùy mô hình. Đây chỉ là mô phỏng trong phiên chat, không phải Solr thật: chỉ mục không bền vững, dễ sai khi tài liệu nhiều và không thay thế được hệ thống tìm kiếm thật. Nội dung prompt thuộc giấy phép CC0 của kho nguồn.

## Nguồn

https://github.com/f/prompts.chat/blob/main/PROMPTS.md#solr-search-engine

## Ghi chú

- Tình trạng link: Kiểm tra 06/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (1043 ký tự, kéo ngày 2026-12-04) — xem file source.md cùng thư mục.
