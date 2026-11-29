---
name: "baoyu-youtube-transcript"
description: "Skill tải transcript/phụ đề và ảnh bìa của video YouTube. Hỗ trợ nhiều ngôn ngữ (ưu tiên theo thứ tự), dịch sang ngôn ngữ khác, chia chương từ mô tả video, nhận diện người nói và lưu cache dữ liệu thô…"
group: "Tài liệu & Hồ sơ"
field: "Xử lý tài liệu"
job: "Tải transcript/phụ đề và ảnh bìa của video YouTube, hỗ trợ dịch và chia chương."
region: "Trung Quốc"
language: "en"
source_url: "https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-youtube-transcript/SKILL.md"
origin: "archived"
market_id: 600
vault_id: 600
status: archived
has_content: true
---

# baoyu-youtube-transcript

## Công việc

Tải transcript/phụ đề và ảnh bìa của video YouTube, hỗ trợ dịch và chia chương.

## Mô tả

Skill tải transcript/phụ đề và ảnh bìa của video YouTube. Hỗ trợ nhiều ngôn ngữ (ưu tiên theo thứ tự), dịch sang ngôn ngữ khác, chia chương từ mô tả video, nhận diện người nói và lưu cache dữ liệu thô để định dạng lại nhanh. Xuất được dạng markdown có timestamp hoặc file SRT.

## Điểm mạnh

- Hỗ trợ đa ngôn ngữ, dịch transcript và chia chương, nhận diện người nói
- Cache dữ liệu thô nên định dạng lại nhanh không cần tải lại
- Xuất được cả markdown có timestamp lẫn SRT

## Từ khóa

YouTube, transcript, phụ đề, subtitle, SRT, lời thoại video

## Đầu vào

URL hoặc ID video YouTube; tùy chọn --languages (mặc định en), --format (text/srt), --translate, --chapters, --speakers, --list, --refresh

## Đầu ra

File transcript dạng markdown có timestamp hoặc SRT, kèm ảnh bìa video

## Giới hạn

Chỉ lấy được video đã có transcript/phụ đề; nhận diện người nói cần xử lý thêm bằng AI; chất lượng transcript phụ thuộc phụ đề gốc của video

## Nguồn

https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-youtube-transcript/SKILL.md

## Ghi chú

- Tình trạng link: Tự lưu trữ ngày 29/11/2026: link nguồn lỗi 2 lần kiểm liên tiếp (Link nguồn trả mã 503.)
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (6545 ký tự, kéo ngày 2026-11-28) — xem file source.md cùng thư mục.
