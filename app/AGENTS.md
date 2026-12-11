# Quy ước dự án

1. **Hủy lịch (Soft Delete):** Bảng `bookings` có cột `cancelled_at TEXT` (mặc định `NULL`). Khi hủy lịch, không dùng `DELETE`; chỉ cập nhật `cancelled_at` bằng thời điểm hiện tại (ISO string).
2. **API hủy lịch:** Sử dụng `PATCH /api/bookings/:id/cancel` để hủy lịch (trả về `404` nếu không tìm thấy hoặc đã hủy trước đó).
3. **Hiển thị & đặt lại lịch:**
   - `GET /api/bookings` chỉ trả về các lịch chưa hủy (`cancelled_at IS NULL`).
   - `POST /api/bookings` chỉ kiểm tra trùng giờ với các lịch chưa hủy (`cancelled_at IS NULL`), nên khung giờ của lịch đã hủy có thể đặt lại được.
