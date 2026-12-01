---
name: "agent-phone-use"
description: "Skill hướng dẫn agent tự lo toàn bộ phía Windows để điều khiển điện thoại Android qua Wi-Fi tin cậy: cài scrcpy chính chủ, ghép nối ADB không dây bằng mã 6 số tạm thời qua dịch vụ mDNS _adb-tls-pairin…"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Thiết lập và vận hành điều khiển điện thoại/tablet Android từ Windows qua Wi-Fi nội bộ bằng scrcpy và ADB không dây."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/datasets/LucioLiu/agent-phone-use/resolve/main/skill/agent-phone-use/SKILL.md"
origin: "hunted"
market_id: 704
vault_id: 704
status: live
has_content: true
---

# agent-phone-use

## Công việc

Thiết lập và vận hành điều khiển điện thoại/tablet Android từ Windows qua Wi-Fi nội bộ bằng scrcpy và ADB không dây.

## Mô tả

Skill hướng dẫn agent tự lo toàn bộ phía Windows để điều khiển điện thoại Android qua Wi-Fi tin cậy: cài scrcpy chính chủ, ghép nối ADB không dây bằng mã 6 số tạm thời qua dịch vụ mDNS _adb-tls-pairing._tcp / _adb-tls-connect._tcp, tạo shortcut khởi động không cần terminal, tự kiểm tra và xử lý lỗi (mất kết nối, trùng shortcut, đổi IP). Người dùng chỉ cần bật Tùy chọn nhà phát triển/Gỡ lỗi không dây và cung cấp mã ghép nối. Chỉ hỗ trợ Windows 10/11 + Android 11+, không hỗ trợ iOS/macOS/Linux. Mã ghép nối được xử lý qua biến môi trường, không ghi log hay đưa vào lịch sử lệnh.

## Điểm mạnh

- Người dùng chỉ làm 2 việc trên điện thoại, agent lo hết phía máy tính
- Ghép nối an toàn: mã 6 số truyền qua stdin/biến môi trường, không lộ trong log hay lịch sử lệnh
- Kèm script PowerShell sẵn (ghép nối, khởi động, cài shortcut) và runbook chẩn đoán lỗi thường gặp

## Từ khóa

agent-phone-use, scrcpy, ADB, Wireless debugging, Android, điều khiển điện thoại, mirror Android, gỡ lỗi không dây

## Đầu vào

Máy Windows 10/11, điện thoại/tablet Android 11+ cùng Wi-Fi tin cậy, mã ghép nối 6 số do người dùng cung cấp, quyền điều khiển điện thoại.

## Đầu ra

Đường điều khiển Windows → Android hoạt động (scrcpy mirror + điều khiển), shortcut khởi động một chạm, báo cáo hoàn thành không lộ mã/endpoint.

## Giới hạn

Chỉ Windows 10/11 + Android 11+, không hỗ trợ iOS/macOS/Linux; cần Wi-Fi tin cậy, không dùng Wi-Fi công cộng; không vượt qua màn hình khóa, sinh trắc học, thanh toán hay DRM; giấy phép PolyForm Noncommercial 1.0.0 theo file LICENSE (chỉ dùng phi thương mại) — lưu ý thẻ metadata của dataset ghi MIT nhưng file LICENSE ghi PolyForm; thuộc hệ sinh thái Hugging Face, nhiều skill cần tài khoản Hub/token HF hoặc CLI hf.

## Nguồn

https://huggingface.co/datasets/LucioLiu/agent-phone-use/resolve/main/skill/agent-phone-use/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 01/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (6349 ký tự, kéo ngày 2026-12-01) — xem file source.md cùng thư mục.
