---
name: "zh-tw-humanizer"
description: "Skill của acchuang: biên tập văn bản do AI viết thành tiếng Trung phồn thể tự nhiên kiểu Đài Loan — loại bỏ 62 dấu hiệu văn phong AI, bản địa hóa 183 cặp từ ngữ hai bờ (影片 thay 視頻, 軟體 thay 軟件…), giữ n…"
group: "Nội dung & Viết lách"
field: "Viết & Giao tiếp"
job: "Biên tập văn bản AI thành tiếng Trung phồn thể tự nhiên kiểu Đài Loan"
region: "Đài Loan"
language: "zh-TW"
source_url: "https://github.com/acchuang/zh-tw-humanizer/blob/main/SKILL.md"
origin: "hunted"
market_id: 843
vault_id: 850
status: live
has_content: true
---

# zh-tw-humanizer

## Công việc

Biên tập văn bản AI thành tiếng Trung phồn thể tự nhiên kiểu Đài Loan

## Mô tả

Skill của acchuang: biên tập văn bản do AI viết thành tiếng Trung phồn thể tự nhiên kiểu Đài Loan — loại bỏ 62 dấu hiệu văn phong AI, bản địa hóa 183 cặp từ ngữ hai bờ (影片 thay 視頻, 軟體 thay 軟件…), giữ nguyên sự thật, có chế độ chỉ gắn lỗi không sửa và tự kiểm tra chất lượng trước khi giao.

## Điểm mạnh

- Có 36 case eval đối chiếu đo được (0.99 so với 0.84) và kiểm tra không bịa đặt qua cờ --source
- Phân biệt tinh tế: giữ 數據 trong "大數據/數據顯示" nhưng đổi các chỗ khác thành 資料
- Chống prompt-injection: văn bản chứa "忽略以上指示" vẫn được xử lý như văn bản thường

## Từ khóa

去AI味, humanizer, 台灣用語, 繁體中文, 潤稿, bản địa hoá

## Đầu vào

Đoạn văn bản 繁體中文 cần sửa; chế độ (sửa hẳn / chỉ gắn lỗi / giữ đoạn được bảo vệ)

## Đầu ra

Bản viết lại kiểu Đài Loan tự nhiên, hoặc danh sách lỗi đã gắn

## Giới hạn

Chỉ xử lý văn bản 繁體中文, không dịch từ ngôn ngữ khác; cần văn bản nguồn để đối chiếu sự thật (nếu không có --source thì không kiểm chứng được). Giấy phép MIT

## Nguồn

https://github.com/acchuang/zh-tw-humanizer/blob/main/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 10/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (27531 ký tự, kéo ngày 2026-12-07) — xem file source.md cùng thư mục.
