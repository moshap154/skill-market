---
name: "cpa-return-review"
description: "Skill hướng dẫn CPA rà soát tờ khai thuế Mỹ (mẫu 1040 cá nhân hoặc 1120-S công ty S) trước khi nộp, bằng 5 lượt quét riêng biệt thay vì đọc một mạch từ đầu tới cuối: Lượt 1 — danh tính và tư thế khai …"
group: "Tài chính & Kế toán"
field: "Thuế & Khai thuế"
job: "Rà soát tờ khai thuế 1040/1120-S đã chuẩn bị xong trước khi nộp qua 5 lượt quét riêng biệt để bắt lỗi trước khi tới tay khách hàng."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/datasets/deciqAI/knowledge-skills/resolve/main/cpa-return-review/SKILL.md"
origin: "hunted"
market_id: 769
vault_id: 769
status: live
has_content: true
---

# cpa-return-review

## Công việc

Rà soát tờ khai thuế 1040/1120-S đã chuẩn bị xong trước khi nộp qua 5 lượt quét riêng biệt để bắt lỗi trước khi tới tay khách hàng.

## Mô tả

Skill hướng dẫn CPA rà soát tờ khai thuế Mỹ (mẫu 1040 cá nhân hoặc 1120-S công ty S) trước khi nộp, bằng 5 lượt quét riêng biệt thay vì đọc một mạch từ đầu tới cuối: Lượt 1 — danh tính và tư thế khai (tên, mã số thuế, năm thuế, tình trạng nộp, người phụ thuộc, chữ ký, uỷ quyền e-file, checklist due diligence Form 8867); Lượt 2 — so sánh với năm trước (dòng biến mất, dòng mới, dòng thay đổi mạnh đều cần một câu giải thích; carryover phải truy từ tờ khai năm trước, không gõ lại); Lượt 3 — nhất quán nội bộ (tổng phụ khớp tổng, số liệu xuất hiện nhiều nơi phải giống nhau, bảng cân đối cân); Lượt 4 — truy vết nguồn (mỗi con số trọng yếu phải chỉ được tới tài liệu gốc); Lượt 5 — hợp lý tổng thể (bức tranh có khớp với năm thực tế của khách không, có dám giải thích từng vị trí trọng yếu thành lời không). Kết quả ghi vào nhật ký phát hiện theo mức BLOCKER / CORRECTION / QUERY / NOTE, không nộp khi còn BLOCKER hoặc CORRECTION mở. Kèm ví dụ thực tế: chi phí sửa chữa tăng gấp 6 lần hoá ra gồm cả thay mái nhà (mục vốn nằm nhầm dòng khấu trừ). Căn cứ tuân thủ: Circular 230, AICPA SSTS, IRC §6694.

## Điểm mạnh

- 5 lượt quét tách biệt, mỗi lượt bắt một lớp lỗi khác nhau — đọc một mạch chỉ bắt được lỗi đã nghi ngờ
- Gate mạnh: dòng biến mất quan trọng hơn con số sai; số liệu chỉ có nguồn là 'phần mềm tự mang sang' coi như chưa kiểm chứng
- Nhật ký phát hiện có mức độ nghiêm trọng và phân loại NOTE cho kế hoạch năm sau

## Từ khóa

CPA, tax return review, 1040, 1120-S, rà soát tờ khai thuế, thuế Mỹ, IRS

## Đầu vào

Tờ khai 1040 hoặc 1120-S đã chuẩn bị xong, tờ khai năm trước, tài liệu nguồn (information returns, sổ sách, chứng từ)

## Đầu ra

Nhật ký phát hiện (vị trí, mức độ, cách xử lý, người/hạn giải quyết) và tờ khai đã rà soát sẵn sàng nộp khi không còn BLOCKER/CORRECTION mở

## Giới hạn

Skill thuộc hệ sinh thái Hugging Face (dataset deciqAI/knowledge-skills, giấy phép MIT), là skill kiến thức dạng văn bản. Ghi rõ KHÔNG phải tư vấn thuế/pháp lý; không chứa ngưỡng, mức thuế hay thời hạn nào — mọi con số phải tra hướng dẫn IRS/bang hiện hành và logic phần mềm năm hiện tại; người ký chịu trách nhiệm cuối cùng. Chỉ áp dụng cho tờ khai Mỹ đã chuẩn bị xong, không dùng khi đang chuẩn bị tờ khai hoặc chỉ hỏi một xử lý kỹ thuật đơn lẻ.

## Nguồn

https://huggingface.co/datasets/deciqAI/knowledge-skills/resolve/main/cpa-return-review/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 12/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (12378 ký tự, kéo ngày 2026-12-04) — xem file source.md cùng thư mục.
