---
name: "luopan"
description: "Skill nghiên cứu ngành và nghiên cứu công ty dạng router (罗盘): nhập một ngành thì giúp thấy rõ dòng tiền, quyền lực và cơ hội; nhập một công ty thì xác nhận mục đích đầu tư hay求职 trước rồi mới判断 công …"
group: "Dữ liệu & Phân tích"
field: "Phân tích dữ liệu"
job: "Nghiên cứu ngành và công ty để判断 có đáng đầu tư hoặc ứng tuyển không"
region: "Trung Quốc"
language: "zh-CN"
source_url: "https://github.com/zhangxiaoqiang1991/luopan"
origin: "hunted"
market_id: 875
vault_id: 882
status: live
has_content: true
---

# luopan

## Công việc

Nghiên cứu ngành và công ty để判断 có đáng đầu tư hoặc ứng tuyển không

## Mô tả

Skill nghiên cứu ngành và nghiên cứu công ty dạng router (罗盘): nhập một ngành thì giúp thấy rõ dòng tiền, quyền lực và cơ hội; nhập một công ty thì xác nhận mục đích đầu tư hay求职 trước rồi mới判断 công ty có đáng mua, đáng vào làm hay không. Không xuất bách khoa mà xuất判断. Phương pháp chặt: phân cấp nguồn tin A/B/C, ma trận đa góc nhìn, đối kháng kiểm chứng (người挑刺 soát lại bản thảo) và nguyên tắc trung thực (không bịa số liệu, thiếu dữ liệu thì ghi rõ công khai thông tin có hạn). Dữ liệu tài chính lấy từ API chính thức của Tencent自选股 (bao phủ sâu cổ phiếu A và Hồng Kông); kèm 3 case thật (đầu tư NVIDIA,求职 ByteDance, Tencent hai hướng) và 4 báo cáo ngành mẫu.

## Điểm mạnh

- Router một入口 tự phân biệt nghiên cứu ngành hay nghiên cứu công ty, với công ty thì hỏi rõ mục đích đầu tư/tìm việc trước khi làm
- Phương pháp chặt: phân cấp nguồn tin, ma trận đa góc nhìn, kiểm chứng đối kháng và nguyên tắc trung thực, không bịa số liệu
- Dữ liệu tài chính từ API chính thức Tencent自选股, kèm 3 case thật và 4 báo cáo ngành mẫu

## Từ khóa

luopan, 罗盘, nghiên cứu ngành, nghiên cứu công ty, nghiên cứu đầu tư, nghiên cứu求职, phân cấp nguồn tin

## Đầu vào

Tên một ngành hoặc một công ty (thêm mục đích đầu tư/tìm việc nếu có; JD/offer nếu muốn判断求职 sâu)

## Đầu ra

Báo cáo判断 có cấu trúc (判断 cốt lõi, phân bố quyền lực, phân tích công ty, triển vọng/hành động), xuất 3 định dạng HTML/Markdown/JSON; với công ty thì tách riêng kết luận đầu tư và求职

## Giới hạn

Không phải lời khuyên đầu tư — README nhấn mạnh công ty tốt chưa chắc giá tốt, cần xem biên an toàn, và判断求职 chỉ quyết định có đáng tiếp tục phỏng vấn; dữ liệu công ty chưa niêm yết hạn chế, không dùng tin đồn để ghép số liệu giả; cần giữ nguyên cấu trúc thư mục khi cài (file SKILL.md gốc tải thư mục modes).

## Nguồn

https://github.com/zhangxiaoqiang1991/luopan

## Ghi chú

- Tình trạng link: Kiểm tra 08/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (2413 ký tự, kéo ngày 2026-12-07) — xem file source.md cùng thư mục.
