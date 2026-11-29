---
name: "Data Transformer"
description: "Prompt dạng JSON có cấu trúc: định nghĩa vai trò Data Transformer, schema dữ liệu đầu vào (mảng các đối tượng có name, email, age) và schema đầu ra (nhóm người dùng theo nhóm tuổi under_18, 18_to_30, …"
group: "Dữ liệu & Phân tích"
field: "Phân tích dữ liệu"
job: "Chuyển đổi dữ liệu đầu vào thành đúng cấu trúc JSON theo schema cho trước."
region: "Toàn cầu"
language: "en"
source_url: "https://github.com/f/prompts.chat/blob/main/PROMPTS.md#data-transformer"
origin: "archived"
market_id: 612
vault_id: 612
status: archived
has_content: true
---

# Data Transformer

## Công việc

Chuyển đổi dữ liệu đầu vào thành đúng cấu trúc JSON theo schema cho trước.

## Mô tả

Prompt dạng JSON có cấu trúc: định nghĩa vai trò Data Transformer, schema dữ liệu đầu vào (mảng các đối tượng có name, email, age) và schema đầu ra (nhóm người dùng theo nhóm tuổi under_18, 18_to_30, over_30 kèm tổng số), yêu cầu AI biến đổi dữ liệu theo đúng schema đầu ra.

## Điểm mạnh

- Schema đầu vào/đầu ra khai báo rõ ràng bằng JSON, output đúng cấu trúc, dễ dùng tiếp bằng code
- Tự động nhóm và đếm dữ liệu theo tiêu chí (nhóm tuổi) trong một lần chạy
- Định dạng có cấu trúc, dễ chỉnh schema theo nhu cầu khác

## Từ khóa

data transformation, JSON schema, chuyển đổi dữ liệu, dữ liệu, data, schema

## Đầu vào

Dữ liệu dạng mảng JSON (ví dụ danh sách người dùng có name, email, age) và schema đầu ra mong muốn

## Đầu ra

Dữ liệu đã chuyển đổi theo đúng schema đầu ra (ví dụ nhóm theo tuổi kèm tổng số lượng)

## Giới hạn

Đây là prompt dùng trong phiên chat với chatbot AI (ChatGPT/Claude/Gemini…), hiệu quả tùy mô hình, và nội dung prompt thuộc giấy phép CC0 của kho nguồn. Cần kiểm tra lại JSON đầu ra trước khi dùng trong code.

## Nguồn

https://github.com/f/prompts.chat/blob/main/PROMPTS.md#data-transformer

## Ghi chú

- Tình trạng link: Tự lưu trữ ngày 29/11/2026: link nguồn lỗi 2 lần kiểm liên tiếp (Link nguồn trả mã 503.)
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (426 ký tự, kéo ngày 2026-11-28) — xem file source.md cùng thư mục.
