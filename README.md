# Phần Mềm Điểm Danh Lớp (Phiên Bản Web App PWA cho iPhone & Android)

## 1. Tính năng nổi bật
- **Chạy hoàn toàn offline & lưu trữ lâu dài:** Sử dụng **IndexedDB** và **Service Worker** để lưu toàn bộ danh sách lớp, học sinh và lịch sử điểm danh 2 buổi/ngày (Sáng / Chiều) ngay trong bộ nhớ điện thoại.
- **Tương thích hoàn hảo với iPhone (iOS Safari):** Hỗ trợ cài đặt trực tiếp ra Màn hình chính như ứng dụng gốc, không cần máy Mac, không cần tài khoản Apple Developer và không bị hết hạn 7 ngày.
- **Đầy đủ tính năng như bản Android v1.4:**
  - Quản lý nhiều lớp, thêm/sửa mã số & họ tên học sinh, cảnh báo xác nhận trước khi xóa từng học sinh hoặc xóa toàn bộ danh sách.
  - Nhập danh sách hàng loạt từ file **Excel (`.xlsx`, `.xls`, `.csv`)** và **PDF (`.pdf`)**.
  - Điểm danh nhanh theo các ngày trong tuần, 2 buổi Sáng / Chiều, ghi chú lý do vắng.
  - Xuất báo cáo vắng: **Copy gửi Zalo**, **Xuất CSV (Excel)** và **Xuất PDF chuẩn khổ A4**.

## 2. Cách đưa lên online miễn phí để chia sẻ cho người dùng iPhone
1. Tạo một repository mới trên **GitHub** (ví dụ: `diem-danh-lop-pwa`) và tải toàn bộ 5 file trong thư mục `DiemDanhLop_PWA_iOS` lên.
2. Vào mục **Settings -> Pages** của repository đó, ở phần **Source** chọn nhánh `main` (thư mục `/root`) rồi bấm **Save**.
3. Sau khoảng 1 phút, GitHub sẽ cấp một đường link cố định dạng `https://<ten-tai-khoan>.github.io/diem-danh-lop-pwa/`.
4. Gửi đường link này cho người dùng iPhone: mở bằng **Safari** -> bấm biểu tượng **Chia sẻ (Share)** ở thanh dưới cùng -> chọn **Thêm vào Màn hình chính (Add to Home Screen)**.
