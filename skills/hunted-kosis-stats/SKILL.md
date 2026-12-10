---
name: "kosis-stats"
description: "Skill tìm và tra cứu bảng thống kê chính thức của Hàn Quốc qua KOSIS Open API của 국가데이터처 (Cơ quan Dữ liệu Quốc gia, kosis.kr): tìm bảng thống kê rồi xem metadata, dữ liệu và tài liệu dung lượng lớn. D…"
group: "Dữ liệu & Phân tích"
field: "Phân tích dữ liệu"
job: "Tra cứu thống kê chính thức của Hàn Quốc (dân số, hộ gia đình, giá cả, việc làm…) qua KOSIS Open API."
region: "Hàn Quốc"
language: "ko"
source_url: "https://github.com/NomaDamas/k-skill/blob/main/kosis-stats/SKILL.md"
origin: "hunted"
market_id: 665
vault_id: 665
status: live
has_content: true
---

# kosis-stats

## Công việc

Tra cứu thống kê chính thức của Hàn Quốc (dân số, hộ gia đình, giá cả, việc làm…) qua KOSIS Open API.

## Mô tả

Skill tìm và tra cứu bảng thống kê chính thức của Hàn Quốc qua KOSIS Open API của 국가데이터처 (Cơ quan Dữ liệu Quốc gia, kosis.kr): tìm bảng thống kê rồi xem metadata, dữ liệu và tài liệu dung lượng lớn. Dùng khi người dùng hỏi số liệu thống kê chính thức của Hàn Quốc (dân số, hộ gia đình, giá cả, việc làm…), không dùng để phân tích hay vẽ biểu đồ. Thuộc repo k-skill (NomaDamas), giấy phép MIT.

## Điểm mạnh

- Số liệu chính thức từ cổng thống kê quốc gia KOSIS
- Tra được cả metadata và dữ liệu bảng lớn
- Bao phủ dân số, hộ gia đình, giá cả, việc làm và nhiều lĩnh vực khác

## Từ khóa

KOSIS, 국가통계포털, thống kê Hàn Quốc, dân số, việc làm, số liệu chính thức

## Đầu vào

Chủ đề hoặc tên bảng thống kê cần tra (dân số, giá cả, việc làm…)

## Đầu ra

Số liệu thống kê chính thức từ KOSIS kèm nguồn bảng và metadata

## Giới hạn

Chỉ tra cứu số liệu, không phân tích hay vẽ biểu đồ; cần biết đúng tên/chủ đề bảng thống kê; cần chạy qua CLI @nomadamas/k-skill

## Nguồn

https://github.com/NomaDamas/k-skill/blob/main/kosis-stats/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 10/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (1609 ký tự, kéo ngày 2026-11-30) — xem file source.md cùng thư mục.
