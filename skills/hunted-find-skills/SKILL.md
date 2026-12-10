---
name: "find-skills"
description: "Skill của Vercel Labs giúp agent phát hiện và cài đặt các agent skill chuyên biệt từ hệ sinh thái mở (skills.sh) khi người dùng cần thêm năng lực: hiểu nhu cầu theo lĩnh vực và tác vụ, tra bảng xếp hạ…"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Tìm và gợi ý skill phù hợp khi người dùng hỏi “làm X bằng cách nào” rồi hướng dẫn cài đặt skill đó."
region: "Toàn cầu"
language: "en"
source_url: "https://github.com/vercel-labs/skills/blob/main/skills/find-skills/SKILL.md"
origin: "hunted"
market_id: 857
vault_id: 864
status: live
has_content: true
---

# find-skills

## Công việc

Tìm và gợi ý skill phù hợp khi người dùng hỏi “làm X bằng cách nào” rồi hướng dẫn cài đặt skill đó.

## Mô tả

Skill của Vercel Labs giúp agent phát hiện và cài đặt các agent skill chuyên biệt từ hệ sinh thái mở (skills.sh) khi người dùng cần thêm năng lực: hiểu nhu cầu theo lĩnh vực và tác vụ, tra bảng xếp hạng skills.sh trước, tìm bằng Skills CLI (npx skills find/add), kiểm chứng chất lượng qua số lượt cài, uy tín nguồn và GitHub stars rồi mới đề xuất kèm lệnh cài để người dùng duyệt.

## Điểm mạnh

- Quy trình 6 bước chặt chẽ: hiểu nhu cầu → tra leaderboard → tìm → kiểm chứng chất lượng → trình bày lựa chọn → đề nghị cài
- Dựa trên số liệu thật (lượt cài/tuần, stars, audit Socket/Snyk/Trust Hub) thay vì đoán mò
- Liệt kê sẵn các nhóm skill thường gặp và mẹo tìm kiếm hiệu quả

## Từ khóa

find-skills, skills.sh, skill discovery, tìm skill, Skills CLI, npx skills

## Đầu vào

Câu hỏi của người dùng dạng “làm X bằng cách nào / có skill nào cho X không”, lĩnh vực và tác vụ cụ thể

## Đầu ra

Danh sách skill phù hợp kèm mô tả, số liệu uy tín và lệnh cài (npx skills add)

## Giới hạn

Chỉ gợi ý và hướng dẫn cài đặt, không tự cài khi chưa được duyệt; chất lượng đề xuất phụ thuộc dữ liệu skills.sh; cần CLI npx skills để cài. Giấy phép repo MIT. Skill thuộc hệ sinh thái Hugging Face (phát hiện qua tag agent-skills trên Hub).

## Nguồn

https://github.com/vercel-labs/skills/blob/main/skills/find-skills/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 10/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (5455 ký tự, kéo ngày 2026-12-07) — xem file source.md cùng thư mục.
