---
name: "baoyu-electron-extract"
description: "Skill trích xuất tài nguyên và mã JavaScript từ bất kỳ app Electron nào đã cài đặt, qua file app.asar của app. Khi file .js.map có nhúng sourcesContent thì khôi phục lại cây mã nguồn gốc (gồm cả TypeS…"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Trích xuất tài nguyên và mã JavaScript từ app Electron đã cài qua file app.asar."
region: "Trung Quốc"
language: "en"
source_url: "https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-electron-extract/SKILL.md"
origin: "archived"
market_id: 608
vault_id: 608
status: archived
has_content: true
---

# baoyu-electron-extract

## Công việc

Trích xuất tài nguyên và mã JavaScript từ app Electron đã cài qua file app.asar.

## Mô tả

Skill trích xuất tài nguyên và mã JavaScript từ bất kỳ app Electron nào đã cài đặt, qua file app.asar của app. Khi file .js.map có nhúng sourcesContent thì khôi phục lại cây mã nguồn gốc (gồm cả TypeScript/JSX); nếu không thì định dạng lại JS/CSS đã minify bằng Prettier tại chỗ. Luôn bỏ qua node_modules. Chạy trên macOS và Windows; nền tảng khác truyền --asar chỉ đường dẫn file. Có chế độ --dry-run xem trước không ghi gì, và xuất báo cáo extract-report.json.

## Điểm mạnh

- Khôi phục được cây mã nguồn gốc từ source map (kể cả TypeScript/JSX)
- Định dạng lại JS/CSS minify bằng Prettier khi không có source map
- Có --dry-run xem trước và báo cáo JSON đầy đủ số lượng/cảnh báo/đường dẫn

## Từ khóa

Electron, app.asar, extract, reverse engineering, source map, trích xuất mã nguồn

## Đầu vào

Tên app đã cài hoặc đường dẫn tuyệt đối (.app, thư mục cài đặt hoặc file .asar); tùy chọn --asar, --output, --force, --dry-run, --skip-format, --skip-restore

## Đầu ra

Thư mục đầu ra gồm extract-report.json, extracted/ (asar thô), extracted.unpacked/ (nếu có) và restored/ (cây mã nguồn khôi phục từ .js.map)

## Giới hạn

Chỉ dùng cho app Electron có file app.asar; khôi phục mã nguồn gốc chỉ khi .js.map nhúng sourcesContent; macOS/Windows dùng trực tiếp, nền tảng khác phải chỉ --asar; chỉ phục vụ nghiên cứu/phân tích app đã cài trên máy mình

## Nguồn

https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-electron-extract/SKILL.md

## Ghi chú

- Tình trạng link: Tự lưu trữ ngày 29/11/2026: link nguồn lỗi 2 lần kiểm liên tiếp (Link nguồn trả mã 503.)
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (7939 ký tự, kéo ngày 2026-11-28) — xem file source.md cùng thư mục.
