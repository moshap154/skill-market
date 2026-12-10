---
name: "bazi-ziwei-skill"
description: "Skill AI lập lá số Bát tự và Tử vi đẩu số kèm phân tích đối chiếu tổng hợp:排盘 bằng thuật toán chính xác (không để LLM tự tính), ba chế độ phân tích, một cú nhấp tạo poster lá số phong cách thuỷ mặc dạ…"
group: "Văn hoá & Giải trí"
field: "Chiêm tinh & Mệnh lý"
job: "Lập lá số Bát tự và Tử vi đẩu số bằng thuật toán rồi phân tích đối chiếu"
region: "Trung Quốc"
language: "zh-CN"
source_url: "https://github.com/mingze21/bazi-ziwei-skill"
origin: "hunted"
market_id: 877
vault_id: 884
status: live
has_content: true
---

# bazi-ziwei-skill

## Công việc

Lập lá số Bát tự và Tử vi đẩu số bằng thuật toán rồi phân tích đối chiếu

## Mô tả

Skill AI lập lá số Bát tự và Tử vi đẩu số kèm phân tích đối chiếu tổng hợp:排盘 bằng thuật toán chính xác (không để LLM tự tính), ba chế độ phân tích, một cú nhấp tạo poster lá số phong cách thuỷ mặc dạng HTML. Core tính toán lấy từ dự án mã nguồn mở Yiqi (MIT) và thư viện lunar-typescript; tương thích Claude, Codex, Cursor, Workbuddy và các agent dùng SKILL.md. Ba chế độ: Bát tự độc lập, Tử vi độc lập, hoặc Bát tự cộng Tử vi đối chiếu chéo (trục chính có nhất quán không, cửa sổ人生 có khớp không, xung đột thì nghe bên nào). Xuất hai dạng: bài phân tích Markdown dài và poster HTML một file (12 cung Tử vi, tứ trụ Bát tự, đối chiếu chéo sáu chiều).

## Điểm mạnh

- 排盘 bằng thuật toán xác định (Yiqi, lunar-typescript), không để LLM tự tính — tránh lỗi ngày trụ/chủ nhật/cục mà LLM hay mắc
- Ba chế độ phân tích, trong đó chế độ tổng hợp đối chiếu chéo hai hệ thống Bát tự và Tử vi
- Hai dạng xuất: bài Markdown dài và poster HTML thuỷ mặc một file; tính toán hoàn toàn trên máy local, không cần mạng, bảo vệ riêng tư

## Từ khóa

bazi-ziwei-skill, 八字, Bát tự, 紫微斗数, Tử vi đẩu số, lập lá số, poster lá số, đối chiếu tổng hợp

## Đầu vào

Ngày/giờ sinh và giới tính (ví dụ nam sinh 01/01/2000 lúc 12 giờ trưa), chế độ phân tích (Bát tự/Tử vi/tổng hợp) và dạng xuất (bài dài/poster)

## Đầu ra

Mệnh bàn JSON/text, bản phân tích Markdown dài, hoặc file HTML poster thuỷ mặc một file

## Giới hạn

Cần Node.js từ 18 trở lên để chạy bộ tính (lunar-typescript); README ghi rõ chỉ dùng cho nghiên cứu văn hoá và giải trí, không làm căn cứ quyết định y tế/đầu tư/hôn nhân/pháp lý; độ chính xác của phần phân tích vẫn phụ thuộc LLM, chỉ phần排盘 là thuật toán.

## Nguồn

https://github.com/mingze21/bazi-ziwei-skill

## Ghi chú

- Tình trạng link: Kiểm tra 10/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (5584 ký tự, kéo ngày 2026-12-07) — xem file source.md cùng thư mục.
