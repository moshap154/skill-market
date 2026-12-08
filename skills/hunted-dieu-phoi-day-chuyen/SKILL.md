---
name: "dieu-phoi-day-chuyen"
description: "Skill tiếng Việt của Kit Việt: giao thức chạy Kit Việt cho việc nhiều khâu — lập kế hoạch, thu thập, soạn, gác cổng QUA/CHẶN, bàn giao trong .kv-run/. Skill điều phối ở phiên chính: chia việc lớn thàn…"
group: "Kỹ thuật & Code"
field: "AI Agent & Quy trình"
job: "Điều phối việc nhiều khâu theo giao thức Kit Việt, có gác cổng QUA/CHẶN"
region: "Việt Nam"
language: "vi"
source_url: "https://github.com/mochistudio-vn/kitviet/tree/main/ban-hang-online/claude-code/kv/skills/dieu-phoi-day-chuyen"
origin: "hunted"
market_id: 808
vault_id: 808
status: live
has_content: true
---

# dieu-phoi-day-chuyen

## Công việc

Điều phối việc nhiều khâu theo giao thức Kit Việt, có gác cổng QUA/CHẶN

## Mô tả

Skill tiếng Việt của Kit Việt: giao thức chạy Kit Việt cho việc nhiều khâu — lập kế hoạch, thu thập, soạn, gác cổng QUA/CHẶN, bàn giao trong .kv-run/. Skill điều phối ở phiên chính: chia việc lớn thành các khâu, giao đúng vai, kiểm hàng bàn giao theo hợp đồng giữa các khâu, và chỉ xuất file khi gác cổng cho QUA và bàn giao đã được kiểm định. Agent không gọi được agent khác: mọi lần gọi đều đi từ phiên chính. Mọi skill dây chuyền của các bộ nghề dùng chung giao thức này.

## Điểm mạnh

- Có gác cổng QUA/CHẶN rõ ràng trước khi bàn giao
- Mọi khâu kiểm định theo hợp đồng bàn giao, tránh sót việc
- Dùng chung cho mọi skill dây chuyền của các bộ nghề Kit Việt

## Từ khóa

điều phối, dây chuyền, Kit Việt, gác cổng, đa khâu, workflow

## Đầu vào

Việc lớn cần chia nhiều khâu, tài liệu và yêu cầu đầu vào

## Đầu ra

Kết quả từng khâu đã kiểm định và file bàn giao cuối cùng

## Giới hạn

Chỉ chạy ở phiên chính; agent không tự gọi agent khác; cần gác cổng cho QUA mới xuất file.

## Nguồn

https://github.com/mochistudio-vn/kitviet/tree/main/ban-hang-online/claude-code/kv/skills/dieu-phoi-day-chuyen

## Ghi chú

- Tình trạng link: Kiểm tra 08/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (7576 ký tự, kéo ngày 2026-12-05) — xem file source.md cùng thư mục.
