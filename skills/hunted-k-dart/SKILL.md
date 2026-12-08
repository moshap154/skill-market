---
name: "k-dart"
description: "Skill tra cứu DART (hệ thống công bố điện tử của 금감원 — Cơ quan Giám sát Tài chính Hàn Quốc) với 14 endpoint: tìm kiếm công bố (공시검색), thông tin tổng quan doanh nghiệp (기업개황), báo cáo tài chính (재무제표),…"
group: "Dữ liệu & Phân tích"
field: "Phân tích dữ liệu"
job: "Tra cứu công bố thông tin doanh nghiệp niêm yết Hàn Quốc trên hệ thống DART của 금감원 (Cơ quan Giám sát Tài chính)."
region: "Triều Tiên"
language: "ko"
source_url: "https://github.com/NomaDamas/k-skill/blob/main/k-dart/SKILL.md"
origin: "hunted"
market_id: 722
vault_id: 722
status: live
has_content: true
---

# k-dart

## Công việc

Tra cứu công bố thông tin doanh nghiệp niêm yết Hàn Quốc trên hệ thống DART của 금감원 (Cơ quan Giám sát Tài chính).

## Mô tả

Skill tra cứu DART (hệ thống công bố điện tử của 금감원 — Cơ quan Giám sát Tài chính Hàn Quốc) với 14 endpoint: tìm kiếm công bố (공시검색), thông tin tổng quan doanh nghiệp (기업개황), báo cáo tài chính (재무제표), cổ tức (배당), tăng/giảm vốn (증자/감자), ý kiến kiểm toán (감사의견), báo cáo sự kiện trọng yếu (주요사항보고서) và các loại công bố khác.

## Điểm mạnh

- Tới 14 endpoint — phủ gần như toàn bộ dữ liệu công bố DART
- Nguồn chính thức từ 금감원, số liệu có độ tin cậy cao
- Bổ sung cho skill korean-stock-search đã có trong kho (giá cổ phiếu) bằng dữ liệu công bố doanh nghiệp

## Từ khóa

DART, 금감원, công bố doanh nghiệp, báo cáo tài chính, KRX, cổ tức, kiểm toán

## Đầu vào

Tên/mã doanh nghiệp; loại công bố hoặc kỳ báo cáo cần tra.

## Đầu ra

Nội dung công bố, báo cáo tài chính, thông tin cổ tức/kiểm toán/sự kiện trọng yếu của doanh nghiệp.

## Giới hạn

Chỉ doanh nghiệp công bố trên DART (chủ yếu là công ty niêm yết Hàn Quốc); không phân tích hay khuyến nghị đầu tư. Repo k-skill giấy phép MIT.

## Nguồn

https://github.com/NomaDamas/k-skill/blob/main/k-dart/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 08/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (1496 ký tự, kéo ngày 2026-12-02) — xem file source.md cùng thư mục.
