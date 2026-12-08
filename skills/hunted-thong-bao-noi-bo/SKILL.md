---
name: "thong-bao-noi-bo"
description: "Skill tiếng Việt của AIDev: viết thông báo nội bộ bằng tiếng Việt theo mẫu của công ty (nghỉ lễ, đổi lịch, quy định mới). Skill có cấu trúc bắt buộc 5 mục, định dạng ngày giờ tiền Việt Nam (ngày kèm t…"
group: "Nội dung & Viết lách"
field: "Viết & Giao tiếp"
job: "Viết thông báo nội bộ bằng tiếng Việt theo mẫu công ty"
region: "Việt Nam"
language: "vi"
source_url: "https://aidev.edu.vn/blog/claude-skills-la-gi"
origin: "hunted"
market_id: 819
vault_id: 819
status: live
has_content: true
---

# thong-bao-noi-bo

## Công việc

Viết thông báo nội bộ bằng tiếng Việt theo mẫu công ty

## Mô tả

Skill tiếng Việt của AIDev: viết thông báo nội bộ bằng tiếng Việt theo mẫu của công ty (nghỉ lễ, đổi lịch, quy định mới). Skill có cấu trúc bắt buộc 5 mục, định dạng ngày giờ tiền Việt Nam (ngày kèm thứ dạng 'thứ Tư, 02/12/2026', giờ 24 tiếng, tiền dạng 1.250.000 đ). Skill không tự thêm ngày, số tiền, tên người khi người dùng chưa đưa mà để trống dạng [ngày] rồi nhắc điền. Tác giả đã kiểm bằng script quick_validate.py và đóng gói bằng package_skill.py của kho anthropics/skills.

## Điểm mạnh

- Đúng định dạng Việt Nam: ngày kèm thứ, giờ 24 tiếng, tiền dạng 1.250.000 đ
- Không bịa ngày, số tiền hay tên người — để trống và nhắc điền
- Đã kiểm chuẩn bằng bộ kiểm chính thức của Anthropic

## Từ khóa

thông báo nội bộ, thông báo công ty, văn bản hành chính, tiếng Việt, nghỉ lễ, mẫu thông báo

## Đầu vào

Nội dung thông báo, ngày, số tiền và tên người liên quan (nếu có)

## Đầu ra

Bản thông báo nội bộ tiếng Việt theo mẫu công ty

## Giới hạn

Chỉ viết theo mẫu có sẵn, không tự thêm dữ kiện chưa được đưa; tác giả chưa thử tải lên claude.ai.

## Nguồn

https://aidev.edu.vn/blog/claude-skills-la-gi

## Ghi chú

- Tình trạng link: Kiểm tra 08/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (12248 ký tự, kéo ngày 2026-12-05) — xem file source.md cùng thư mục.
