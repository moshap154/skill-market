---
name: "token-saver"
description: "Skill token-saver của Lucio Liu: trước khi điều phối bất kỳ subagent, workflow agent hay bản sao nào, skill lọc các model được phép theo độ nhạy cảm dữ liệu, rồi tự chọn trong số các model thực sự có …"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Tự động chọn model rẻ nhất đủ năng lực cho mỗi lần điều phối subagent, tránh dùng model đắt cho việc đơn giản."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/datasets/LucioLiu/agent-skills/resolve/main/token-saver/SKILL.md"
origin: "hunted"
market_id: 648
vault_id: 648
status: live
has_content: true
---

# token-saver

## Công việc

Tự động chọn model rẻ nhất đủ năng lực cho mỗi lần điều phối subagent, tránh dùng model đắt cho việc đơn giản.

## Mô tả

Skill token-saver của Lucio Liu: trước khi điều phối bất kỳ subagent, workflow agent hay bản sao nào, skill lọc các model được phép theo độ nhạy cảm dữ liệu, rồi tự chọn trong số các model thực sự có sẵn trong môi trường hiện tại theo năng lực mà nhiệm vụ cần — không bao giờ để năng lực đắt đỏ làm việc thực thi đơn giản. Hỗ trợ leo thang theo tầng (cascading escalation) cho nhiệm vụ kiểm chứng được bằng máy và phản hồi chi phí sau mỗi lần chạy, ghi một ROUTE_DECISION cho mỗi lần điều phối. Trung lập nhà cung cấp và tên model. Dùng khi điều phối subagent, chọn có nên chỉ định model hay không, tách việc theo độ mạnh suy luận, định tuyến nhiệm vụ chạm dữ liệu nhạy cảm, hoặc quyết định có thử lại nhiệm vụ thất bại trên tầng mạnh hơn không.

## Điểm mạnh

- Tiết kiệm chi phí thật: lọc theo độ nhạy cảm dữ liệu rồi chọn model rẻ nhất đủ năng lực, trung lập nhà cung cấp
- Leo thang theo tầng cho nhiệm vụ kiểm chứng được bằng máy + phản hồi chi phí sau chạy, có log ROUTE_DECISION
- Có bản tiếng Trung (SKILL.zh-CN.md) và SOP kèm theo, dùng được đa môi trường

## Từ khóa

token saver, tiết kiệm token, model routing, chọn model, subagent, chi phí AI, cost optimization

## Đầu vào

Nhiệm vụ cần điều phối, độ nhạy cảm dữ liệu, danh sách model có sẵn trong môi trường

## Đầu ra

Quyết định định tuyến model (ROUTE_DECISION) cho lần điều phối, kèm log chi phí sau chạy

## Giới hạn

Skill thuộc hệ sinh thái Hugging Face (dataset LucioLiu/agent-skills, giấy phép PolyForm Noncommercial 1.0.0 — chỉ dùng phi thương mại). Nếu host không thể cố định model thì kế thừa và đánh dấu rõ INHERIT_ONLY. Hiệu quả phụ thuộc model thực sự có sẵn trong môi trường.

## Nguồn

https://huggingface.co/datasets/LucioLiu/agent-skills/resolve/main/token-saver/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 06/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (10686 ký tự, kéo ngày 2026-11-29) — xem file source.md cùng thư mục.
