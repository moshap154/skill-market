---
name: "skill-translator"
description: "Skill bản địa hoá các file SKILL.md, AGENTS.md, CLAUDE.md hoặc template lệnh tiếng Anh thành phiên bản tiếng Trung giản thể tự nhiên, đồng thời giữ nguyên hợp đồng workflow, thuật ngữ kỹ thuật và cấu …"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Hán hoá skill tiếng Anh sang tiếng Trung giản thể mà vẫn giữ nguyên workflow và code"
region: "Trung Quốc"
language: "zh-CN"
source_url: "https://github.com/laolaoshiren/claude-code-skills-zh/blob/main/skills/skill-translator/SKILL.md"
origin: "hunted"
market_id: 867
vault_id: 874
status: live
has_content: true
---

# skill-translator

## Công việc

Hán hoá skill tiếng Anh sang tiếng Trung giản thể mà vẫn giữ nguyên workflow và code

## Mô tả

Skill bản địa hoá các file SKILL.md, AGENTS.md, CLAUDE.md hoặc template lệnh tiếng Anh thành phiên bản tiếng Trung giản thể tự nhiên, đồng thời giữ nguyên hợp đồng workflow, thuật ngữ kỹ thuật và cấu trúc code. Dùng khi muốn Hán hoá một skill tiếng Anh của bên thứ ba, bổ sung từ kích hoạt và quy ước đầu ra tiếng Trung, hoặc kiểm tra trước khả năng tương thích và rủi ro an toàn của skill ngoài trong môi trường Windows/đa công cụ. Không viết lại tên khoá frontmatter, tham số lệnh hay logic code; trước khi ghi đè file gốc phải được người dùng xác nhận.

## Điểm mạnh

- Quét trước lệnh nguy hiểm (curl|sh, rm -rf, git push --force), prompt injection và lệnh chỉ chạy trên macOS/Linux
- Giữ nguyên 100% code block, CLI flag, khoá YAML và placeholder, chỉ dịch phần giải thích; frontmatter song ngữ nên kích hoạt được cả tiếng Trung lẫn tiếng Anh
- Đối chiếu cấu trúc 1:1 (số tiêu đề, số code block, số cổng an toàn) trước khi ghi file và mặc định không ghi đè file gốc khi chưa xác nhận

## Từ khóa

skill-translator, 英文技能汉化, bản địa hoá, SKILL.md, kiểm tra an toàn, tương thích Windows, kích hoạt song ngữ

## Đầu vào

File SKILL.md, AGENTS.md, CLAUDE.md hoặc template lệnh tiếng Anh cần Hán hoá

## Đầu ra

Bản SKILL.md tiếng Trung kèm báo cáo kiểm tra an toàn và bảng đối chiếu cấu trúc, ghi ra file mới hoặc bản xem trước

## Giới hạn

Chỉ làm nhiệm vụ bản địa hoá skill, không dịch text hard-code trong source code (dùng i18n-helper) và không dịch lẻ một dòng báo lỗi (dùng error-translator); cần người dùng xác nhận trước khi ghi đè file gốc.

## Nguồn

https://github.com/laolaoshiren/claude-code-skills-zh/blob/main/skills/skill-translator/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 11/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (3779 ký tự, kéo ngày 2026-12-07) — xem file source.md cùng thư mục.
