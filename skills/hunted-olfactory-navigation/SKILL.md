---
name: "olfactory-navigation"
description: "Skill diễn giải chuỗi đọc cảm biến mùi Scentience OPU theo thời gian để điều hướng robot/UAV tới nguồn mùi: tính đặc trưng tín hiệu (xu hướng ngắn/dài, độ ngắt quãng, peak SNR) trên cửa sổ trượt 10–30…"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Điều hướng robot/UAV xuyên qua luồng mùi (odor plume) bằng cách phân loại trạng thái tiếp xúc mùi từ cảm biến Scentience OPU."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/datasets/kordelfrance/scentience-olfaction-skills/resolve/main/olfactory-navigation/SKILL.md"
origin: "hunted"
market_id: 739
vault_id: 739
status: live
has_content: true
---

# olfactory-navigation

## Công việc

Điều hướng robot/UAV xuyên qua luồng mùi (odor plume) bằng cách phân loại trạng thái tiếp xúc mùi từ cảm biến Scentience OPU.

## Mô tả

Skill diễn giải chuỗi đọc cảm biến mùi Scentience OPU theo thời gian để điều hướng robot/UAV tới nguồn mùi: tính đặc trưng tín hiệu (xu hướng ngắn/dài, độ ngắt quãng, peak SNR) trên cửa sổ trượt 10–30 mẫu, phân loại trạng thái plume thành NEAR_SOURCE / APPROACHING / CONTACT_TURBULENT / LOST_PLUME / UNKNOWN theo ma trận quyết định (kèm hysteresis 3 mẫu liên tiếp), rồi đề xuất hành động điều hướng (advance / hold_and_cast / cast_upwind / slow_and_densify / hold) kèm độ tin cậy và lý do, ở định dạng JSON cho bộ điều khiển động cơ. Hỗ trợ mô phỏng bằng Scentience Plume Environment (gym-compatible).

## Điểm mạnh

- Ma trận phân loại trạng thái rõ ràng, có công thức tính đặc trưng và code Python mẫu đầy đủ
- Chống nhiễu tốt: hysteresis 3 mẫu, không hành động theo spike đơn lẻ, dùng giá trị chuẩn hóa thay vì nồng độ tuyệt đối
- Trả về JSON có cấu trúc kèm confidence để bộ điều khiển tự quyết định mức độ thực thi

## Từ khóa

olfactory navigation, điều hướng khứu giác, odor plume, robot, UAV, Scentience, source localization, plume tracking

## Đầu vào

Cửa sổ trượt các đọc cảm biến Scentience OPU (JSON qua BLE/Sockets API), hợp chất mục tiêu (mặc định VOC, hoặc NH3/H2S…), vector gió (tùy chọn), trạng thái tiếp xúc trước đó.

## Đầu ra

JSON gồm trạng thái plume, độ tin cậy tiếp xúc, hành động điều hướng đề xuất, độ tin cậy, tóm tắt lý do và các đặc trưng tín hiệu.

## Giới hạn

Thuộc hệ sinh thái Hugging Face, dataset kordelfrance/scentience-olfaction-skills (101 lượt tải), giấy phép Apache 2.0. Cần phần cứng cảm biến Scentience OPU hoặc môi trường mô phỏng; phụ thuộc skill ble-device để lấy dữ liệu. Chỉ đưa khuyến nghị, không ra lệnh trực tiếp cho bộ điều khiển; bỏ qua 60 giây khởi động cảm biến; mất tín hiệu ≠ không có nguồn mùi.

## Nguồn

https://huggingface.co/datasets/kordelfrance/scentience-olfaction-skills/resolve/main/olfactory-navigation/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 08/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (9170 ký tự, kéo ngày 2026-12-02) — xem file source.md cùng thư mục.
