---
name: "baoyu-image-gen"
description: "Skill tạo ảnh dùng AI SDK với nhiều nhà cung cấp: OpenAI GPT Image 2, Azure OpenAI, Google, OpenRouter, DashScope (Aliyun Tongyi Wanxiang 通义万象), MiniMax, Jimeng (即梦), Seedream (豆包), Replicate và Z.AI.…"
group: "Sáng tạo & Media"
field: "Thiết kế & Media"
job: "Tạo ảnh bằng AI qua nhiều nhà cung cấp (OpenAI, Google, DashScope, Jimeng, Seedream...)."
region: "Trung Quốc"
language: "en"
source_url: "https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-image-gen/SKILL.md"
origin: "archived"
market_id: 599
vault_id: 599
status: archived
has_content: true
---

# baoyu-image-gen

## Công việc

Tạo ảnh bằng AI qua nhiều nhà cung cấp (OpenAI, Google, DashScope, Jimeng, Seedream...).

## Mô tả

Skill tạo ảnh dùng AI SDK với nhiều nhà cung cấp: OpenAI GPT Image 2, Azure OpenAI, Google, OpenRouter, DashScope (Aliyun Tongyi Wanxiang 通义万象), MiniMax, Jimeng (即梦), Seedream (豆包), Replicate và Z.AI. Hỗ trợ text-to-image, ảnh tham chiếu, tỉ lệ khung hình, kích thước tùy chỉnh, tạo hàng loạt và preset chất lượng. Tự chọn nhà cung cấp theo key có sẵn (mặc định ưu tiên Google rồi OpenAI, Azure, OpenRouter, DashScope...), DashScope dùng model qwen-image-2.0-pro được ghi là mạnh về chữ Trung/Anh, Z.AI dùng glm-image hợp poster và ảnh nhiều chữ.

## Điểm mạnh

- Một lệnh dùng chung cho 11 nhà cung cấp, tự chọn provider theo key có sẵn
- Hỗ trợ ảnh tham chiếu và tạo hàng loạt (batch) với nhiều worker
- Có provider Trung Quốc mạnh về chữ tiếng Trung (DashScope qwen-image, Jimeng, Seedream)

## Từ khóa

image generation, tạo ảnh AI, text-to-image, GPT Image, DashScope, Jimeng, Seedream

## Đầu vào

Prompt mô tả ảnh, đường dẫn ảnh đầu ra (--image, bắt buộc); tùy chọn --provider, --model, --ar, --size, --quality, --ref, --batchfile, --jobs

## Đầu ra

File ảnh đã tạo tại đường dẫn chỉ định (hỗ trợ batch ra nhiều ảnh)

## Giới hạn

Cần API key của nhà cung cấp đã chọn (tốn phí theo nhà cung cấp); Replicate mỗi request chỉ lưu đúng 1 ảnh; Jimeng và Z.AI không hỗ trợ ảnh tham chiếu; Seedream chỉ hỗ trợ ảnh tham chiếu từ bản 4.0/4.5/5.0

## Nguồn

https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-image-gen/SKILL.md

## Ghi chú

- Tình trạng link: Tự lưu trữ ngày 29/11/2026: link nguồn lỗi 2 lần kiểm liên tiếp (Link nguồn trả mã 503.)
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (16524 ký tự, kéo ngày 2026-11-28) — xem file source.md cùng thư mục.
