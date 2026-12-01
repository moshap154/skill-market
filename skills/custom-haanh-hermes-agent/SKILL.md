---
name: "HAANH Hermes Agent"
description: "Quy trình tối ưu học từ Hermes Agent (Nous Research) để áp dụng lên hệ thống bot đang dùng — KHÔNG cài Hermes Agent, KHÔNG chạy model local, KHÔNG mua máy mới. Kết luận đã kiểm chứng: chạy model Herme…"
group: "Kỹ thuật & Code"
field: "AI Agent & Quy trình"
job: "Áp dụng quy trình tối ưu học từ Hermes Agent lên hệ thống bot đang dùng mà không cài Hermes Agent"
region: "Việt Nam"
language: "vi"
source_url: ""
origin: "custom"
market_id: 651
vault_id: 651
status: live
has_content: false
---

# HAANH Hermes Agent

## Công việc

Áp dụng quy trình tối ưu học từ Hermes Agent lên hệ thống bot đang dùng mà không cài Hermes Agent

## Mô tả

Quy trình tối ưu học từ Hermes Agent (Nous Research) để áp dụng lên hệ thống bot đang dùng — KHÔNG cài Hermes Agent, KHÔNG chạy model local, KHÔNG mua máy mới. Kết luận đã kiểm chứng: chạy model Hermes local trên VM nhỏ là không khả thi (RAM khả dụng 0,5–0,9 GB, model 3B nhỏ nhất ~2 GB, context tối thiểu 64K cần thêm ~4 GB KV cache); khả thi là dùng khung làm bộ điều phối gọi model qua API (Hermes 4 405B $1/$3, Hermes 3 70B $0,70/$0,70 mỗi 1M token). Ba quy trình mới: (a) vòng học khép kín — skill do agent tự viết sau mỗi việc; (b) bộ nhớ bền qua các phiên (MEMORY.md ~2.200 ký tự + USER.md ~1.375 ký tự + tìm kiếm FTS5) để nhớ giá shop, khách quen, ca sửa trước; (c) khung không khóa model — đổi Hermes → Claude → GPT theo từng việc mà không dựng lại bot. Kèm lan can an toàn (duyệt từng cái, fail-closed 300s, cấm cứng, write-safe-root) và lộ trình 4 giai đoạn làm trước — đo — mới tự động hóa.

## Điểm mạnh

- Vòng học khép kín: skill do agent tự viết sau mỗi việc làm xong
- Bộ nhớ bền: MEMORY.md/USER.md + FTS5 nhớ giá shop, khách quen, ca sửa trước
- Không khóa model: đổi Hermes → Claude → GPT theo từng việc mà không dựng lại bot
- Lan can an toàn: duyệt từng cái, fail-closed 300s, danh sách cấm cứng
- Lộ trình 4 giai đoạn: làm trước — đo — mới tự động hóa

## Từ khóa

Hermes Agent, vòng học khép kín, bộ nhớ bền, không khóa model, AI agent, quy trình, bot team

## Đầu vào

Hệ thống bot đang dùng (đội bot 10 tầng, Chợ Skill, VM Monitor, Trung tâm điều hành); bản nghiên cứu Hermes Agent; danh sách việc cần áp dụng quy trình

## Đầu ra

Bản kế hoạch áp dụng 3 quy trình lên hệ thống hiện có; kho ca sửa có cấu trúc; bảng định tuyến model theo từng loại việc

## Giới hạn

Không cài Hermes Agent; không chạy model local trên VM nhỏ (RAM khả dụng dưới 1 GB); không có tích hợp Facebook sẵn; một số số liệu chưa kiểm chứng (Hermes 4 70B trên OpenRouter, giá Nous Portal, footprint RAM thực tế của khung)

## Nguồn

—

## Ghi chú

- Kho Lưu Trữ chưa có nội dung gốc đầy đủ cho skill này (chỉ có metadata).
