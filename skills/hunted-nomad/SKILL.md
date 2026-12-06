---
name: "nomad"
description: "Skill dạy agent biến một thư mục thường thành workspace nhóm AI di động, tự cấu hình theo đúng công cụ đang mở nó: tạo nhóm mới từ đầu, di chuyển (migrate) cấu hình rải rác hiện có vào khung chuẩn, ho…"
group: "Kỹ thuật & Code"
field: "Quy trình & kỷ luật agent"
job: "Biến bất kỳ thư mục nào thành workspace nhóm AI di động, dùng được trên nhiều công cụ AI (Claude Code, Codex, OpenCode, Copilot, Cursor)."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/datasets/LucioLiu/nomad/resolve/main/SKILL.md"
origin: "hunted"
market_id: 707
vault_id: 707
status: live
has_content: true
---

# nomad

## Công việc

Biến bất kỳ thư mục nào thành workspace nhóm AI di động, dùng được trên nhiều công cụ AI (Claude Code, Codex, OpenCode, Copilot, Cursor).

## Mô tả

Skill dạy agent biến một thư mục thường thành workspace nhóm AI di động, tự cấu hình theo đúng công cụ đang mở nó: tạo nhóm mới từ đầu, di chuyển (migrate) cấu hình rải rác hiện có vào khung chuẩn, hoặc gắn (mount) nhóm đã dựng lên một harness mới. Chỉ dùng file, không dịch vụ đám mây, không định dạng độc quyền. Có 3 tầng quản trị tùy chọn, chính sách vòng đời file, lớp metadata/quan hệ, và script Node hỗ trợ (hook session-start/stop, append log an toàn đồng thời). Hỏi ngôn ngữ người dùng trước (EN/zh-CN), không hardcode đường dẫn/tên thật vào template, mọi placeholder phải được giải quyết trước khi bàn giao.

## Điểm mạnh

- Nhóm AI mang theo được giữa các công cụ mà không mất cá tính/bộ nhớ
- Quy trình migrate có dry-run preview và chốt phê duyệt trước khi ghi file
- Quy tắc chống hardcode và cổng xác nhận mặc định thận trọng, tránh rò rỉ thông tin riêng tư vào template

## Từ khóa

nomad, portable workspace, multi-agent, AI team, Claude Code, harness, workspace di động

## Đầu vào

Thư mục đích (trống hoặc đã có cấu hình agent), lựa chọn 1 trong 3 đường (tạo mới/migrate/mount), ngôn ngữ làm việc, team-config.json (tên nhóm, hệ điều hành, kênh thông báo, cổng xác nhận).

## Đầu ra

Thư mục nhóm AI theo khung Nomad (team-config.json, cấu trúc bộ nhớ, quy tắc cộng tác, tài liệu quản trị), sẵn sàng mở bằng bất kỳ harness nào được hỗ trợ.

## Giới hạn

Chỉ là skill tài liệu + script Node tùy chọn, không phải sản phẩm cài đặt; lớp node (hooks) là tăng tốc tùy chọn trên lớp markdown; bản 0.5 (cập nhật 2026-07-23); giấy phép PolyForm Noncommercial 1.0.0 (chỉ dùng phi thương mại); thuộc hệ sinh thái Hugging Face.

## Nguồn

https://huggingface.co/datasets/LucioLiu/nomad/resolve/main/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 06/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (9479 ký tự, kéo ngày 2026-12-01) — xem file source.md cùng thư mục.
