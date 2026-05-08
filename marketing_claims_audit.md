# Marketing Claims Audit — Ứng dụng Thuế TNCN bằng AI

**Ngày rà soát:** 2026-05-08
**Người rà soát:** Khanh Nguyễn (Founder)

## Bảng claim audit

| # | Câu gốc | Vị trí | Mức | Evidence hiện có | Honest version | Action |
|---|---------|--------|-----|------------------|----------------|--------|
| 1 | "AI hiểu 100% mọi luật thuế TNCN" | Landing hero | C | Chưa kiểm thử toàn bộ edge case của luật. | "AI được đào tạo trên Luật Thuế TNCN hiện hành để hỗ trợ tra cứu nhanh" | Fix tuần này |
| 2 | "Thay thế hoàn toàn dịch vụ kế toán đắt đỏ" | Ads Facebook | C | AI chỉ mới hỗ trợ quyết toán, chưa làm được dịch vụ trọn gói hay ký thay. | "Hỗ trợ tự làm hồ sơ quyết toán thuế chỉ với 15 phút thay vì phải thuê ngoài" | Fix tuần này |
| 3 | "Tự động lấy lại tiền hoàn thuế lớn nhất cho bạn" | Sub-heading | C | Hoàn thuế phụ thuộc số liệu thực tế, AI không thể tự "lấy lại" mà chỉ tính toán. | "Gợi ý cách phân bổ giảm trừ để tối ưu số thuế theo đúng quy định" | Fix tuần này |
| 4 | "AI đọc chính xác 100% thông tin chứng từ" | Tính năng OCR | C | AI OCR vẫn có độ lệch nhất định, cóFallback UX. | "AI tự động trích xuất thông tin, người dùng cần xác nhận lại các ô được bôi đỏ" | Fix tuần này |
| 5 | "Đảm bảo không bị phạt thuế" | Chốt sale | C | Người dùng tự kê khai sai, Tổng cục thuế vẫn phạt. | "Giảm thiểu sai sót tính toán khi điền tờ khai thuế TNCN" | Fix tuần này |

## Thống kê
- Tổng số claim: 5
- Mức A: 0
- Mức B: 0
- Mức C: 5

## TOP 3 priority sửa ngay
1. Sửa câu "AI hiểu 100% luật thuế" trên Landing Page để tránh bị bắt lỗi Lừa dối khách hàng (Điều 198).
2. Xóa hoặc sửa chữ "Đảm bảo không bị phạt thuế" trong kịch bản Sale để không ôm rủi ro pháp lý.
3. Thay thế các từ mang tính cam kết tuyệt đối như "100%", "Thay thế hoàn toàn".
