---
name: "databricks-cost-leak-hunter"
description: "Skill kiểm toán workspace Databricks để tìm tiền rò rỉ theo 4 loại: cluster không tự tắt (auto_termination_minutes = 0), job định kỳ chạy trên All-Purpose thay vì Jobs Compute (~$0.55/DBU so với ~$0.1…"
group: "Dữ liệu & Phân tích"
field: "Phân tích dữ liệu"
job: "Truy tìm rò rỉ chi phí Databricks (DBU lãng phí, cluster nhàn rỗi, warehouse quá cỡ) và xuất báo cáo FinOps xếp hạng theo đô la."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/datasets/JLongshore/databricks-cost-leak-hunter/resolve/main/SKILL.md"
origin: "hunted"
market_id: 712
vault_id: 712
status: live
has_content: true
---

# databricks-cost-leak-hunter

## Công việc

Truy tìm rò rỉ chi phí Databricks (DBU lãng phí, cluster nhàn rỗi, warehouse quá cỡ) và xuất báo cáo FinOps xếp hạng theo đô la.

## Mô tả

Skill kiểm toán workspace Databricks để tìm tiền rò rỉ theo 4 loại: cluster không tự tắt (auto_termination_minutes = 0), job định kỳ chạy trên All-Purpose thay vì Jobs Compute (~$0.55/DBU so với ~$0.15/DBU), cluster quá cỡ chạy dưới 25% CPU, và phí premium Photon (~2×) không có tăng tốc tương ứng. Số liệu đô la lấy từ system.billing.usage nối system.billing.list_prices (không ước đoán), phân biệt rõ chi tiêu đã xác nhận/ước tính/có nguy cơ, tính toán bằng script đi kèm thay vì để LLM tự nhẩm số, và xuất báo cáo theo mẫu CFO-grokkable kèm hạng mục khắc phục.

## Điểm mạnh

- Số đô la là số thật từ bảng billing của khách, không ước đoán, và tách bạch confirmed/estimated/at-risk để CFO không nhầm
- Pipeline detect → compute → rank → report với SQL mẫu sẵn cho cả 4 loại rò rỉ
- Kiểm tra quyền (grant chain) ngay từ đầu và dừng lại báo đúng quyền thiếu thay vì lỗi giữa chừng

## Từ khóa

databricks-cost-leak-hunter, Databricks, FinOps, cost optimization, DBU, tối ưu chi phí cloud, chi phí Databricks

## Đầu vào

Workspace Databricks Premium/Enterprise có Unity Catalog, quyền đọc system.billing.usage + system.billing.list_prices + system.compute, Databricks CLI đã xác thực, DATABRICKS_WAREHOUSE_ID, MCP databricks-workspace-mcp (tùy chọn nhưng nên có).

## Đầu ra

Báo cáo cost-leak-report.md xếp hạng rò rỉ theo đô la/tháng, tách chi tiêu đã xác nhận và ước tính/có nguy cơ, kèm nguyên nhân và cách khắc phục cho từng mục.

## Giới hạn

Cần workspace Premium/Enterprise + Unity Catalog (Standard không có system tables); cần metastore-admin cấp quyền đọc bảng billing; cần token Databricks (DATABRICKS_HOST + DATABRICKS_TOKEN hoặc databricks auth login); giấy phép MIT theo frontmatter; thuộc hệ sinh thái Hugging Face.

## Nguồn

https://huggingface.co/datasets/JLongshore/databricks-cost-leak-hunter/resolve/main/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 07/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (18601 ký tự, kéo ngày 2026-12-01) — xem file source.md cùng thư mục.
