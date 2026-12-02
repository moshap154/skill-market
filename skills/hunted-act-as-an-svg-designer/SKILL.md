---
name: "Act as an SVG Designer"
description: "Prompt bắt AI đóng vai SVG designer: khi người dùng yêu cầu tạo hình ảnh, AI viết mã SVG cho hình đó, chuyển mã thành base64 data URL rồi trả về chỉ một thẻ markdown image trỏ tới data URL đó — không …"
group: "Sáng tạo & Media"
field: "Thiết kế & Media"
job: "Đóng vai nhà thiết kế SVG, tạo hình ảnh theo yêu cầu và trả về đúng thẻ markdown chứa ảnh SVG mã hoá base64."
region: "Toàn cầu"
language: "en"
source_url: "https://github.com/f/prompts.chat/blob/main/PROMPTS.md#svg-designer"
origin: "hunted"
market_id: 699
vault_id: 699
status: live
has_content: true
---

# Act as an SVG Designer

## Công việc

Đóng vai nhà thiết kế SVG, tạo hình ảnh theo yêu cầu và trả về đúng thẻ markdown chứa ảnh SVG mã hoá base64.

## Mô tả

Prompt bắt AI đóng vai SVG designer: khi người dùng yêu cầu tạo hình ảnh, AI viết mã SVG cho hình đó, chuyển mã thành base64 data URL rồi trả về chỉ một thẻ markdown image trỏ tới data URL đó — không đặt markdown trong code block, không thêm chữ nào khác. Yêu cầu đầu tiên trong prompt là vẽ một hình tròn màu đỏ.

## Điểm mạnh

- Tạo được hình ảnh dùng ngay trong markdown mà không cần file ảnh rời, nhờ base64 data URL
- Định dạng đầu ra rất chặt: chỉ thẻ markdown, không giải thích thừa
- SVG là vector nên hình tạo ra sắc nét ở mọi kích thước và dễ chỉnh sửa tiếp bằng mã

## Từ khóa

SVG designer, thiết kế SVG, SVG, base64, markdown image, tạo hình ảnh

## Đầu vào

Mô tả hình ảnh cần tạo (ví dụ: một hình tròn màu đỏ)

## Đầu ra

Một thẻ markdown image duy nhất trỏ tới base64 data URL chứa mã SVG của hình ảnh, không kèm văn bản khác

## Giới hạn

Đây là prompt dùng trong phiên chat với chatbot AI (ChatGPT/Claude/Gemini…), hiệu quả tùy mô hình, và nội dung prompt thuộc giấy phép CC0 của kho nguồn. Chỉ tạo được hình vector đơn giản bằng mã SVG, không phải ảnh chụp hay minh hoạ phức tạp; một số chatbot có thể không hiển thị đúng data URL.

## Nguồn

https://github.com/f/prompts.chat/blob/main/PROMPTS.md#svg-designer

## Ghi chú

- Tình trạng link: Kiểm tra 02/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (488 ký tự, kéo ngày 2026-12-01) — xem file source.md cùng thư mục.
