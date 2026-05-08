# Document Trail — Ứng dụng Thuế TNCN bằng AI
**Date:** 2026-05-08

## Bảng đối chiếu 5 loại hồ sơ

| # | Loại | Status | Link/Path | Deadline build |
|---|------|--------|-----------|----------------|
| 1 | Nhật ký kiểm thử claim AI | ✗ | | 2026-05-15 |
| 2 | Hồ sơ rà soát điều khoản vendor | ✗ | | 2026-05-18 |
| 3 | Nhật ký giám sát giao dịch bất thường | ✗ | | 2026-05-20 |
| 4 | DPIA / CTIA | ✗ | | 2026-06-01 |
| 5 | Phê duyệt nội dung marketing | ✓ | `marketing_claims_audit.md` | Hoàn thành |

## TOP 1 ưu tiên
**Loại:** [#4 - DPIA / CTIA]
**Lý do:** Vì ứng dụng dùng API nước ngoài (Gemini/OpenAI) để xử lý dữ liệu đặc biệt nhạy cảm (CCCD, thuế) nên vi phạm PDPL Điều 30 và việc chuyển dữ liệu xuyên biên giới có thể bị phạt cực nặng nếu rò rỉ.

## Template build trong 1 tuần (Cho TOP 1: CTIA - Đánh giá tác động chuyển dữ liệu)
### Người chịu trách nhiệm: Khanh Nguyễn (Founder/Tech Lead)
### Tần suất cập nhật: 1 lần khi thiết lập hạ tầng mới hoặc thay đổi vendor AI (Gemini -> OpenAI)
### Sample 3-5 dòng:
**Báo cáo Đánh giá Tác động Chuyển dữ liệu xuyên biên giới (CTIA)**
- **Loại dữ liệu:** Ảnh CCCD, File PDF/Ảnh chứng từ khấu trừ thuế.
- **Bên nhận:** Google LLC (Gemini API) / OpenAI Enterprise.
- **Biện pháp bảo vệ:** Không lưu trữ dữ liệu tại server nước ngoài để train, dữ liệu gửi qua kênh mã hóa HTTPS, thực hiện zero-retention policy trên API.
- **Cam kết:** Băm/mã hóa tên, MST trước khi đưa vào prompt nếu có thể. Xóa ngay sau khi OCR hoàn tất.
