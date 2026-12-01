---
name: "handoff-protocol"
description: "Skill định nghĩa hợp đồng di động cho việc giao việc giữa các agent: chọn subagent có giới hạn (bounded_subagent) hoặc task độc lập có thể tiếp tục (independent_task), gửi gói dispatch 4 phần, yêu cầu…"
group: "Kỹ thuật & Code"
field: "Quy trình & kỷ luật agent"
job: "Áp dụng giao thức bàn giao và lưu trữ bền vững công việc giữa nhiều agent với gói tin, biên nhận và kiểm chứng bằng chứng."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/datasets/LucioLiu/handoff-protocol/resolve/main/SKILL.md"
origin: "hunted"
market_id: 705
vault_id: 705
status: live
has_content: true
---

# handoff-protocol

## Công việc

Áp dụng giao thức bàn giao và lưu trữ bền vững công việc giữa nhiều agent với gói tin, biên nhận và kiểm chứng bằng chứng.

## Mô tả

Skill định nghĩa hợp đồng di động cho việc giao việc giữa các agent: chọn subagent có giới hạn (bounded_subagent) hoặc task độc lập có thể tiếp tục (independent_task), gửi gói dispatch 4 phần, yêu cầu biên nhận trả về và biên nhận đóng việc kèm bằng chứng, kiểm chứng ghi bền vững từ thư mục gốc có thẩm quyền bằng evidence_nonce/evidence_anchor, tuần tự hóa cập nhật bảng trung tâm, và hạ cấp trung thực khi adapter của host không có. Kèm schema JSON kiểm tra bằng máy trong contracts/ và bộ đánh giá trong evals/. Chỉ là kỷ luật tài liệu, không kèm runtime sinh agent, registry hay inbox.

## Điểm mạnh

- Ngăn agent tự nhận hoàn thành khi chưa có bằng chứng: mọi xác nhận phải đối chiếu file thật tại root có thẩm quyền
- Schema JSON chuẩn cho packet, persistence, dispatch, closure, return và parent-verification
- Cơ chế hạ cấp rõ ràng: không có adapter thì trả gói 'undelivered' thay vì giả lập kết quả

## Từ khóa

handoff-protocol, multi-agent, điều phối đa agent, bàn giao công việc, subagent, agent handoff

## Đầu vào

Mô tả công việc cần giao, lựa chọn chế độ thực thi (bounded_subagent/independent_task), khả năng adapter của host, thư mục gốc có thẩm quyền để ghi bền vững.

## Đầu ra

Gói dispatch 4 trường, biên nhận host, gói return 4 trường, dấu vết xác minh của parent; với công việc bền vững thêm 4 biên nhận đóng việc và 4 lần đọc lại kiểm chứng.

## Giới hạn

Chỉ là giao thức/kỷ luật tài liệu, không kèm runtime, registry hay inbox; cần cài cả thư mục skill (chỉ copy SKILL.md là thiếu references/schema); bản 1.3.0; giấy phép PolyForm Noncommercial 1.0.0 (chỉ dùng phi thương mại); thuộc hệ sinh thái Hugging Face.

## Nguồn

https://huggingface.co/datasets/LucioLiu/handoff-protocol/resolve/main/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 01/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (4740 ký tự, kéo ngày 2026-12-01) — xem file source.md cùng thư mục.
