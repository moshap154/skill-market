---
name: "persian-rtl"
description: "Skill của mkarami313/Claude-skill (MIT). Sửa các lỗi RTL kinh điển của Claude: lật layout 2 lần (flex-row-reverse trên dir=rtl), dùng left/right thay cho logical properties, mirror nhầm icon không đượ…"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Xây, rà soát hoặc sửa giao diện web RTL tiếng Ba Tư: CSS logical, Tailwind, mirror icon, bidi, chuẩn hoá chữ/số, ngày Jalali, font — kèm script lint RTL."
region: "Iran"
language: "en"
source_url: "https://github.com/mkarami313/Claude-skill/blob/main/skills/persian-rtl/SKILL.md"
origin: "hunted"
market_id: 692
vault_id: 692
status: live
has_content: true
---

# persian-rtl

## Công việc

Xây, rà soát hoặc sửa giao diện web RTL tiếng Ba Tư: CSS logical, Tailwind, mirror icon, bidi, chuẩn hoá chữ/số, ngày Jalali, font — kèm script lint RTL.

## Mô tả

Skill của mkarami313/Claude-skill (MIT). Sửa các lỗi RTL kinh điển của Claude: lật layout 2 lần (flex-row-reverse trên dir=rtl), dùng left/right thay cho logical properties, mirror nhầm icon không được mirror, parse số Ba Tư ۱۲۳ thành NaN, lưu chữ Ả Rập ي/ك khiến tìm kiếm thất bại, định dạng ngày Gregorian thay vì Jalali. Hướng dẫn mô hình hướng (dir trên thẻ html), bảng mirror icon, chuẩn hoá ký tự/số, ZWNJ, ngày Jalali + múi giờ Asia/Tehran (UTC+03:30, không DST từ 2023), định dạng giá تومان, font Ba Tư; kèm script rtl_lint.py quét CSS/HTML/JSX và file tham chiếu css-tailwind, jalali, typography, text-data.

## Điểm mạnh

- Mô hình hướng đúng: dir trên html + logical properties/Tailwind ms-/me-/ps-/pe-, không row-reverse
- Chuẩn hoá chữ ي/ك và số Ba Tư/Ả Rập trước khi lưu/tìm kiếm — lỗi làm hỏng dữ liệu chứ không chỉ giao diện
- Kèm script lint RTL (rtl_lint.py) + tài liệu Jalali, typography, text-data

## Từ khóa

persian-rtl, RTL, giao diện Ba Tư, CSS logical, Tailwind RTL, Jalali, ZWNJ, bidi

## Đầu vào

Trang/mẫu/component web cần tạo, chuyển đổi hoặc sửa lỗi RTL cho người dùng Ba Tư

## Đầu ra

Giao diện RTL đúng chuẩn (CSS logical, icon mirror đúng, chữ/số chuẩn hoá, ngày Jalali, font Ba Tư) + báo cáo lint trước/sau

## Giới hạn

Giấy phép MIT, repo mkarami313/Claude-skill. Cần tự kiểm tra trực quan trên trình duyệt ở cả mobile và desktop với từ Ba Tư dài và nội dung Anh–Ba Tư lẫn nhau; skill không tự sửa code mà hướng dẫn agent sửa.

## Nguồn

https://github.com/mkarami313/Claude-skill/blob/main/skills/persian-rtl/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 10/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (6282 ký tự, kéo ngày 2026-12-01) — xem file source.md cùng thư mục.
