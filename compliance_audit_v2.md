# Compliance Audit v2 (AI-Augmented) — Ứng dụng Thuế TNCN bằng AI

**Ngày:** 2026-05-08

### VI PHẠM 1: Marketing thổi phồng tính chính xác của AI
- **Luật áp dụng:** Bộ luật Hình sự VN
- **Điều:** Điều 198 (Lừa dối khách hàng)
- **Bằng chứng trong sản phẩm:** Landing page ghi "AI đọc chính xác 100% thông tin chứng từ" và "Thay thế hoàn toàn dịch vụ kế toán".
- **Pattern khớp với:** Vụ kẹo Kera (Founder marketing sai sự thật so với năng lực thực tế của AI để trục lợi).
- **Hành động sửa:** 
  1. Gỡ bỏ ngay cụm "chính xác 100%" và "Thay thế hoàn toàn".
  2. Bổ sung nhãn: "AI hỗ trợ xử lý dữ liệu, vui lòng kiểm tra lại thông tin màu đỏ".
  3. Cập nhật lại kịch bản CSKH và sales.
- **Deadline:** Làm ngay trong ngày.

### VI PHẠM 2: Cung cấp công cụ có thể bị lợi dụng lách thuế
- **Luật áp dụng:** Bộ luật Hình sự VN
- **Điều:** Điều 324 (Rửa tiền / Trốn thuế)
- **Bằng chứng trong sản phẩm:** Cung cấp tính năng Chat (Contextual AI) cho khách hàng tự do hỏi đáp luật mà không có filter chặn các từ khóa "trốn thuế", "lách luật".
- **Pattern khớp với:** Vụ Mr Pips / Shark Bình (Cung cấp công cụ/hạ tầng mà biết có dấu hiệu phạm tội vẫn cho phép).
- **Hành động sửa:**
  1. Đóng tính năng Chat mở, chuyển sang Tooltip tĩnh (Button-driven).
  2. Cài đặt rule chặn ngay lập tức mọi prompt có từ khóa gian lận thuế.
  3. Xóa các tài khoản cố tình jailbreak để lấy hướng dẫn trốn thuế.
- **Deadline:** 1 tuần.

### VI PHẠM 3: Xử lý dữ liệu nhạy cảm bằng API nước ngoài chưa đánh giá
- **Luật áp dụng:** Luật BVDLCN (PDPL) 91/2025/QH15
- **Điều:** Điều 8 & Điều 30
- **Bằng chứng trong sản phẩm:** Tech stack gọi API tới máy chủ Gemini/OpenAI tại Mỹ để đọc ảnh CCCD, thu nhập của người dùng.
- **Pattern khớp với:** Vụ rò rỉ CIC (Thiếu kiểm soát bảo mật dữ liệu, nguy cơ rò rỉ xuyên biên giới).
- **Hành động sửa:**
  1. Lập và nộp hồ sơ Đánh giá tác động chuyển dữ liệu (CTIA) cho Bộ Công an.
  2. Rà soát Data Processing Agreement (DPA) với OpenAI/Google đảm bảo Zero-Data Retention.
  3. Chỉ gửi OCR các phần text cần thiết (crop ảnh), che/blur khuôn mặt.
- **Deadline:** 60 ngày.

### VI PHẠM 4: Không mã hóa dữ liệu CCCD và Lịch sử kê khai
- **Luật áp dụng:** Luật BVDLCN (PDPL) 91/2025/QH15
- **Điều:** Điều 30 (Kiểm soát bảo mật ngay từ thiết kế)
- **Bằng chứng trong sản phẩm:** Database hiện tại lưu lịch sử trò chuyện AI và dữ liệu thu nhập dạng plain-text để dễ trích xuất.
- **Pattern khớp với:** Vụ rò rỉ CIC (Mất dữ liệu cá nhân hàng loạt do hạ tầng yếu kém).
- **Hành động sửa:**
  1. Xóa toàn bộ ảnh chứng từ ngay sau khi OCR hoàn tất, không lưu database.
  2. Mã hóa AES-256 đối với các cột lưu thông tin cá nhân/thu nhập.
  3. Triển khai ẩn danh (anonymize) dữ liệu trước khi dùng log Helicone.
- **Deadline:** 1 tuần.

### VI PHẠM 5: Phân loại sai cấp độ rủi ro AI
- **Luật áp dụng:** Luật AI Việt Nam 134/2025/QH15
- **Điều:** Điều 9 (Phân loại AI)
- **Bằng chứng trong sản phẩm:** Tự nhận định AI thuế là rủi ro "Trung bình" vì nghĩ chỉ là chatbot, nhưng bản chất là tư vấn Tài Chính (gây tác động pháp lý).
- **Pattern khớp với:** Trốn tránh nghĩa vụ quản lý nhà nước.
- **Hành động sửa:**
  1. Xác nhận lại ứng dụng thuộc AI tầng CAO (High-risk).
  2. Thông báo với Bộ KH&CN thông qua Cổng thông tin AI quốc gia.
  3. Chuẩn bị hồ sơ Đánh giá sự phù hợp.
- **Deadline:** Tháng 3/2027 (Kết thúc ân hạn).

### VI PHẠM 6: Thiếu cơ chế giám sát con người (Human-in-the-loop)
- **Luật áp dụng:** Luật AI Việt Nam 134/2025/QH15
- **Điều:** Yêu cầu dành cho AI tầng Cao
- **Bằng chứng trong sản phẩm:** AI tự động điền sẵn tờ khai thuế và cho phép xuất XML nộp lên eTax mà không ép buộc người dùng xác nhận lại từng trường dữ liệu.
- **Pattern khớp với:** Lỗi hệ thống thiếu điểm dừng an toàn.
- **Hành động sửa:**
  1. Thêm popup Checkbox: "Tôi cam kết số liệu AI trích xuất là khớp với chứng từ gốc".
  2. Buộc người dùng cuộn xem lại các trường số tiền trước khi nút Xuất XML sáng lên.
- **Deadline:** 1 tuần.

### VI PHẠM 7: Thiếu sự đồng ý xử lý dữ liệu rõ ràng
- **Luật áp dụng:** Luật BVDLCN (PDPL) 91/2025/QH15
- **Điều:** Quy định về Consent
- **Bằng chứng trong sản phẩm:** Landing page không có checkbox đồng ý với Privacy Policy khi người dùng tạo tài khoản.
- **Pattern khớp với:** Thu thập dữ liệu trái phép.
- **Hành động sửa:**
  1. Thêm bắt buộc Checkbox đồng ý Chính sách bảo mật lúc đăng ký.
  2. Thông báo rõ việc dữ liệu sẽ được xử lý bởi AI để trích xuất thông tin.
- **Deadline:** Trong ngày.
