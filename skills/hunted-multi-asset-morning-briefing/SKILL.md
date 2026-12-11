---
name: "multi-asset-morning-briefing"
description: "Skill viết bản tin buổi sáng đa tài sản (멀티에셋 모닝 브리핑): tự kiểm chứng độc lập phiên giao dịch gần nhất đã kết thúc ở Mỹ và Hàn Quốc, rồi tổng hợp cổ phiếu toàn cầu, lãi suất, ngoại hối (FX), hàng hóa (…"
group: "Dữ liệu & Phân tích"
field: "Phân tích dữ liệu"
job: "Soạn bản tin sáng đa tài sản (cổ phiếu, lãi suất, FX, hàng hóa, biến động) cho thị trường Mỹ–Hàn."
region: "Triều Tiên"
language: "ko"
source_url: "https://github.com/NomaDamas/k-skill/blob/main/multi-asset-morning-briefing/SKILL.md"
origin: "hunted"
market_id: 725
vault_id: 725
status: live
has_content: true
---

# multi-asset-morning-briefing

## Công việc

Soạn bản tin sáng đa tài sản (cổ phiếu, lãi suất, FX, hàng hóa, biến động) cho thị trường Mỹ–Hàn.

## Mô tả

Skill viết bản tin buổi sáng đa tài sản (멀티에셋 모닝 브리핑): tự kiểm chứng độc lập phiên giao dịch gần nhất đã kết thúc ở Mỹ và Hàn Quốc, rồi tổng hợp cổ phiếu toàn cầu, lãi suất, ngoại hối (FX), hàng hóa (원자재), biến động thị trường (변동성) và kênh lan truyền sang Hàn Quốc, kèm lịch 5 ngày giao dịch tới — trình bày trong 7 mục có gắn link nguồn. Không cần đăng nhập hay API key.

## Điểm mạnh

- Kiểm chứng độc lập từng phiên Mỹ–Hàn trước khi viết, hạn chế số liệu sai
- 7 mục có link nguồn — kiểm chứng được từng nhận định
- Không cần đăng nhập hay API key

## Từ khóa

모닝 브리핑, bản tin sáng, đa tài sản, thị trường Mỹ, thị trường Hàn Quốc, FX, hàng hóa

## Đầu vào

Ngày cần làm bản tin (mặc định là sáng hôm nay); thị trường quan tâm (tùy chọn).

## Đầu ra

Bản tin sáng 7 mục: cổ phiếu, lãi suất, FX, hàng hóa, biến động, kênh lan truyền sang Hàn Quốc, lịch 5 ngày giao dịch tới, kèm link nguồn.

## Giới hạn

Chỉ tổng hợp và trình bày thông tin thị trường, không khuyến nghị đầu tư; chất lượng phụ thuộc nguồn dữ liệu công khai từng phiên. Repo k-skill giấy phép MIT.

## Nguồn

https://github.com/NomaDamas/k-skill/blob/main/multi-asset-morning-briefing/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 11/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (1733 ký tự, kéo ngày 2026-12-02) — xem file source.md cùng thư mục.
