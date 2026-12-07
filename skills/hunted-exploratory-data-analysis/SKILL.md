---
name: "exploratory-data-analysis"
description: "Skill phân tích khám phá dữ liệu (EDA) có giới hạn, chạy cục bộ trên các file khoa học được hỗ trợ rõ ràng. Hỗ trợ hồ sơ CSV/TSV/JSON đã khử nhạy cảm; tuỳ chọn NumPy, HDF5, FASTA/FASTQ và kiểm tra met…"
group: "Dữ liệu & Phân tích"
field: "Phân tích dữ liệu"
job: "Phân tích khám phá dữ liệu khoa học cục bộ, có giới hạn: hồ sơ CSV/JSON, thiếu dữ liệu, ngoại lệ."
region: "Toàn cầu"
language: "en"
source_url: "https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/exploratory-data-analysis/SKILL.md"
origin: "hunted"
market_id: 785
vault_id: 785
status: live
has_content: true
---

# exploratory-data-analysis

## Công việc

Phân tích khám phá dữ liệu khoa học cục bộ, có giới hạn: hồ sơ CSV/JSON, thiếu dữ liệu, ngoại lệ.

## Mô tả

Skill phân tích khám phá dữ liệu (EDA) có giới hạn, chạy cục bộ trên các file khoa học được hỗ trợ rõ ràng. Hỗ trợ hồ sơ CSV/TSV/JSON đã khử nhạy cảm; tuỳ chọn NumPy, HDF5, FASTA/FASTQ và kiểm tra metadata hình ảnh cơ bản; kiểm tra thiếu dữ liệu/rò rỉ (missingness/leakage), ngoại lệ và độ nhạy phép biến đổi; khung báo cáo EDA chặt chẽ. Định dạng khác chỉ tham khảo và định dạng lạ sẽ từ chối (fail closed). Giấy phép MIT; CLI lõi cần Python 3.11+.

## Điểm mạnh

- Ranh giới rõ ràng: định dạng không hỗ trợ thì từ chối thay vì đoán mò
- Kiểm tra rò rỉ và thiếu dữ liệu ngay từ bước khám phá
- Chạy cục bộ, dữ liệu nhạy cảm được khử trước khi phân tích

## Từ khóa

exploratory data analysis, EDA, phân tích khám phá, CSV, missing data, outlier

## Đầu vào

File dữ liệu khoa học được hỗ trợ (CSV/TSV/JSON, tuỳ chọn NumPy/HDF5/FASTA), đã khử thông tin nhạy cảm

## Đầu ra

Báo cáo EDA: hồ sơ dữ liệu, thiếu dữ liệu/rò rỉ, ngoại lệ, độ nhạy biến đổi và khung báo cáo chặt chẽ

## Giới hạn

Chỉ xử lý định dạng được hỗ trợ rõ ràng, định dạng lạ bị từ chối; cần Python 3.11+ cho CLI lõi; dữ liệu phải khử nhạy cảm trước

## Nguồn

https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/exploratory-data-analysis/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 07/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (14715 ký tự, kéo ngày 2026-12-04) — xem file source.md cùng thư mục.
