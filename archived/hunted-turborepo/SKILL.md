---
name: "turborepo"
description: "Skill của Philtz (philtzjp/skills, MIT): cấu hình và vận hành monorepo bằng Turborepo và pnpm — tách apps và packages, phụ thuộc nội bộ bằng workspace:*, tsconfig dùng chung, package theo trách nhiệm,…"
group: "Tự động hoá ứng dụng"
field: "Code & DevOps"
job: "Cấu hình và vận hành monorepo bằng Turborepo + pnpm theo quy ước team Nhật."
region: "Nhật Bản"
language: "ja"
source_url: "https://github.com/philtzjp/skills/blob/main/.agents/skills/turborepo/SKILL.md"
origin: "archived"
market_id: 630
vault_id: 630
status: archived
has_content: true
---

# turborepo

## Công việc

Cấu hình và vận hành monorepo bằng Turborepo + pnpm theo quy ước team Nhật.

## Mô tả

Skill của Philtz (philtzjp/skills, MIT): cấu hình và vận hành monorepo bằng Turborepo và pnpm — tách apps và packages, phụ thuộc nội bộ bằng workspace:*, tsconfig dùng chung, package theo trách nhiệm, định nghĩa task và cache trong turbo.json, tạo package.json bằng lệnh pnpm, đưa cả project phi-JavaScript (Cargo, Go) vào monorepo. Package manager thống nhất pnpm, chỉ commit pnpm-lock.yaml. Dùng khi thêm package, sửa turbo.json, pnpm-workspace.yaml, tsconfig hoặc đổi cấu trúc apps/packages. SKILL.md hoàn toàn bằng tiếng Nhật.

## Điểm mạnh

- Cấu trúc monorepo chuẩn: apps/packages tách bạch, phụ thuộc nội bộ workspace:*
- Task và cache trong turbo.json giúp build/test nhanh và tái sử dụng
- Cả project phi-JS (Cargo, Go) cũng đưa được vào cùng monorepo

## Từ khóa

Turborepo, pnpm, モノレポ, monorepo, workspace, turbo.json, quản lý monorepo

## Đầu vào

Yêu cầu thêm package, sửa turbo.json, pnpm-workspace.yaml, tsconfig, hoặc đổi cấu trúc apps/packages

## Đầu ra

Cấu trúc monorepo và cấu hình build/cache đúng quy ước, package.json tạo bằng pnpm

## Giới hạn

Gắn với Turborepo + pnpm; turbo.json đổi tên key theo phiên bản nên khi bí phải tra tài liệu mới

## Nguồn

https://github.com/philtzjp/skills/blob/main/.agents/skills/turborepo/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 19/12/2026: link nguồn vẫn lỗi (Link nguồn trả mã 404.) Lỗi liên tiếp 3 lần — giữ trong lưu trữ.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (4935 ký tự, kéo ngày 2026-11-29) — xem file source.md cùng thư mục.
