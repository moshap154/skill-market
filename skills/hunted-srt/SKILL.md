---
name: "srt"
description: "Skill của fredchu: pipeline một lệnh biến video/audio thành phụ đề SRT 繁體中文 (Đài Loan) đã hiệu đính — tải YouTube bằng yt-dlp, nhận dạng giọng nói (Breeze/Whisper, VibeVoice), OCR khung hình lấy thuật…"
group: "Sáng tạo & Media"
field: "Thiết kế & Media"
job: "Biến video/audio thành phụ đề SRT 繁體中文 đã hiệu đính"
region: "Đài Loan"
language: "zh-TW"
source_url: "https://github.com/fredchu/srt-skill/blob/main/SKILL.md"
origin: "hunted"
market_id: 838
vault_id: 845
status: live
has_content: true
---

# srt

## Công việc

Biến video/audio thành phụ đề SRT 繁體中文 đã hiệu đính

## Mô tả

Skill của fredchu: pipeline một lệnh biến video/audio thành phụ đề SRT 繁體中文 (Đài Loan) đã hiệu đính — tải YouTube bằng yt-dlp, nhận dạng giọng nói (Breeze/Whisper, VibeVoice), OCR khung hình lấy thuật ngữ, LLM hiệu đính từng đoạn, hậu xử lý rồi mux phụ đề vào video bằng ffmpeg; có chế độ --learn để học thuật ngữ.

## Điểm mạnh

- Pipeline đầy đủ 5 bước tự động, có bước phát hiện và sửa ảo giác ASR
- Học thuật ngữ từ slide/OCR và tích lũy bảng thuật ngữ
- Có test suite và CHANGELOG, đang phát triển tích cực (v1.18.0)

## Từ khóa

SRT, phụ đề, ASR, Whisper, yt-dlp, 繁體中文

## Đầu vào

Link YouTube hoặc file video/audio; thuật ngữ/slide (tùy chọn)

## Đầu ra

File .srt 繁體中文 đã hiệu đính, video .mkv đã mux phụ đề

## Giới hạn

Cần yt-dlp, ffmpeg, ASR local (Breeze/VibeVoice) hoặc cloud; chạy nhiều bước nên tốn thời gian với video dài; repo ít star, độ tin cậy cộng đồng chưa cao

## Nguồn

https://github.com/fredchu/srt-skill/blob/main/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 09/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (45251 ký tự, kéo ngày 2026-12-07) — xem file source.md cùng thư mục.
