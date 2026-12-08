---
name: "unit-economics-cac-ltv-payback"
description: "Skill hướng dẫn tính kinh tế đơn vị (unit economics) để trả lời một câu hỏi: mỗi khách hàng lãi hay lỗ, và bao lâu thì thu hồi lại tiền. Ba con số: CAC (chi phí để có một khách hàng, tính đủ cả quảng …"
group: "Kinh doanh & Marketing"
field: "Chiến lược kinh doanh"
job: "Tính CAC, LTV và thời gian hoàn vốn theo từng khách hàng để quyết định có nên tăng chi tiêu tăng trưởng hay không."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/datasets/deciqAI/knowledge-skills/resolve/main/unit-economics-cac-ltv-payback/SKILL.md"
origin: "hunted"
market_id: 765
vault_id: 765
status: live
has_content: true
---

# unit-economics-cac-ltv-payback

## Công việc

Tính CAC, LTV và thời gian hoàn vốn theo từng khách hàng để quyết định có nên tăng chi tiêu tăng trưởng hay không.

## Mô tả

Skill hướng dẫn tính kinh tế đơn vị (unit economics) để trả lời một câu hỏi: mỗi khách hàng lãi hay lỗ, và bao lâu thì thu hồi lại tiền. Ba con số: CAC (chi phí để có một khách hàng, tính đủ cả quảng cáo, công cụ, nhân sự), LTV (đóng góp trên biên lợi nhuận gộp trong vòng đời khách hàng, không tính trên doanh thu), và thời gian hoàn vốn (CAC chia cho biên lợi nhuận gộp mỗi tháng của một khách hàng). Quy trình 6 bước: tính CAC đủ tải, tính LTV trên biên gộp, tính payback, đối chiếu ngưỡng (LTV:CAC ≥ 3, payback ≤ ~12 tháng), tách theo kênh/phân khúc, rồi quyết định mở rộng phân khúc hoàn vốn nhanh và sửa hoặc cắt phần còn lại. Nhấn mạnh: với doanh nghiệp nhỏ thiếu tiền mặt, payback quan trọng hơn tỷ lệ LTV:CAC.

## Điểm mạnh

- Gate chống sai lầm phổ biến: LTV tính trên doanh thu thay vì biên gộp phải làm lại
- Cảnh báo CAC pha trộn (blended) che giấu kênh lãi và kênh lỗ — phải tách theo kênh
- Ngưỡng ra quyết định cụ thể và gắn với runway tiền mặt của doanh nghiệp

## Từ khóa

unit economics, CAC, LTV, payback, kinh tế đơn vị, tăng trưởng

## Đầu vào

Chi phí bán hàng + marketing, số khách hàng mới, ARPA, biên lợi nhuận gộp, tỷ lệ churn/vòng đời khách hàng

## Đầu ra

Bảng CAC, LTV, thời gian hoàn vốn theo từng kênh/phân khúc kèm quyết định mở rộng hay sửa/cắt

## Giới hạn

Skill thuộc hệ sinh thái Hugging Face (dataset deciqAI/knowledge-skills, giấy phép MIT), là skill kiến thức dạng văn bản — cần số liệu thật của doanh nghiệp, không tự lấy dữ liệu. Không dùng khi chưa có doanh thu/số liệu chi phí (khi đó chỉ ước lượng khoảng).

## Nguồn

https://huggingface.co/datasets/deciqAI/knowledge-skills/resolve/main/unit-economics-cac-ltv-payback/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 08/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (2889 ký tự, kéo ngày 2026-12-04) — xem file source.md cùng thư mục.
