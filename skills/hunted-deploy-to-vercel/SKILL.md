---
name: "deploy-to-vercel"
description: "Skill chính thức của Vercel (v4.0.0): deploy app/website lên Vercel khi người dùng yêu cầu “deploy app”, “deploy và đưa link”, “push live” hay tạo preview deployment. Quy trình: thu thập trạng thái pr…"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Deploy ứng dụng/website lên Vercel, mặc định dạng preview, ưu tiên gắn git-push deploy lâu dài."
region: "Toàn cầu"
language: "en"
source_url: "https://github.com/vercel-labs/agent-skills/blob/main/skills/deploy-to-vercel/SKILL.md"
origin: "hunted"
market_id: 863
vault_id: 870
status: live
has_content: true
---

# deploy-to-vercel

## Công việc

Deploy ứng dụng/website lên Vercel, mặc định dạng preview, ưu tiên gắn git-push deploy lâu dài.

## Mô tả

Skill chính thức của Vercel (v4.0.0): deploy app/website lên Vercel khi người dùng yêu cầu “deploy app”, “deploy và đưa link”, “push live” hay tạo preview deployment. Quy trình: thu thập trạng thái project (git remote, đã link .vercel/ chưa, CLI đã cài và xác thực chưa, danh sách team), rồi chọn phương thức phù hợp — git push nếu đã link + có remote, vercel deploy nếu đã link nhưng chưa có remote, link trước rồi deploy nếu chưa link, hoặc vercel deploy --temporary khi không xác thực được. Luôn deploy dạng preview trừ khi người dùng yêu cầu production; có hướng dẫn riêng cho agent chạy terminal và môi trường sandbox (claude.ai, Codex) cùng mục troubleshooting.

## Điểm mạnh

- Chọn phương thức deploy theo đúng trạng thái project, tránh deploy sai cách
- Mặc định preview an toàn, chỉ production khi được yêu cầu rõ
- Có đường dự phòng không cần xác thực (--temporary) và hướng dẫn cho môi trường sandbox

## Từ khóa

deploy-to-vercel, Vercel, deploy, triển khai, preview deployment, Vercel CLI

## Đầu vào

Project cần deploy, yêu cầu deploy preview hay production, trạng thái git remote/link Vercel/CLI

## Đầu ra

Link deployment Vercel (preview mặc định), project đã link để deploy bằng git-push về sau

## Giới hạn

Cần tài khoản Vercel; deploy production phải được yêu cầu rõ; môi trường sandbox có thể gặp lỗi network egress hoặc xác thực CLI; repo không ghi license SPDX rõ ràng. Skill thuộc hệ sinh thái Hugging Face (phát hiện qua tag agent-skills trên Hub).

## Nguồn

https://github.com/vercel-labs/agent-skills/blob/main/skills/deploy-to-vercel/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 11/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (9686 ký tự, kéo ngày 2026-12-07) — xem file source.md cùng thư mục.
