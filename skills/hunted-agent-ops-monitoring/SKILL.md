---
name: "agent-ops-monitoring"
description: "Skill áp dụng thực hành SRE cho AI agent đang chạy production: ghi log đầy đủ mỗi lượt chạy (trace ID, input, output, tool call, phiên bản model/prompt, token/chi phí, độ trễ), định nghĩa chỉ số chất …"
group: "Kỹ thuật & Code"
field: "AI Agent & Quy trình"
job: "Giám sát AI agent đã vận hành thật: ghi log, đo chất lượng, cảnh báo trôi lệch và chi phí, xử lý sự cố và rollback."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/datasets/deciqAI/knowledge-skills/resolve/main/agent-ops-monitoring/SKILL.md"
origin: "hunted"
market_id: 763
vault_id: 763
status: live
has_content: true
---

# agent-ops-monitoring

## Công việc

Giám sát AI agent đã vận hành thật: ghi log, đo chất lượng, cảnh báo trôi lệch và chi phí, xử lý sự cố và rollback.

## Mô tả

Skill áp dụng thực hành SRE cho AI agent đang chạy production: ghi log đầy đủ mỗi lượt chạy (trace ID, input, output, tool call, phiên bản model/prompt, token/chi phí, độ trễ), định nghĩa chỉ số chất lượng (tỷ lệ thành công, tỷ lệ bị sửa/từ chối, khiếu nại, lỗi tool call) và lấy mẫu ngẫu nhiên để người chấm điểm, đặt cảnh báo khi chất lượng trôi khỏi baseline 4 tuần hoặc chi phí vượt ngưỡng, chuẩn bị xử lý sự cố theo mức độ nghiêm trọng kèm rollback một bước về phiên bản model/prompt cũ, đưa ca rủi ro cao vào hàng đợi người xử lý, và họp rà soát hàng tuần. Dẫn chứng vụ OpenAI rollback GPT-4o tháng 4/2025 dù đã qua eval offline và A/B test.

## Điểm mạnh

- Quy trình 7 bước hoàn chỉnh từ logging tới weekly review, mỗi bước có gate dừng rõ ràng
- Nhấn mạnh lấy mẫu ngẫu nhiên thay vì chỉ xem khiếu nại (mẫu khiếu nại bị lệch và đến muộn)
- Yêu cầu rollback phải diễn tập trước và mọi cảnh báo phải có người nhận cụ thể

## Từ khóa

agent ops, monitoring, SRE, giám sát AI agent, rollback, observability

## Đầu vào

Mô tả agent đang chạy, lưu lượng chạy mỗi ngày, log/lượt chạy hiện có, ngưỡng chi phí và chất lượng

## Đầu ra

Runbook vận hành agent một trang: trường log, chỉ số chất lượng + tỷ lệ lấy mẫu, cảnh báo, quy trình sự cố và rollback, lịch họp rà soát hàng tuần

## Giới hạn

Skill thuộc hệ sinh thái Hugging Face (dataset deciqAI/knowledge-skills, giấy phép MIT), là skill kiến thức dạng văn bản — không tự kết nối hệ thống log hay gửi cảnh báo. Chỉ áp dụng cho agent đã launch và có lưu lượng thật, không dùng cho thử nghiệm cá nhân.

## Nguồn

https://huggingface.co/datasets/deciqAI/knowledge-skills/resolve/main/agent-ops-monitoring/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 08/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (8357 ký tự, kéo ngày 2026-12-04) — xem file source.md cùng thư mục.
