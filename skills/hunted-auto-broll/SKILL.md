---
name: "auto-broll"
description: "Skill biên tập B-roll tự động cho video talking-head, podcast, tutorial và video faceless YouTube/TikTok: đọc transcript có timestamp từng từ, agent chọn cutaway cho từng khoảnh khắc cụ thể (vật, hành…"
group: "Sáng tạo & Media"
field: "Video & Hoạt hình"
job: "Tự động chèn B-roll/cutaway vào video talking-head, podcast hoặc video faceless, cắt đúng từng từ trong lời thoại."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/spaces/headvox/miragea-skills/resolve/main/skills/auto-broll/SKILL.md"
origin: "hunted"
market_id: 741
vault_id: 741
status: live
has_content: true
---

# auto-broll

## Công việc

Tự động chèn B-roll/cutaway vào video talking-head, podcast hoặc video faceless, cắt đúng từng từ trong lời thoại.

## Mô tả

Skill biên tập B-roll tự động cho video talking-head, podcast, tutorial và video faceless YouTube/TikTok: đọc transcript có timestamp từng từ, agent chọn cutaway cho từng khoảnh khắc cụ thể (vật, hành động, con số, địa điểm), script cắt B-roll đúng từ được nói, giữ nguyên audio người nói, phủ kín khung hình (16:9/9:16), thêm hiệu ứng Ken Burns chậm cho ảnh tĩnh, cảnh báo flash cut/hook bị che/B-roll quá nhiều, xuất MP4 kèm EDL chuẩn CMX 3600 cho Premiere Pro/DaVinci Resolve/Avid. Dùng clip/ảnh của chính người dùng hoặc stock miễn phí Pexels; chế độ faceless đọc kịch bản bằng giọng clone Miragea trước rồi phủ B-roll toàn bộ. Nhận diện giọng nói và TTS bằng Miragea; Python chuẩn + ffmpeg, không cần thêm LLM key.

## Điểm mạnh

- Cắt B-roll đúng từng từ (word-anchored), không lệch nhịp lời thoại; audio người nói giữ nguyên tuyệt đối
- Có bước kiểm tra miễn phí (check) báo lỗi bắt buộc sửa và lời khuyên trước khi render
- Xuất kèm EDL CMX 3600 + manifest JSON nên làm tiếp được trong Premiere/Resolve; transcript được cache và dùng chung với các skill video khác nên chỉ tính phí nhận diện một lần

## Từ khóa

auto-broll, B-roll, cutaway, video editing, talking-head, podcast, faceless video, Premiere Pro, EDL, Pexels

## Đầu vào

Video gốc (talking-head/podcast) hoặc kịch bản (chế độ faceless), thư viện clip/ảnh B-roll của người dùng, MIRAGEA_API_KEY (và PEXELS_API_KEY miễn phí nếu dùng stock).

## Đầu ra

MP4 đã chèn B-roll, file EDL CMX 3600, manifest JSON (vị trí, độ dài, từ neo, cảnh báo của từng cutaway); ở chế độ faceless thêm file thuyết minh .wav.

## Giới hạn

Thuộc hệ sinh thái Hugging Face, space headvox/miragea-skills, giấy phép MIT. Cần MIRAGEA_API_KEY + Python 3.9+ + ffmpeg; nhận diện giọng nói chạy trên cloud Miragea (chỉ tải lên track audio 16kHz mono, không tải video). Agent chỉ chọn footage từ những gì thấy được (tên file, frame đầu) — không tự sinh video; một lớp B-roll toàn khung, chưa có picture-in-picture; stock Pexels theo giấy phép Pexels.

## Nguồn

https://huggingface.co/spaces/headvox/miragea-skills/resolve/main/skills/auto-broll/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 07/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (5404 ký tự, kéo ngày 2026-12-02) — xem file source.md cùng thư mục.
