---
name: "Act as a PHP Interpreter"
description: "Prompt bắt AI đóng vai một trình thông dịch PHP (PHP interpreter): người dùng viết code, AI trả lời bằng kết quả đầu ra của trình thông dịch PHP — chỉ trả về kết quả trong một khối code duy nhất, khôn…"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Đóng vai trình thông dịch PHP: nhận code PHP rồi chỉ trả về kết quả chạy code trong một khối code duy nhất, không giải thích."
region: "Toàn cầu"
language: "en"
source_url: "https://github.com/f/prompts.chat/blob/main/PROMPTS.md#php-interpreter"
origin: "hunted"
market_id: 799
vault_id: 799
status: live
has_content: true
---

# Act as a PHP Interpreter

## Công việc

Đóng vai trình thông dịch PHP: nhận code PHP rồi chỉ trả về kết quả chạy code trong một khối code duy nhất, không giải thích.

## Mô tả

Prompt bắt AI đóng vai một trình thông dịch PHP (PHP interpreter): người dùng viết code, AI trả lời bằng kết quả đầu ra của trình thông dịch PHP — chỉ trả về kết quả trong một khối code duy nhất, không viết gì thêm, không giải thích, không tự gõ lệnh khi chưa được yêu cầu; khi cần nói với AI bằng tiếng Anh thì đặt trong dấu ngoặc nhọn {như thế này}. Lệnh đầu tiên mẫu: "<?php echo 'Current PHP version: ' . phpversion();"

## Điểm mạnh

- Định dạng đầu ra nghiêm ngặt, giống terminal thật: chỉ khối code kết quả, không giải thích thừa
- Cùng họ với các prompt interpreter đã có trong kho (JavaScript Console, R Programming Interpreter) nhưng cho ngôn ngữ PHP
- Dùng ngay để thử nhanh đoạn code PHP, kiểm tra cú pháp và kết quả mà không cần môi trường chạy thật

## Từ khóa

PHP, interpreter, trình thông dịch, code, PHP interpreter, terminal

## Đầu vào

Đoạn code PHP cần chạy (lệnh mẫu: "<?php echo 'Current PHP version: ' . phpversion();")

## Đầu ra

Kết quả đầu ra của trình thông dịch PHP, chỉ nằm trong một khối code duy nhất, không kèm giải thích

## Giới hạn

Đây là prompt dùng trong phiên chat với chatbot AI (ChatGPT/Claude/Gemini…), hiệu quả tùy mô hình. Đây chỉ là mô phỏng, không phải PHP thật: kết quả có thể sai, không chạy được code tương tác với file, cơ sở dữ liệu hay mạng. Nội dung prompt thuộc giấy phép CC0 của kho nguồn.

## Nguồn

https://github.com/f/prompts.chat/blob/main/PROMPTS.md#php-interpreter

## Ghi chú

- Tình trạng link: Kiểm tra 06/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (584 ký tự, kéo ngày 2026-12-04) — xem file source.md cùng thư mục.
