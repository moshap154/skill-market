---
name: "bopomofo-rescue"
description: "Skill của Oliviaiii: phát hiện và khôi phục văn bản vô tình gõ bằng bàn phím注音 (Bopomofo/Zhuyin) khi bộ gõ đang kẹt ở chế độ tiếng Anh — ví dụ gõ \"你好嗎\" thành su3cl3a8 — rồi giải mã ngược lại thành tiế…"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Khôi phục văn bản gõ nhầm bằng bàn phím注音"
region: "Đài Loan"
language: "zh-TW"
source_url: "https://github.com/Oliviaiii/bopomofo-rescue/blob/main/SKILL.md"
origin: "hunted"
market_id: 839
vault_id: 846
status: live
has_content: true
---

# bopomofo-rescue

## Công việc

Khôi phục văn bản gõ nhầm bằng bàn phím注音

## Mô tả

Skill của Oliviaiii: phát hiện và khôi phục văn bản vô tình gõ bằng bàn phím注音 (Bopomofo/Zhuyin) khi bộ gõ đang kẹt ở chế độ tiếng Anh — ví dụ gõ "你好嗎" thành su3cl3a8 — rồi giải mã ngược lại thành tiếng Trung phồn thể để người dùng không phải gõ lại.

## Điểm mạnh

- Giải mã xác định bằng script Python + từ điển注音 (~5MB), có điểm tin cậy, không đoán mò
- Có quy tắc loại trừ để không nhầm code, URL, git hash, CLI flag thành注音亂碼
- Giải quyết đúng nỗi đau đặc thù của dev Đài Loan dùng注音 khi prompt AI

## Từ khóa

注音, Bopomofo, Zhuyin, 注音亂碼, 輸入法, IME

## Đầu vào

Đoạn text chứa token ASCII lạ (chữ + số xen kẽ, phím thanh điệu 3/4/6/7)

## Đầu ra

Văn bản 繁體中文 đã khôi phục + tiếp tục yêu cầu gốc của người dùng

## Giới hạn

Cần Python 3 và script + từ điển đi kèm repo; chỉ xử lý注音, không xử lý các bộ gõ khác; repo mới, chưa có star

## Nguồn

https://github.com/Oliviaiii/bopomofo-rescue/blob/main/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 08/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (4790 ký tự, kéo ngày 2026-12-07) — xem file source.md cùng thư mục.
