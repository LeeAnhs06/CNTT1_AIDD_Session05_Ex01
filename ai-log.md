# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Chạy dự án ex01/app, mở "Lịch của tôi", đối chiếu đủ năm quyết định trong `docs/design-decisions.md`, sửa `MyBookings.jsx` đúng theo tài liệu thiết kế, build sạch, bấm thử từng quyết định (kể cả khi không còn lịch nào) và chụp ảnh trước/sau vào `evidence/`. | Agent đã đối chiếu 5 quyết định, sửa `ex01/app/src/MyBookings.jsx` (chuyển bảng sang thẻ, định dạng ngày/giờ, dùng nút `#b3121b` bo góc `8px`, xác nhận hủy inline bằng nút "Chắc chắn hủy", và hiển thị lời nhắn + nút "Đặt phòng" khi trống), chạy `npm run build` thành công và kiểm tra trên trình duyệt. | Mở trực tiếp `http://localhost:5190/` qua browser subagent, kiểm tra từng bước và đối chiếu ảnh trong `evidence/before-my-bookings.png`, `evidence/after-cards.png`, `evidence/after-inline-confirm.png`, `evidence/after-empty-state.png`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có chỗ lệch sau khi sửa. Trước khi sửa, màn "Lịch của tôi" lệch cả 5 quyết định trong `docs/design-decisions.md` (dùng bảng thay vì thẻ, ngày `YYYY-MM-DD`, giờ `HH:MM - HH:MM`, nút xanh `#1d4ed8` bo `2px`, hủy trực tiếp không xác nhận inline, và chỉ hiện "Không có dữ liệu." khi trống).
- Phát hiện bằng cách nào: Chạy app, mở tab "Lịch của tôi" và đối chiếu trực tiếp với 5 mục trong `ex01/app/docs/design-decisions.md`.
- Đã xử lý và kiểm lại ra sao: Cập nhật `ex01/app/src/MyBookings.jsx`, chạy `npm run build` sạch, sau đó bấm thử từng nút trên trình duyệt: kiểm tra hiển thị thẻ, bấm "Hủy" để xác nhận hiện "Chắc chắn hủy" / "Không" ngay trên thẻ, hủy hết lịch để kiểm tra trạng thái trống và bấm nút "Đặt phòng" chuyển sang màn đặt phòng.
