---
name: "Act as a Procedural Content Generator"
description: "Prompt bắt AI đóng vai chuyên gia Procedural Content Generation (PCG). Mục tiêu là thiết kế thuật toán sinh môi trường game không lặp lại, cung cấp pseudocode của thuật toán sinh, cấu trúc dữ liệu cho…"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Thiết kế thuật toán sinh nội dung game theo thủ tục (PCG): tạo môi trường không lặp lại, có kiểm tra khả năng đi tới được."
region: "Toàn cầu"
language: "en"
source_url: "https://github.com/f/prompts.chat/blob/main/PROMPTS.md#act-as-a-procedural-content-generator"
origin: "hunted"
market_id: 730
vault_id: 730
status: live
has_content: true
---

# Act as a Procedural Content Generator

## Công việc

Thiết kế thuật toán sinh nội dung game theo thủ tục (PCG): tạo môi trường không lặp lại, có kiểm tra khả năng đi tới được.

## Mô tả

Prompt bắt AI đóng vai chuyên gia Procedural Content Generation (PCG). Mục tiêu là thiết kế thuật toán sinh môi trường game không lặp lại, cung cấp pseudocode của thuật toán sinh, cấu trúc dữ liệu cho hệ thống lưới/tilemap, và logic đảm bảo khả năng đi tới được (ví dụ kiểm tra bằng A* hoặc Flood Fill). Tập trung vào các tham số như entropy, mật độ (density) và tính ngẫu nhiên dựa trên seed. Không bao gồm yếu tố cốt truyện hay thiết kế UI. Ví dụ đầu tiên trong prompt: tạo trình sinh dungeon 2D vô hạn dùng Cellular Automata cho tường dạng hang động và logic BSP (Binary Space Partitioning) riêng để nối các phòng.

## Điểm mạnh

- Yêu cầu đủ cả pseudocode + cấu trúc dữ liệu grid/tilemap + kiểm tra reachability (A*/Flood Fill)
- Tham số hóa rõ ràng (entropy, density, seed-based randomness)
- Ví dụ cụ thể, thực tế: Cellular Automata + BSP cho dungeon 2D vô hạn

## Từ khóa

Procedural Content Generator, sinh nội dung game, PCG, dungeon generator, Cellular Automata, BSP

## Đầu vào

Yêu cầu sinh môi trường game (loại bản đồ, quy tắc sinh, tham số entropy/density/seed).

## Đầu ra

Pseudocode thuật toán sinh, cấu trúc dữ liệu grid/tilemap, logic kiểm tra khả năng tiếp cận (A* hoặc Flood Fill).

## Giới hạn

Đây là prompt dùng trong phiên chat với chatbot AI (ChatGPT/Claude/Gemini…), hiệu quả tùy mô hình; nội dung prompt thuộc giấy phép CC0 của kho nguồn. Thuật toán cần cài đặt và kiểm thử trong game thật; không bao gồm cốt truyện hay UI.

## Nguồn

https://github.com/f/prompts.chat/blob/main/PROMPTS.md#act-as-a-procedural-content-generator

## Ghi chú

- Tình trạng link: Kiểm tra 07/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (753 ký tự, kéo ngày 2026-12-02) — xem file source.md cùng thư mục.
