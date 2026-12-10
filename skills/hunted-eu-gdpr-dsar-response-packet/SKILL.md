---
name: "eu-gdpr-dsar-response-packet"
description: "Skill xây dựng gói trả lời DSAR theo GDPR: từ yêu cầu của chủ thể dữ liệu, tổ chức kiểm tra danh tính, phạm vi yêu cầu, theo dõi mốc thời gian trả lời theo Điều 12(3) (1 tháng, gia hạn tối đa 2 tháng)…"
group: "Pháp lý & Tuân thủ"
field: "Quyền riêng tư & Bảo vệ dữ liệu"
job: "Soạn gói hồ sơ trả lời yêu cầu truy cập dữ liệu cá nhân (DSAR) theo GDPR từ văn bản chính thức của EU/EDPB."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/datasets/dislove/calegal/resolve/main/plugins/eu-privacy/skills/eu-gdpr-dsar-response-packet/SKILL.md"
origin: "hunted"
market_id: 735
vault_id: 735
status: live
has_content: true
---

# eu-gdpr-dsar-response-packet

## Công việc

Soạn gói hồ sơ trả lời yêu cầu truy cập dữ liệu cá nhân (DSAR) theo GDPR từ văn bản chính thức của EU/EDPB.

## Mô tả

Skill xây dựng gói trả lời DSAR theo GDPR: từ yêu cầu của chủ thể dữ liệu, tổ chức kiểm tra danh tính, phạm vi yêu cầu, theo dõi mốc thời gian trả lời theo Điều 12(3) (1 tháng, gia hạn tối đa 2 tháng), xử lý vấn đề miễn trừ, lập kế hoạch tìm kiếm dữ liệu, bảng kê tiết lộ và cờ soát xét của privacy counsel/DPO. Dựa trên văn bản chính thức GDPR (EUR-Lex) và hướng dẫn EDPB 01/2022, có trích dẫn án lệ CJEU C-154/21 (tiết lộ tên người nhận) và C-579/21 (nhật ký truy cập). Chỉ dùng cho workflow có giám sát — không phải tư vấn pháp lý cuối cùng, không tự gửi phản hồi hay liên hệ cơ quan giám sát.

## Điểm mạnh

- Bám sát nguồn chính thức GDPR/EDPB với trích dẫn có kiểm chứng, gắn nhãn verified/unverified
- Bao quát đầy đủ các điểm rủi ro: danh tính, dữ liệu nhạy cảm Điều 9/10, quyết định tự động Điều 22, tiết lộ bên thứ ba
- Mọi kết luận về hạn chót/miễn trừ đều gắn cờ bắt buộc luật sư/DPO soát lại

## Từ khóa

GDPR, DSAR, quyền truy cập dữ liệu, data subject access request, EDPB, bảo vệ dữ liệu, DPO, privacy

## Đầu vào

Văn bản yêu cầu DSAR, bằng chứng xác minh danh tính, vai trò controller/processor, hệ thống chứa dữ liệu cá nhân, bản đồ người nhận, dữ liệu nhạy cảm, thư từ trước đó, chính sách lưu trữ, ngày nhận yêu cầu.

## Đầu ra

Gói trả lời DSAR gồm bảng nguồn, kế hoạch tìm kiếm dữ liệu, dòng thời gian trả lời (gắn cờ cần luật sư soát), bản nháp thành phần trả lời, khoảng trống chưa rõ và bước tiếp theo cho DPO/counsel.

## Giới hạn

Thuộc hệ sinh thái Hugging Face, dataset dislove/calegal, giấy phép AGPL-3.0-or-later. Bắt buộc DPO/privacy counsel soát và ký trước khi gửi; không tự quyết miễn trừ, phí, từ chối hay liên hệ cơ quan giám sát. Chỉ áp dụng GDPR/EU.

## Nguồn

https://huggingface.co/datasets/dislove/calegal/resolve/main/plugins/eu-privacy/skills/eu-gdpr-dsar-response-packet/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 10/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (15836 ký tự, kéo ngày 2026-12-02) — xem file source.md cùng thư mục.
