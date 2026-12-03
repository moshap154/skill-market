---
name: "knock-knock"
description: "Skill kỷ luật thông báo agent → người: chỉ thông báo khi có trạng thái nhiệm vụ có thẩm quyền (completed), chặn thông báo khi trạng thái chưa rõ (task_state_unknown), tóm tắt ngắn gọn đã khử thông tin…"
group: "Kỹ thuật & Code"
field: "Quy trình & kỷ luật agent"
job: "Quyết định agent có nên gửi thông báo cho người dùng hay không, dựa trên trạng thái nhiệm vụ có thẩm quyền, kèm chống spam và khử nhạy cảm."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/datasets/LucioLiu/knock-knock/resolve/main/SKILL.md"
origin: "hunted"
market_id: 706
vault_id: 706
status: live
has_content: true
---

# knock-knock

## Công việc

Quyết định agent có nên gửi thông báo cho người dùng hay không, dựa trên trạng thái nhiệm vụ có thẩm quyền, kèm chống spam và khử nhạy cảm.

## Mô tả

Skill kỷ luật thông báo agent → người: chỉ thông báo khi có trạng thái nhiệm vụ có thẩm quyền (completed), chặn thông báo khi trạng thái chưa rõ (task_state_unknown), tóm tắt ngắn gọn đã khử thông tin nhạy cảm, chống trùng lặp, và tách lỗi gửi thông báo khỏi kết quả nhiệm vụ chính. Không tự gửi HTTP, không tự cấu hình hook hay quản lý secret; cần adapter trạng thái nhiệm vụ, sender và kênh từ bên ngoài. Kèm ví dụ tham chiếu sender ntfy chạy trên Windows.

## Điểm mạnh

- Ngăn thông báo sai: sự kiện kết thúc lượt hay văn bản có vẻ hoàn thành không được coi là bằng chứng hoàn thành
- Lỗi gửi thông báo không làm hỏng nhiệm vụ chính
- Không bao giờ đưa secret, URL chứa secret hay ngữ cảnh nhạy cảm vào thông báo/biên nhận

## Từ khóa

knock-knock, notification, thông báo agent, ntfy, agent-to-human, chống spam thông báo

## Đầu vào

Trạng thái nhiệm vụ có thẩm quyền qua adapter task-state, quyết định needs_human/chính sách của chủ sở hữu, sender và kênh thông báo đã cấu hình.

## Đầu ra

Một notification-intent đã khử nhạy cảm và biên nhận sent/suppressed/failed; khi trạng thái chưa rõ thì chặn hoàn toàn, không gọi sender.

## Giới hạn

Không kèm runtime gửi thông báo, adapter hay secret resolver — chỉ là kỷ luật/cổng quyết định; schema kiểm tra bằng máy và bộ đánh giá chưa công bố trong repo; bản 1.3.0; giấy phép PolyForm Noncommercial 1.0.0 (chỉ dùng phi thương mại); thuộc hệ sinh thái Hugging Face.

## Nguồn

https://huggingface.co/datasets/LucioLiu/knock-knock/resolve/main/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 03/12/2026: Không mở được link nguồn (mạng lỗi hoặc quá giờ). Lỗi liên tiếp 1 lần — cần kiểm tra lại.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (3494 ký tự, kéo ngày 2026-12-01) — xem file source.md cùng thư mục.
