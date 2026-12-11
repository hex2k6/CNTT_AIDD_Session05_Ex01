# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | chạy ex01 | Agent cài đặt dependencies (`npm.cmd install`), khởi chạy backend (`http://localhost:5191`) và frontend Vite (`http://localhost:5190/`). | Kiểm tra log server và truy cập `http://localhost:5190/` trên trình duyệt. |
| 2 | Chạy dự án, mở "Lịch của tôi", đối chiếu đủ năm quyết định. Giao agent sửa, nêu rõ tài liệu phải theo. Bấm thử từng quyết định, kể cả khi không còn lịch nào, và chụp ảnh sau sửa. | Agent đối chiếu 5 quyết định trong `app/docs/design-decisions.md`, sửa `app/src/MyBookings.jsx` và `app/src/styles.css`, chạy `npm.cmd run build` thành công và kiểm tra lại toàn bộ luồng trên trình duyệt. | Kiểm tra từng mục trên `http://localhost:5190/` (hiển thị thẻ, ngày/giờ, màu `#b3121b` & bo góc `8px`, xác nhận `"Chắc chắn hủy"` trên thẻ, trạng thái rỗng có nút `"Đặt phòng"`) và xem ảnh chụp trong `evidence/`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Agent ở hội thoại trước đã dựng màn "Lịch của tôi" lệch cả 5 quyết định trong `app/docs/design-decisions.md`: (1) hiển thị bảng `.booking-table` thay vì thẻ `.booking-card`; (2) ngày dạng `2026-12-16` và giờ `09:00 - 10:00` thay vì `"Thứ Tư, 16/12"` và `"09:00–10:00"`; (3) nút `Hủy` dùng màu xanh `#1d4ed8` và bo góc `2px` thay vì màu chính `#b3121b` và bo góc `8px`; (4) bấm `Hủy` xóa lịch ngay lập tức mà không có nút xác nhận `"Chắc chắn hủy"` trên thẻ; (5) khi không còn lịch chỉ hiện `"Không có dữ liệu."` và thiếu nút `"Đặt phòng"`.
- Phát hiện bằng cách nào: Mở màn "Lịch của tôi" tại `http://localhost:5190/` (ảnh `evidence/01-before-table.png`), đọc mã nguồn `app/src/MyBookings.jsx`, `app/src/styles.css` và đối chiếu từng dòng với `app/docs/design-decisions.md`.
- Đã xử lý và kiểm lại ra sao: Giao agent sửa `app/src/MyBookings.jsx` và `app/src/styles.css` bám sát `app/docs/design-decisions.md`, build sạch bằng `npm.cmd run build`, sau đó bấm thử trực tiếp trên trình duyệt: kiểm tra thẻ & định dạng ngày/giờ (`evidence/02-after-cards.png`), bấm `Hủy` kiểm tra xác nhận `"Chắc chắn hủy"` / `"Giữ lại"` ngay trên thẻ (`evidence/03-after-inline-confirm.png`), hủy hết lịch để kiểm tra lời nhắn + nút `"Đặt phòng"` (`evidence/04-after-empty-state.png`) và bấm `"Đặt phòng"` để xác nhận chuyển sang form đặt phòng.
