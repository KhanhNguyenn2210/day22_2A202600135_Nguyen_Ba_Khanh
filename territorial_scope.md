# Territorial Scope — Ứng dụng Thuế TNCN bằng AI
**Date:** 2026-05-08

## Câu hỏi 1: User EU?
- Có user EU hiện tại: 0
- Kế hoạch mở rộng EU 12 tháng: NO (Chỉ focus khách hàng kê khai Thuế TNCN tại Việt Nam)
- **Kết luận:** EU AI Act áp dụng = NO

## Câu hỏi 2: Dữ liệu Việt Nam?
### Loại dữ liệu cá nhân đang xử lý:
1. Thông tin định danh: Tên, SĐT, Email, CCCD (qua OCR)
2. Thông tin tài chính: Sao kê, Mã số thuế, Thu nhập, Biên lai khấu trừ thuế.
### Có chuyển ra nước ngoài: YES (Sử dụng OpenAI / Gemini API của Mỹ để xử lý OCR và Contextual AI)
### Kết luận: PDPL áp dụng = YES (Chắc chắn) + CTIA (Cross-border Transfer Impact Assessment) = YES

## Câu hỏi 3: Tầng rủi ro Luật AI VN?
- Phân loại: CAO (High-risk)
- Lập luận: Ứng dụng AI xử lý thông tin tài chính cá nhân và tư vấn liên quan đến kê khai nộp thuế (có thể gây ảnh hưởng quyền lợi tài chính, pháp lý với nhà nước).
- Nghĩa vụ tương ứng: Đánh giá sự phù hợp, Đăng ký CSDL AI Quốc gia, Báo cáo sự cố, Lưu log hệ thống đầy đủ.

## 4 deadlines đã note vào Notion
- [x] 1/1/2026 — PDPL hiệu lực (đã qua)
- [x] 1/3/2026 — Luật AI VN hiệu lực (đã qua)
- [ ] 2/8/2026 — EU AI Act high-risk (3 tháng nữa) -> Không áp dụng do không có khách EU
- [ ] 1/3/2027 — Hết ân hạn (10 tháng nữa) -> Phải nộp báo cáo cho Bộ KH&CN và đăng ký CTIA.
