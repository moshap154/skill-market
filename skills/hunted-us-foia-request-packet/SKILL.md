---
name: "us-foia-request-packet"
description: "Skill chuẩn bị gói yêu cầu FOIA/Privacy Act liên bang Mỹ từ nguồn chính thức (5 U.S.C. § 552, § 552a, hướng dẫn của DOJ Office of Information Policy, FOIA.gov): tổ chức thông tin người yêu cầu, lập bả…"
group: "Pháp lý & Tuân thủ"
field: "Hồ sơ công & Dân quyền"
job: "Soạn gói hồ sơ yêu cầu thông tin theo luật FOIA và Privacy Act liên bang Mỹ, có tra cứu cơ quan giữ hồ sơ."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/datasets/dislove/calegal/resolve/main/plugins/us-civil-rights-public-records/skills/us-foia-request-packet/SKILL.md"
origin: "hunted"
market_id: 736
vault_id: 736
status: live
has_content: true
---

# us-foia-request-packet

## Công việc

Soạn gói hồ sơ yêu cầu thông tin theo luật FOIA và Privacy Act liên bang Mỹ, có tra cứu cơ quan giữ hồ sơ.

## Mô tả

Skill chuẩn bị gói yêu cầu FOIA/Privacy Act liên bang Mỹ từ nguồn chính thức (5 U.S.C. § 552, § 552a, hướng dẫn của DOJ Office of Information Policy, FOIA.gov): tổ chức thông tin người yêu cầu, lập bảng định tuyến cơ quan (dùng FOIA.gov agency finder), checklist mô tả hồ sơ, phạm vi ngày, hạng mục phí, xin miễn phí, xin xử lý nhanh, và các cờ rủi ro kháng cáo. Chỉ chuẩn bị hồ sơ và bàn giao cho luật sư/người vận động FOIA có kinh nghiệm soát — không tự nộp đơn, không quyết miễn trừ, không soạn kháng cáo/kiện tụng cuối cùng.

## Điểm mạnh

- Định tuyến cơ quan bằng FOIA.gov và trang liên hệ hiện hành, không đoán cơ quan giữ hồ sơ theo trí nhớ
- Tách bạch FOIA (hồ sơ công) với Privacy Act (hồ sơ về chính người yêu cầu, cần xác minh danh tính/ủy quyền)
- Mọi kết luận về miễn trừ, phí, xử lý nhanh, kháng cáo đều gắn cờ bắt buộc soát lại

## Từ khóa

FOIA, Privacy Act, yêu cầu hồ sơ công, Mỹ, public records, civil rights, DOJ, FOIA.gov

## Đầu vào

Tên/liên hệ người yêu cầu, trạng thái xác minh danh tính, cơ quan/thành phần mục tiêu, chủ đề hồ sơ, khoảng ngày, số hồ sơ đã biết, yêu cầu trước đó, lý do khẩn cấp, hạng mục phí, ngôn ngữ yêu cầu đề xuất.

## Đầu ra

Gói yêu cầu FOIA gồm bảng định tuyến cơ quan, checklist nội dung yêu cầu, bảng liên hệ cơ quan, checklist bằng chứng, điểm số tin cậy, mục cần luật sư soát, khoảng trống chưa rõ và bước tiếp theo.

## Giới hạn

Thuộc hệ sinh thái Hugging Face, dataset dislove/calegal, giấy phép AGPL-3.0-or-later. Không tự nộp đơn, kháng cáo, kiện tụng hay liên hệ cơ quan khi chưa được duyệt; cần luật sư/người vận động FOIA soát trước các hồ sơ nhạy cảm. Chỉ áp dụng FOIA liên bang Mỹ, trích dẫn theo kiểu Bluebook.

## Nguồn

https://huggingface.co/datasets/dislove/calegal/resolve/main/plugins/us-civil-rights-public-records/skills/us-foia-request-packet/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 03/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (11965 ký tự, kéo ngày 2026-12-02) — xem file source.md cùng thư mục.
