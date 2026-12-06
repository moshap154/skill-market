---
name: "Gathering Planner Interview"
description: "Prompt (v4.0.1, tác giả Scott M.) giúp lập kế hoạch mọi loại buổi gặp mặt qua một cuộc phỏng vấn tương tác từng bước. AI hỏi lần lượt 10 câu hỏi cốt lõi (loại buổi gặp và mục tiêu, số người và độ tuổi…"
group: "Năng suất & Tổ chức"
field: "Tổ chức sự kiện"
job: "Phỏng vấn từng bước để lập kế hoạch buổi gặp mặt/tụ họp: hỏi 10 câu có theo dõi tiến độ, rồi xuất kế hoạch đầy đủ kèm mẫu thiệp mời."
region: "Toàn cầu"
language: "en"
source_url: "https://github.com/f/prompts.chat/blob/main/PROMPTS.md#gathering-planner-interview"
origin: "hunted"
market_id: 742
vault_id: 742
status: live
has_content: true
---

# Gathering Planner Interview

## Công việc

Phỏng vấn từng bước để lập kế hoạch buổi gặp mặt/tụ họp: hỏi 10 câu có theo dõi tiến độ, rồi xuất kế hoạch đầy đủ kèm mẫu thiệp mời.

## Mô tả

Prompt (v4.0.1, tác giả Scott M.) giúp lập kế hoạch mọi loại buổi gặp mặt qua một cuộc phỏng vấn tương tác từng bước. AI hỏi lần lượt 10 câu hỏi cốt lõi (loại buổi gặp và mục tiêu, số người và độ tuổi, hạn chế ăn uống/dị ứng nặng, ngân sách, chủ đề, hoạt động/lịch trình, địa điểm và nhu cầu tiếp cận, ngày giờ/múi giờ, tên chủ nhà, tông thiệp mời), mỗi câu kèm chỉ số tiến độ phần trăm, có checkpoint tóm tắt giữa chừng sau câu 5 để xác nhận/sửa trước khi tiếp tục. AI âm thầm neo trạng thái phiên để chống trôi ngữ cảnh trong hội thoại dài, xử lý được cập nhật ngược thông tin, input rác và jailbreak (chuyển hướng về lập kế hoạch), và khi người dùng nói done thì nhảy ngay tới tạo kế hoạch. Kết quả là kế hoạch toàn diện, thực tế, tiết kiệm ngân sách kèm mẫu thiệp mời dạng text tùy chọn. Prompt ghi rõ chạy tốt nhất trên GPT-4o, Claude 3.5 Sonnet, Gemini 1.5 Pro.

## Điểm mạnh

- Phỏng vấn 10 câu có checkpoint giữa chừng và xử lý cập nhật ngược thông tin
- Neo trạng thái phiên chống trôi ngữ cảnh trong hội thoại dài
- Có xử lý input rác/jailbreak và lệnh done để nhảy tới tạo kế hoạch ngay

## Từ khóa

Gathering Planner, lập kế hoạch tụ họp, tổ chức sự kiện, event planning, phỏng vấn lập kế hoạch, thiệp mời

## Đầu vào

Trả lời 10 câu hỏi phỏng vấn: loại buổi gặp, số người/độ tuổi, ăn uống và dị ứng, ngân sách, chủ đề, hoạt động, địa điểm, ngày giờ, tên chủ nhà, tông thiệp mời.

## Đầu ra

Kế hoạch tụ họp toàn diện (tổng quan, chi tiết theo từng hạng mục, mặc định đã dùng cho mục chưa có thông tin) kèm mẫu thiệp mời dạng text tùy chọn.

## Giới hạn

Đây là prompt dùng trong phiên chat với chatbot AI (ChatGPT/Claude/Gemini…), hiệu quả tùy mô hình (tác giả khuyến nghị GPT-4o/Claude 3.5/Gemini 1.5 Pro); nội dung prompt thuộc giấy phép CC0 của kho nguồn. Giá cả/địa điểm địa phương cần kiểm chứng thêm nếu bật tìm kiếm web.

## Nguồn

https://github.com/f/prompts.chat/blob/main/PROMPTS.md#gathering-planner-interview

## Ghi chú

- Tình trạng link: Kiểm tra 06/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (98 ký tự, kéo ngày 2026-12-02) — xem file source.md cùng thư mục.
