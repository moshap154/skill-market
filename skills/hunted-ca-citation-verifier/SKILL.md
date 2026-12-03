---
name: "ca-citation-verifier"
description: "Skill hậu kiểm bắt buộc cho mọi văn bản chứa trích dẫn pháp lý: trích xuất toàn bộ trích dẫn và mệnh đề chưa có trích dẫn, tra cứu độc lập từng authority từ nguồn chính thức Canada, kiểm tra sự tồn tạ…"
group: "Pháp lý & Tuân thủ"
field: "Nghiên cứu pháp lý"
job: "Kiểm chứng mọi trích dẫn pháp lý trong bản nháp có tương ứng với authority thật, còn hiệu lực, đúng mệnh đề và pinpoint hay không."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/datasets/dislove/calegal/resolve/main/plugins/ca-legal-research/skills/ca-citation-verifier/SKILL.md"
origin: "hunted"
market_id: 734
vault_id: 734
status: live
has_content: true
---

# ca-citation-verifier

## Công việc

Kiểm chứng mọi trích dẫn pháp lý trong bản nháp có tương ứng với authority thật, còn hiệu lực, đúng mệnh đề và pinpoint hay không.

## Mô tả

Skill hậu kiểm bắt buộc cho mọi văn bản chứa trích dẫn pháp lý: trích xuất toàn bộ trích dẫn và mệnh đề chưa có trích dẫn, tra cứu độc lập từng authority từ nguồn chính thức Canada, kiểm tra sự tồn tại, định dạng, tòa án, năm, thẩm quyền, pinpoint và mức độ hỗ trợ mệnh đề, kiểm tra negative treatment và tính cập nhật của luật, rồi phân loại từng trích dẫn (verified / verified-with-caveat / unverified / incorrect / unsupported-proposition / outdated / insufficient-source-access) kèm đề xuất sửa và chặn giao bản cuối tới khi xử lý xong vấn đề rủi ro cao.

## Điểm mạnh

- Chống hallucination trích dẫn — tra cứu độc lập thay vì tin bản nháp
- Phát hiện cả trường hợp pinpoint tồn tại nhưng không hỗ trợ mệnh đề, và án lệ bị xử lý bất lợi sau đó
- Dùng được như bước hậu xử lý bắt buộc trong mọi pipeline soạn memo/factum

## Từ khóa

citation verifier, kiểm chứng trích dẫn, hallucination guardrail, chống bịa trích dẫn, Canada, CanLII, legal research

## Đầu vào

Bản nháp chứa trích dẫn/mệnh đề pháp lý; thẩm quyền, tòa án, ngày áp dụng, cơ sở dữ liệu đã duyệt; quy tắc trích dẫn (kiểu Canadian Guide).

## Đầu ra

Báo cáo xác minh trích dẫn; bảng trích dẫn đã sửa; danh sách mệnh đề không có căn cứ; lưu ý negative-treatment/tính cập nhật; trạng thái sẵn sàng giao bản cuối.

## Giới hạn

Thuộc hệ sinh thái Hugging Face, dataset dislove/calegal, giấy phép AGPL-3.0-or-later. Cần luật sư/thủ thư pháp lý soát lại trước khi nộp hồ sơ hoặc giao khách hàng; không tự thay thế phán đoán chuyên môn.

## Nguồn

https://huggingface.co/datasets/dislove/calegal/resolve/main/plugins/ca-legal-research/skills/ca-citation-verifier/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 03/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (7065 ký tự, kéo ngày 2026-12-02) — xem file source.md cùng thư mục.
