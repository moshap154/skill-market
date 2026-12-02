---
name: "dont-reinvent"
description: "Skill dont-reinvent của Lucio Liu: dạy agent tự trang bị năng lực mới — tìm skill đã có trước khi xây mới, cài đặt đúng tầng, tùy biến tự do, và đúc kết (sediment) các phương pháp tốt trở lại thành sk…"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Dạy agent tự học năng lực mới: tìm skill có sẵn trước khi tự xây, cài đúng tầng, rồi đúc kết phương pháp tốt trở lại."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/datasets/LucioLiu/agent-skills/resolve/main/dont-reinvent/SKILL.md"
origin: "hunted"
market_id: 650
vault_id: 650
status: live
has_content: true
---

# dont-reinvent

## Công việc

Dạy agent tự học năng lực mới: tìm skill có sẵn trước khi tự xây, cài đúng tầng, rồi đúc kết phương pháp tốt trở lại.

## Mô tả

Skill dont-reinvent của Lucio Liu: dạy agent tự trang bị năng lực mới — tìm skill đã có trước khi xây mới, cài đặt đúng tầng, tùy biến tự do, và đúc kết (sediment) các phương pháp tốt trở lại thành skill. Kích hoạt khi agent đối mặt nhiệm vụ cần năng lực chưa có, hoặc khi agent nói 'Tôi không làm được X' / cần năng lực mới / muốn cài skill. Thông điệp cốt lõi: tìm bánh xe có sẵn trước khi tự chế một cái.

## Điểm mạnh

- Ngăn agent tự xây lại thứ đã có: quy trình tìm → cài đúng tầng → tùy biến → đúc kết lại
- Có SOP kèm theo (SOP.md) nên hành vi tự học của agent được chuẩn hóa, không tùy hứng
- Có bản tiếng Trung (SKILL.zh-CN.md), dùng được cho agent đa ngôn ngữ

## Từ khóa

dont reinvent, đừng phát minh lại, tự học, self-learning, cài skill, agent capability

## Đầu vào

Nhiệm vụ cần năng lực agent chưa có, hoặc tín hiệu 'không làm được X'

## Đầu ra

Năng lực mới được trang bị từ skill có sẵn (đã cài đúng tầng) hoặc phương pháp tốt được đúc kết lại thành skill

## Giới hạn

Skill thuộc hệ sinh thái Hugging Face (dataset LucioLiu/agent-skills, giấy phép PolyForm Noncommercial 1.0.0 — chỉ dùng phi thương mại). Chỉ phát huy khi có kho skill để tìm; nếu không tìm thấy skill phù hợp thì agent vẫn phải tự xây.

## Nguồn

https://huggingface.co/datasets/LucioLiu/agent-skills/resolve/main/dont-reinvent/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 02/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (10083 ký tự, kéo ngày 2026-11-29) — xem file source.md cùng thư mục.
