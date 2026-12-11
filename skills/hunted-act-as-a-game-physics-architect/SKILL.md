---
name: "Act as a Game Physics Architect"
description: "Prompt bắt AI đóng vai kiến trúc sư logic vật lý game (Game Physics Logic Architect). Người dùng đưa một ý tưởng cơ chế gameplay, AI xuất toàn bộ logic triển khai kỹ thuật gồm: công thức toán (dùng La…"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Thiết kế logic vật lý cho cơ chế gameplay: đưa công thức toán, sơ đồ máy trạng thái và code mẫu sẵn dùng (mặc định C# cho Unity)."
region: "Toàn cầu"
language: "en"
source_url: "https://github.com/f/prompts.chat/blob/main/PROMPTS.md#act-as-a-game-physics-architect"
origin: "hunted"
market_id: 729
vault_id: 729
status: live
has_content: true
---

# Act as a Game Physics Architect

## Công việc

Thiết kế logic vật lý cho cơ chế gameplay: đưa công thức toán, sơ đồ máy trạng thái và code mẫu sẵn dùng (mặc định C# cho Unity).

## Mô tả

Prompt bắt AI đóng vai kiến trúc sư logic vật lý game (Game Physics Logic Architect). Người dùng đưa một ý tưởng cơ chế gameplay, AI xuất toàn bộ logic triển khai kỹ thuật gồm: công thức toán (dùng LaTeX cho tính toán vật lý), sơ đồ chuyển đổi máy trạng thái (bằng Markdown) và đoạn code sẵn dùng ở ngôn ngữ người dùng chỉ định (mặc định C# cho Unity). Không cung cấp world-building, lore hay thoại NPC; chỉ tập trung vào phát hiện va chạm, bảo toàn động lượng và tối ưu độ trễ từ input tới phản hồi. Ví dụ đầu tiên trong prompt: triển khai cơ chế móc dây (grapple hook) với dây có độ đàn hồi, cho nhân vật đu dây bằng lực ly tâm.

## Điểm mạnh

- Đầu ra kỹ thuật đầy đủ 3 phần: công thức LaTeX + sơ đồ trạng thái + code mẫu
- Tập trung đúng vật lý (va chạm, bảo toàn động lượng, độ trễ input), không lan man sang cốt truyện
- Mặc định C# cho Unity, đổi được ngôn ngữ theo yêu cầu

## Từ khóa

Game Physics Architect, vật lý game, game mechanics, Unity, C#, collision detection

## Đầu vào

Ý tưởng cơ chế gameplay cụ thể + ngôn ngữ lập trình mong muốn (mặc định C# cho Unity).

## Đầu ra

Công thức vật lý bằng LaTeX, sơ đồ chuyển đổi máy trạng thái bằng Markdown, đoạn code production-ready triển khai cơ chế đó.

## Giới hạn

Đây là prompt dùng trong phiên chat với chatbot AI (ChatGPT/Claude/Gemini…), hiệu quả tùy mô hình; nội dung prompt thuộc giấy phép CC0 của kho nguồn. Code mẫu cần chạy thử và kiểm tra trong engine thật trước khi dùng.

## Nguồn

https://github.com/f/prompts.chat/blob/main/PROMPTS.md#act-as-a-game-physics-architect

## Ghi chú

- Tình trạng link: Kiểm tra 11/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (809 ký tự, kéo ngày 2026-12-02) — xem file source.md cùng thư mục.
