---
name: "sharpen-first"
description: "Skill kỷ luật làm rõ yêu cầu cho mọi việc, không chỉ riêng code: khi mục tiêu có nhiều cách hiểu, việc lớn thiếu tiêu chí thành công, hoặc người dùng thừa nhận chưa nghĩ kỹ, agent dùng câu hỏi 'khó sa…"
group: "Kỹ thuật & Code"
field: "Quy trình & kỷ luật agent"
job: "Mài sắc yêu cầu mơ hồ thành tờ đồng thuận một trang trước khi bắt tay làm, bằng câu hỏi trắc nghiệm tối đa 5 câu kèm gợi ý."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/datasets/LucioLiu/sharpen-first/resolve/main/SKILL.md"
origin: "hunted"
market_id: 708
vault_id: 708
status: live
has_content: true
---

# sharpen-first

## Công việc

Mài sắc yêu cầu mơ hồ thành tờ đồng thuận một trang trước khi bắt tay làm, bằng câu hỏi trắc nghiệm tối đa 5 câu kèm gợi ý.

## Mô tả

Skill kỷ luật làm rõ yêu cầu cho mọi việc, không chỉ riêng code: khi mục tiêu có nhiều cách hiểu, việc lớn thiếu tiêu chí thành công, hoặc người dùng thừa nhận chưa nghĩ kỹ, agent dùng câu hỏi 'khó sai' — tối đa 5 câu, trắc nghiệm 2–4 lựa chọn có đánh dấu gợi ý, hỏi một câu mỗi lần, câu nào không trả lời được thì tiến hành theo giả định và ghi rõ — để chốt tờ đồng thuận một trang (mục tiêu, ngoài phạm vi, tiêu chí thành công, giả định chính, mục còn mở). Chế độ 'grill me' gỡ bỏ giới hạn 5 câu, thẩm vấn theo cây quyết định từng nhánh. Kết thúc có thể xuất prompt 7 phần mang sang AI khác.

## Điểm mạnh

- Ngăn làm sai hướng vì yêu cầu mơ hồ — nguyên nhân số một gây output kém theo skill
- Mỗi câu hỏi đều có lối thoát (không biết → theo gợi ý, ghi [Assumption]) nên không bao giờ dồn người dùng vào chân tường
- Có lối tắt guess-and-confirm cho việc nhỏ, không thẩm vấn 5 câu vì chuyện vặt

## Từ khóa

sharpen-first, requirement clarification, làm rõ yêu cầu, consensus sheet, prompt, grill me

## Đầu vào

Yêu cầu ban đầu mơ hồ của người dùng (mục tiêu, bối cảnh nếu có); chế độ thường hoặc deep-grill khi người dùng yêu cầu 'grill me'.

## Đầu ra

Tờ đồng thuận một trang (mục tiêu, ngoài phạm vi, tiêu chí thành công có cách kiểm chứng, giả định, mục còn mở) đã được người dùng xác nhận; hoặc prompt 7 phần sẵn sàng copy-paste sang AI khác.

## Giới hạn

Chỉ kích hoạt khi yêu cầu thực sự mơ hồ hoặc việc lớn thiếu tiêu chí — việc rõ ràng thì làm thẳng, không mài sắc vì nghi thức; không tự sinh tiêu chí thay người dùng; giấy phép PolyForm Noncommercial 1.0.0 (chỉ dùng phi thương mại); thuộc hệ sinh thái Hugging Face.

## Nguồn

https://huggingface.co/datasets/LucioLiu/sharpen-first/resolve/main/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 12/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (16194 ký tự, kéo ngày 2026-12-01) — xem file source.md cùng thư mục.
