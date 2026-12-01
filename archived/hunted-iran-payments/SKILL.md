---
name: "iran-payments"
description: "Skill của mkarami313/Claude-skill (MIT). Áp dụng luồng chuẩn cho mọi cổng Iran: tạo bản ghi Payment (Pending, số tiền Rial) trước khi gọi cổng → nhận token (ZarinPal: authority, Zibal: trackId) → call…"
group: "Kỹ thuật & Code"
field: "Thanh toán & Cổng thanh toán"
job: "Tích hợp, rà soát hoặc sửa cổng thanh toán trực tuyến Iran (ZarinPal, Zibal và mọi PSP Iran): luồng callback → verify an toàn, Rial/Toman, idempotency, đối soát."
region: "Iran"
language: "en"
source_url: "https://github.com/mkarami313/Claude-skill/blob/main/skills/iran-payments/SKILL.md"
origin: "archived"
market_id: 693
vault_id: 693
status: archived
has_content: true
---

# iran-payments

## Công việc

Tích hợp, rà soát hoặc sửa cổng thanh toán trực tuyến Iran (ZarinPal, Zibal và mọi PSP Iran): luồng callback → verify an toàn, Rial/Toman, idempotency, đối soát.

## Mô tả

Skill của mkarami313/Claude-skill (MIT). Áp dụng luồng chuẩn cho mọi cổng Iran: tạo bản ghi Payment (Pending, số tiền Rial) trước khi gọi cổng → nhận token (ZarinPal: authority, Zibal: trackId) → callback chỉ là gợi ý, bắt buộc verify phía server → đối chiếu số tiền với DB → chỉ ghi Paid và giao hàng một lần. 10 quy tắc bắt buộc: không tin query callback, số tiền lấy từ DB, đơn vị nội bộ duy nhất là Rial (long), verify idempotent, trạng thái Unknown khi lỗi mạng (không đánh Failed), giao hàng sau commit, callback ẩn danh theo tenant, credential mã hoá. Kèm tài liệu riêng ZarinPal REST v4, Zibal, C#/.NET và checklist audit 8 điểm xếp mức S0–S2.

## Điểm mạnh

- Luồng callback → verify an toàn: callback chỉ là gợi ý, chỉ verify server-side mới quyết định
- Chống tính tiền 2 lần: verify idempotent + trạng thái Unknown khi lỗi mạng + đối soát nền
- Tài liệu riêng ZarinPal, Zibal, C#/.NET và checklist audit 8 điểm theo mức nghiêm trọng

## Từ khóa

iran-payments, ZarinPal, Zibal, cổng thanh toán Iran, IPG, Rial, Toman, payment gateway

## Đầu vào

Mã nguồn web app/bot/backend cửa hàng cần thêm hoặc rà soát cổng thanh toán Iran

## Đầu ra

Luồng thanh toán an toàn (request/callback/verify, idempotent, đối soát) hoặc báo cáo audit theo file:line – quy tắc – cách sửa

## Giới hạn

Giấy phép MIT, repo mkarami313/Claude-skill. Với PSP khác (IDPay, Pay.ir, PayPing, Vandar, IPG ngân hàng) phải lấy tài liệu chính thức hiện hành trước khi viết code, không viết endpoint từ trí nhớ; không dùng cho mua hàng trong ứng dụng Cafe Bazaar/Myket, chuyển khoản thẻ–thẻ hay crypto.

## Nguồn

https://github.com/mkarami313/Claude-skill/blob/main/skills/iran-payments/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 01/12/2026: link nguồn vẫn lỗi (Link nguồn trả mã 503.) Lỗi liên tiếp 3 lần — giữ trong lưu trữ.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (5473 ký tự, kéo ngày 2026-12-01) — xem file source.md cùng thư mục.
