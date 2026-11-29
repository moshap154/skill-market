---
name: "github"
description: "Skill của Philtz (philtzjp/skills, MIT): quy ước chuẩn từ Issue, branch, triển khai, PR đến merge và các thao tác Git/GitHub — định dạng commit message type(scope), cách chọn scope, xử lý --author, ki…"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Chạy chuẩn flow Issue → branch → PR → merge và quy ước thao tác Git/GitHub của team Nhật."
region: "Nhật Bản"
language: "ja"
source_url: "https://github.com/philtzjp/skills/blob/main/.agents/skills/github/SKILL.md"
origin: "hunted"
market_id: 628
vault_id: 628
status: live
has_content: true
---

# github

## Công việc

Chạy chuẩn flow Issue → branch → PR → merge và quy ước thao tác Git/GitHub của team Nhật.

## Mô tả

Skill của Philtz (philtzjp/skills, MIT): quy ước chuẩn từ Issue, branch, triển khai, PR đến merge và các thao tác Git/GitHub — định dạng commit message type(scope), cách chọn scope, xử lý --author, kiểm tra địa chỉ author/committer, cấm Co-Authored-By sai và cấm 'git add .', merge bằng squash qua philtz-organizer-bot với merge label, kiểm tra ahead/behind, cách viết Issue comment và Release. Dùng khi commit, push, tạo/chuyển branch, merge, rebase, tạo Issue/PR/comment/Release. SKILL.md hoàn toàn bằng tiếng Nhật.

## Điểm mạnh

- Quy trình đầy đủ Issue → branch → PR → merge, có kiểm tra ahead/behind trước merge
- Quy tắc commit chặt: type(scope), kiểm tra author/committer, cấm git add . bừa
- Squash merge qua bot nội bộ bằng merge label, thống nhất lịch sử commit

## Từ khóa

GitHub, Issue, PR, コミットメッセージ, squash merge, git workflow, quy trình Git

## Đầu vào

Yêu cầu commit, push, tạo/chuyển branch, merge, rebase, hoặc tạo Issue/PR/comment/Release

## Đầu ra

Branch, commit, PR và Release đúng quy ước của team; lịch sử commit sạch, squash gọn

## Giới hạn

Một số quy tắc gắn với bot nội bộ Philtz (philtz-organizer-bot) nên không áp dụng nguyên vẹn ngoài team này

## Nguồn

https://github.com/philtzjp/skills/blob/main/.agents/skills/github/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 29/11/2026: Link nguồn trả mã 503. Lỗi liên tiếp 1 lần — cần kiểm tra lại.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (9477 ký tự, kéo ngày 2026-11-29) — xem file source.md cùng thư mục.
