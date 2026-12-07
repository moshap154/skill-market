---
name: "mortgage-loan-program-matching"
description: "Skill giúp nhân viên cho vay (loan officer) chọn chương trình vay mua nhà phù hợp cho người vay, dưới dạng cây quyết định trên các thuộc tính của người vay: điểm tín dụng, DTI, LTV, tiền dự trữ, tiền …"
group: "Tài chính & Kế toán"
field: "Cho vay & Tín dụng"
job: "Ghép người vay với chương trình vay mua nhà phù hợp (Conventional/FHA/VA/USDA/Jumbo/Non-QM) dựa trên hồ sơ tín dụng và tài chính."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/datasets/deciqAI/knowledge-skills/resolve/main/mortgage-loan-program-matching/SKILL.md"
origin: "hunted"
market_id: 770
vault_id: 770
status: live
has_content: true
---

# mortgage-loan-program-matching

## Công việc

Ghép người vay với chương trình vay mua nhà phù hợp (Conventional/FHA/VA/USDA/Jumbo/Non-QM) dựa trên hồ sơ tín dụng và tài chính.

## Mô tả

Skill giúp nhân viên cho vay (loan officer) chọn chương trình vay mua nhà phù hợp cho người vay, dưới dạng cây quyết định trên các thuộc tính của người vay: điểm tín dụng, DTI, LTV, tiền dự trữ, tiền trả trước/bảo hiểm thế chấp (FHA MIP so với Conventional PMI có thể huỷ, VA 0% + phí funding), loại bất động sản/tình trạng ở, và quy mô khoản vay (conforming so với jumbo). So sánh tổng chi phí và xác suất được duyệt, không chỉ so lãi suất. Ví dụ thực tế: điểm 680, trả trước 3,5%, người mua lần đầu — FHA đủ điều kiện ngay nhưng mang MIP trọn đời, Conventional 97 có thể làm được với PMI huỷ được; so tổng chi phí 5 năm và xác suất duyệt rồi mới khuyến nghị. Yêu cầu trình bày các lựa chọn công bằng, không lái khách sang sản phẩm có lợi cho mình (ECOA/Reg B), và kiểm tra khả thi ATR/QM. Ghi rõ KHÔNG phải tư vấn cho vay; quy tắc chương trình thay đổi, phải tra hướng dẫn agency/nhà đầu tư hiện hành.

## Điểm mạnh

- So sánh tổng chi phí + xác suất duyệt thay vì chỉ nhìn lãi suất — tránh bẫy chọn sai chương trình
- Ví dụ cụ thể có số liệu (680 điểm, 3,5% down) cho thấy cách cân FHA với Conventional 97
- Gắn neo tuân thủ: trình bày công bằng (ECOA), kiểm tra ATR/QM, cảnh báo steering

## Từ khóa

mortgage, loan program, FHA, VA, cho vay mua nhà, DTI, LTV

## Đầu vào

Hồ sơ người vay: điểm tín dụng, DTI, LTV, tiền trả trước, dự trữ, loại bất động sản, tư cách VA, quy mô khoản vay

## Đầu ra

Ma trận chương trình đủ điều kiện theo hồ sơ người vay, so sánh tổng chi phí và xác suất duyệt, khuyến nghị kèm lý do đã ghi lại

## Giới hạn

Skill thuộc hệ sinh thái Hugging Face (dataset deciqAI/knowledge-skills, giấy phép MIT), là skill kiến thức dạng văn bản (front door cho skill decision-tree). Ghi rõ KHÔNG phải tư vấn cho vay; quy tắc chương trình thay đổi theo thời gian — phải tra hướng dẫn agency/nhà đầu tư hiện hành. Chỉ áp dụng cho vay mua nhà Mỹ (Conventional/FHA/VA/USDA/Jumbo/Non-QM).

## Nguồn

https://huggingface.co/datasets/deciqAI/knowledge-skills/resolve/main/mortgage-loan-program-matching/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 07/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (3010 ký tự, kéo ngày 2026-12-04) — xem file source.md cùng thư mục.
