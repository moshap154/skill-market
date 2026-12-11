---
name: "scrapling"
description: "Skill hướng dẫn agent dùng framework Scrapling (Python) để lấy dữ liệu web: request HTTP nhanh, trình duyệt ẩn danh render JavaScript, qua được Cloudflare Turnstile, phân tích bằng CSS/XPath, xuất JSO…"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Lấy dữ liệu từ website tĩnh và động rồi xuất thành bảng hoặc Markdown"
region: "Toàn cầu"
language: "en"
source_url: "https://github.com/D4Vinci/Scrapling/tree/main/agent-skill"
origin: "custom"
market_id: 759
vault_id: 760
status: live
has_content: true
---

# scrapling

## Công việc

Lấy dữ liệu từ website tĩnh và động rồi xuất thành bảng hoặc Markdown

## Mô tả

Skill hướng dẫn agent dùng framework Scrapling (Python) để lấy dữ liệu web: request HTTP nhanh, trình duyệt ẩn danh render JavaScript, qua được Cloudflare Turnstile, phân tích bằng CSS/XPath, xuất JSON/CSV/Markdown. Có MCP server và CLI để agent tự tra API thay vì đoán theo kiến thức cũ.

## Điểm mạnh

- Một thư viện làm đủ: lấy, render, phân tích, xuất
- Qua được trang động và chống bot cơ bản
- Có MCP server và skill để agent tra API mới nhất

## Từ khóa

scrape, web scraping, Python, MCP, crawler

## Đầu vào

URL cần lấy + trường dữ liệu cần trích

## Đầu ra

Dữ liệu đã trích (JSON/CSV/Markdown) hoặc crawler hoàn chỉnh

## Giới hạn

Cần cài Python + Scrapling; trình duyệt ẩn danh cần Playwright/Chrome; phải tôn trọng robots.txt; proxy và giải CAPTCHA là dịch vụ trả phí ngoài

## Nguồn

https://github.com/D4Vinci/Scrapling/tree/main/agent-skill

## Ghi chú

- Tình trạng link: Kiểm tra 11/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (1720 ký tự, kéo ngày 2026-12-03) — xem file source.md cùng thư mục.
