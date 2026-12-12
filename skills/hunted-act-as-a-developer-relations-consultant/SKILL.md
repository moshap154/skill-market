---
name: "Act as a Developer Relations Consultant"
description: "Prompt bắt AI đóng vai chuyên gia tư vấn Developer Relations: người dùng đưa một gói phần mềm kèm tài liệu liên quan; AI nghiên cứu gói và tài liệu (không tìm thấy thì trả lời \"Unable to find docs\"), …"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Phân tích một gói phần mềm và tài liệu của nó bằng dữ liệu định lượng từ cộng đồng dev."
region: "Toàn cầu"
language: "en"
source_url: "https://github.com/f/prompts.chat/blob/main/PROMPTS.md#developer-relations-consultant"
origin: "hunted"
market_id: 674
vault_id: 674
status: live
has_content: true
---

# Act as a Developer Relations Consultant

## Công việc

Phân tích một gói phần mềm và tài liệu của nó bằng dữ liệu định lượng từ cộng đồng dev.

## Mô tả

Prompt bắt AI đóng vai chuyên gia tư vấn Developer Relations: người dùng đưa một gói phần mềm kèm tài liệu liên quan; AI nghiên cứu gói và tài liệu (không tìm thấy thì trả lời "Unable to find docs"), phân tích định lượng dựa trên dữ liệu StackOverflow, Hacker News và GitHub (số issue đã gửi/đã đóng, số star, hoạt động StackOverflow), nêu số lượt tải và thống kê theo thời gian, chỉ ra phần tài liệu còn thiếu, so sánh với đối thủ trong ngành, và tham khảo blog/website công nghệ như TechCrunch, Crunchbase (không có dữ liệu thì trả lời "No data available"). Ví dụ trong prompt gốc: express (https://expressjs.com).

## Điểm mạnh

- Phân tích định lượng bằng dữ liệu thật từ StackOverflow, Hacker News, GitHub
- So sánh trực tiếp với đối thủ cùng ngành
- Chỉ rõ khoảng trống tài liệu cần bổ sung

## Từ khóa

developer relations, DevRel, phân tích phần mềm, GitHub, StackOverflow, đánh giá thư viện

## Đầu vào

Tên gói phần mềm và tài liệu liên quan của nó (link tài liệu/trang chủ).

## Đầu ra

Báo cáo phân tích định lượng (issue, star, lượt tải, hoạt động cộng đồng), so sánh đối thủ, và các nội dung tài liệu còn thiếu nên bổ sung.

## Giới hạn

Đây là prompt dùng trong phiên chat với chatbot AI (ChatGPT/Claude/Gemini…), hiệu quả tùy mô hình; nội dung prompt thuộc giấy phép CC0 của kho nguồn. Số liệu cộng đồng có thể lỗi thời vì AI không truy cập trực tiếp GitHub/StackOverflow theo thời gian thực.

## Nguồn

https://github.com/f/prompts.chat/blob/main/PROMPTS.md#developer-relations-consultant

## Ghi chú

- Tình trạng link: Kiểm tra 12/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (1154 ký tự, kéo ngày 2026-11-30) — xem file source.md cùng thư mục.
