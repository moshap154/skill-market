---
name: "track-record"
description: "Skill vòng lặp hiệu chuẩn phán đoán: chỉ ghi những phán đoán quan trọng, thực sự không chắc chắn và có thể quan sát kết quả sau này — ghi dưới dạng 'đặt cược rằng…' kèm xác suất số (cấm tính từ mơ hồ …"
group: "Kỹ thuật & Code"
field: "Quy trình & kỷ luật agent"
job: "Ghi lại các phán đoán quan trọng của AI kèm xác suất số, đối chiếu với thực tế sau đó và rút thành quy tắc từ sai lệch lặp lại."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/datasets/LucioLiu/track-record/resolve/main/SKILL.md"
origin: "hunted"
market_id: 709
vault_id: 709
status: live
has_content: true
---

# track-record

## Công việc

Ghi lại các phán đoán quan trọng của AI kèm xác suất số, đối chiếu với thực tế sau đó và rút thành quy tắc từ sai lệch lặp lại.

## Mô tả

Skill vòng lặp hiệu chuẩn phán đoán: chỉ ghi những phán đoán quan trọng, thực sự không chắc chắn và có thể quan sát kết quả sau này — ghi dưới dạng 'đặt cược rằng…' kèm xác suất số (cấm tính từ mơ hồ như 'likely'), mốc kích hoạt đối chiếu quan sát được và mức tin cậy HIGH/MED/LOW. Khi tới hạn thì bắt buộc đối chiếu ngay, đánh dấu không thể đối chiếu, hoặc gia hạn có giới hạn với mốc mới; người đối chiếu phải độc lập với ngữ cảnh phán đoán ban đầu để tránh tự chấm điểm. Thiên lệch lặp lại đủ ngưỡng sẽ được nâng thành quy tắc, quy tắc bị vi phạm tiếp sẽ nâng thành cơ chế cưỡng chế.

## Điểm mạnh

- Buộc AI đối mặt với phán đoán cũ bằng bằng chứng thực tế thay vì chạy mãi theo cảm tính chưa từng kiểm chứng
- Cơ chế đối chiếu cưỡng chế: hết hạn phải chọn 1 trong 3 hướng, không có lựa chọn 'đợi thêm'
- Ngưỡng nâng cấp định lượng rõ ràng (thiên lệch lặp ≥2 lần → quy tắc; quy tắc vi phạm ≥1 lần → cơ chế)

## Từ khóa

track-record, calibration, prediction ledger, hiệu chuẩn phán đoán, sổ phán đoán, bias

## Đầu vào

Phán đoán quan trọng, không chắc chắn của AI (dự đoán, lựa chọn công nghệ, đánh giá rủi ro) kèm căn cứ, xác suất số và mốc kích hoạt đối chiếu quan sát được.

## Đầu ra

Sổ phán đoán (ledger) dạng bảng Markdown, các mục đã đối chiếu kèm kết quả thực tế, và quy tắc/cơ chế được rút ra từ thiên lệch lặp lại.

## Giới hạn

Chỉ là kỷ luật, không kèm engine tự đối chiếu hay backend thống kê; file references viết bằng tiếng Trung; không ghi phán đoán hiển nhiên hoặc không có sự kiện đối chiếu; giấy phép PolyForm Noncommercial 1.0.0 (chỉ dùng phi thương mại); thuộc hệ sinh thái Hugging Face.

## Nguồn

https://huggingface.co/datasets/LucioLiu/track-record/resolve/main/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 09/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (16443 ký tự, kéo ngày 2026-12-01) — xem file source.md cùng thư mục.
