---
name: "firebase-basics"
description: "Skill nền tảng của Google (Firebase): hướng dẫn cài Firebase CLI, kiểm tra phiên bản (firebase-tools@latest --version), đăng nhập CLI (kể cả --no-localhost), tạo project, chọn project (firebase use) v…"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Cài đặt và đăng nhập Firebase CLI, tạo/chọn project và tải file cấu hình app để bắt đầu dùng Firebase."
region: "Toàn cầu"
language: "en"
source_url: "https://github.com/firebase/agent-skills/blob/main/skills/firebase-basics/SKILL.md"
origin: "hunted"
market_id: 864
vault_id: 871
status: live
has_content: true
---

# firebase-basics

## Công việc

Cài đặt và đăng nhập Firebase CLI, tạo/chọn project và tải file cấu hình app để bắt đầu dùng Firebase.

## Mô tả

Skill nền tảng của Google (Firebase): hướng dẫn cài Firebase CLI, kiểm tra phiên bản (firebase-tools@latest --version), đăng nhập CLI (kể cả --no-localhost), tạo project, chọn project (firebase use) và tải file cấu hình app (google-services.json, GoogleService-Info.plist). Chỉ dùng cho các bước CLI nền tảng này — không dùng cho Hosting deploy, Firestore, Auth, App Hosting, Data Connect, Crashlytics hay Remote Config (các mảng đó có skill riêng). File có mục Prerequisites, nguyên tắc sử dụng Firebase, References và Common Issues.

## Điểm mạnh

- Tác giả là Google LLC, bám đúng CLI và quy trình Firebase hiện hành
- Phạm vi hẹp và rõ ràng — chỉ làm bước nền tảng, tránh lẫn với các skill Firebase chuyên sâu
- Có mục Common Issues cho lỗi đăng nhập/tạo project thường gặp

## Từ khóa

firebase-basics, Firebase, Firebase CLI, google-services.json, project Firebase, cài đặt Firebase

## Đầu vào

Nhu cầu bắt đầu dùng Firebase, tài khoản Google, tên project hoặc file cấu hình app cần tải

## Đầu ra

Firebase CLI đã cài và đăng nhập, project đã tạo/chọn, file google-services.json / GoogleService-Info.plist đã tải

## Giới hạn

Chỉ làm bước nền tảng, không deploy/hosting/auth/database — các việc đó cần skill Firebase riêng; cần tài khoản Google và quyền tạo project. Giấy phép repo Apache-2.0. Skill thuộc hệ sinh thái Hugging Face (phát hiện qua tag agent-skills trên Hub).

## Nguồn

https://github.com/firebase/agent-skills/blob/main/skills/firebase-basics/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 10/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (8290 ký tự, kéo ngày 2026-12-07) — xem file source.md cùng thư mục.
