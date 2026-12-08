---
name: "ai-risk-compliance-baseline"
description: "Skill xây dựng mức tuân thủ tối thiểu khi đưa AI vào doanh nghiệp nhỏ: lập danh mục mọi công cụ/agent AI (kể cả dùng chui \"shadow AI\"), rồi rà từng công cụ qua 7 hạng mục đánh dấu xanh/vàng/đỏ — quyền…"
group: "Pháp lý & Tuân thủ"
field: "Quản trị rủi ro AI"
job: "Lập danh mục AI đang dùng trong doanh nghiệp và rà soát 7 hạng mục rủi ro tuân thủ tối thiểu cho từng công cụ."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/datasets/deciqAI/knowledge-skills/resolve/main/ai-risk-compliance-baseline/SKILL.md"
origin: "hunted"
market_id: 768
vault_id: 768
status: live
has_content: true
---

# ai-risk-compliance-baseline

## Công việc

Lập danh mục AI đang dùng trong doanh nghiệp và rà soát 7 hạng mục rủi ro tuân thủ tối thiểu cho từng công cụ.

## Mô tả

Skill xây dựng mức tuân thủ tối thiểu khi đưa AI vào doanh nghiệp nhỏ: lập danh mục mọi công cụ/agent AI (kể cả dùng chui "shadow AI"), rồi rà từng công cụ qua 7 hạng mục đánh dấu xanh/vàng/đỏ — quyền riêng tư và đồng ý thu thập dữ liệu, dữ liệu mật (chỉ đưa vào công cụ không dùng dữ liệu để train và có điều khoản xử lý dữ liệu), sở hữu trí tuệ, công khai với khách hàng và tuyên bố về AI, bảo mật (chống prompt injection, quyền tối thiểu, không để secret trong prompt), điều khoản nhà cung cấp (thời gian lưu trữ, train, sub-processor, vị trí dữ liệu, thông báo sự cố, xoá khi rời đi), và lưu hồ sơ. Đối chiếu với NIST AI RMF, ISO/IEC 42001, OWASP Top 10 for LLM, EU AI Act và GDPR ở mức checklist thực hành, không phải kết luận pháp lý. Quy tắc cứng: không bao giờ nêu ngưỡng, mức phạt, hạng rủi ro hay thời hạn từ trí nhớ — phải tra văn bản hiện hành. Dẫn chứng vụ Moffatt v. Air Canada (2024).

## Điểm mạnh

- Checklist 7 hạng mục thực tế, đúng với rủi ro thường gặp nhất của team nhỏ (dữ liệu khách dán vào tool train, agent đọc email lại được gửi tiền)
- Quy tắc chống số liệu hết hạn: mọi con số/thời hạn phải trích dẫn văn bản hiện hành, không ghi từ trí nhớ
- Có cơ chế rà lại theo trigger (thêm tool mới, đổi điều khoản, xảy ra sự cố) và chu kỳ định kỳ

## Từ khóa

AI risk, compliance, AI governance, quản trị rủi ro AI, prompt injection, GDPR, EU AI Act

## Đầu vào

Danh sách công cụ/agent AI đang dùng, loại dữ liệu mỗi công cụ thấy, nơi đầu ra đi tới, quyền hành động của agent

## Đầu ra

AI Use Register + Baseline Checklist: từng công cụ với 7 hạng mục xanh/vàng/đỏ, hạng mục đỏ kèm biện pháp khắc phục, người chịu trách nhiệm và hạn chót

## Giới hạn

Skill thuộc hệ sinh thái Hugging Face (dataset deciqAI/knowledge-skills, giấy phép MIT), là skill kiến thức dạng văn bản. Ghi rõ KHÔNG phải tư vấn pháp lý; không đưa ngưỡng, mức phạt hay thời hạn cụ thể — phải tra văn bản luật và hướng dẫn hiện hành của cơ quan quản lý.

## Nguồn

https://huggingface.co/datasets/deciqAI/knowledge-skills/resolve/main/ai-risk-compliance-baseline/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 08/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (10058 ký tự, kéo ngày 2026-12-04) — xem file source.md cùng thư mục.
