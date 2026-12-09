---
name: "article-to-video"
description: "Skill biến bài viết thành video explainer faceless không cần mô hình video: mỗi tiêu đề thành một cảnh có thẻ tiêu đề, mỗi câu được đọc bằng giọng clone của chính người tạo (Miragea TTS), xuất file SR…"
group: "Sáng tạo & Media"
field: "Video & Hoạt hình"
job: "Biến bài blog/newsletter/markdown thành video giải thích có thuyết minh bằng giọng clone AI, kèm thẻ chữ và file phụ đề SRT."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/spaces/headvox/miragea-skills/resolve/main/skills/article-to-video/SKILL.md"
origin: "hunted"
market_id: 740
vault_id: 740
status: live
has_content: true
---

# article-to-video

## Công việc

Biến bài blog/newsletter/markdown thành video giải thích có thuyết minh bằng giọng clone AI, kèm thẻ chữ và file phụ đề SRT.

## Mô tả

Skill biến bài viết thành video explainer faceless không cần mô hình video: mỗi tiêu đề thành một cảnh có thẻ tiêu đề, mỗi câu được đọc bằng giọng clone của chính người tạo (Miragea TTS), xuất file SRT khớp thời gian. Quy trình: kiểm tra MIRAGEA_API_KEY, cắt gọn bài còn 400–1200 từ (3–8 phút nói), xem trước bằng --dry-run, render bằng article2video.py (khổ 16:9 hoặc 9:16 cho Shorts), kiểm tra thời lượng bằng ffprobe rồi đốt phụ đề và thêm B-roll bằng skill auto-broll.

## Điểm mạnh

- Không dùng mô hình video — thẻ chữ sạch + giọng clone thật nên render trong vài giây, không lo bản quyền stock footage
- Một bài ra nhiều định dạng: video ngang 16:9, dọc 9:16 cho Shorts, kèm SRT
- Script Python chuẩn, có chế độ dry-run xem trước miễn phí

## Từ khóa

article-to-video, blog to video, faceless video, text to video, voice cloning, Miragea, ffmpeg, SRT, explainer video

## Đầu vào

File bài viết (blog post/newsletter/markdown), MIRAGEA_API_KEY, voice/actor ID đã lưu (giọng clone của người dùng), định dạng khung hình (16:9/9:16).

## Đầu ra

File MP4 video explainer có thuyết minh + thẻ chữ theo từng cảnh, file phụ đề .srt khớp thời gian.

## Giới hạn

Thuộc hệ sinh thái Hugging Face, space headvox/miragea-skills, giấy phép MIT. Cần tài khoản Miragea + MIRAGEA_API_KEY và voice ID đã lưu (chỉ clone giọng mà người dùng sở hữu hoặc được phép dùng); cần Python 3.9+ và ffmpeg. Bài nên cắt gọn 400–1200 từ; không sinh hình ảnh/video bằng AI.

## Nguồn

https://huggingface.co/spaces/headvox/miragea-skills/resolve/main/skills/article-to-video/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 09/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (2123 ký tự, kéo ngày 2026-12-02) — xem file source.md cùng thư mục.
