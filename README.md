# S05 Bài 09 — Đổi phòng qua hai hội thoại (`starter-booking-app`)

## 1. Bối cảnh & Mục tiêu
Phòng Mai sắp sửa máy chiếu nên người dùng cần chuyển lịch họp sang phòng khác mà vẫn giữ nguyên ngày và khung giờ. Tính năng được chia thành **2 phiên làm việc** nối tiếp nhau qua bản bàn giao [`docs/handoff.md`](./docs/handoff.md):
- **Hội thoại 1:** Đề xuất và dựng giao diện Đổi phòng (chưa lưu) + viết bản bàn giao `docs/handoff.md` chứa đầy đủ quy tắc nghiệp vụ và kết quả đã kiểm.
- **Hội thoại 2:** Đọc `docs/handoff.md`, triển khai API lưu đổi phòng ở backend, nối giao diện ở frontend và kiểm chứng cả 2 kịch bản (thành công + trùng phòng đích).

## 2. Quy tắc nghiệp vụ đã đảm bảo
1. **Đổi phòng không sửa dòng cũ:** Đánh dấu hủy dòng lịch cũ bằng cách ghi timestamp ISO-8601 vào `cancelled_at` và tạo (`INSERT`) một dòng lịch mới với `room_id` đích, giữ nguyên `owner`, `title`, `date`, `start_time`, `end_time`, `cancelled_at = NULL` trong cùng một SQLite transaction (`BEGIN` / `COMMIT` / `ROLLBACK`).
2. **Phòng đích đã có người trong giờ đó thì báo lỗi, lịch cũ giữ nguyên:** Kiểm tra trùng giờ trên phòng đích (`cancelled_at IS NULL`) trước khi mở transaction; nếu trùng trả `409` (`Phòng đã có người đặt trong giờ này`), không ghi `cancelled_at` cho lịch cũ và không tạo dòng mới.

## 3. Các thay đổi chính theo từng phiên
- **Hội thoại 1 (UI & Bàn giao):**
  - [`src/MyBookings.jsx`](./src/MyBookings.jsx) & [`src/styles.css`](./src/styles.css): Nạp danh sách phòng từ `GET /api/rooms`, thêm nút **Đổi phòng** và inline form chọn phòng đích (loại trừ phòng hiện tại, hiển thị sức chứa và khung giờ giữ nguyên).
  - [`docs/handoff.md`](./docs/handoff.md): Bản bàn giao đầy đủ 6 mục (Mục tiêu, Đã xong & đã thử gì, Còn lại, Quyết định đã chốt, Bước tiếp, Cách kiểm).
- **Hội thoại 2 (Backend & Nối lưu theo bản bàn giao):**
  - [`server/index.js`](./server/index.js): Bổ sung `PATCH /api/bookings/:id/change-room` với đầy đủ kiểm tra `400` / `404` / `409` và SQLite transaction tạo bản ghi mới (`id` mới) trả về `{ ok: true, booking }`.
  - [`src/MyBookings.jsx`](./src/MyBookings.jsx): Nối `saveRoomChange` gọi `PATCH /api/bookings/:id/change-room`, khóa nút khi đang gửi (`savingRoomId`), hiển thị lỗi `409` trên form, và thay thế card cũ bằng `result.booking` mới khi thành công.

## 4. Kết quả kiểm chứng & Bằng chứng
Chi tiết log chạy thực tế được lưu trong [`evidence/01-change-room-verification.txt`](./evidence/01-change-room-verification.txt) và [`ai-log.md`](./ai-log.md):
- **Frontend build (`npm run build`):** Thành công trong `4.85s` (0 lỗi).
- **Kịch bản 1 — Đổi phòng thành công:** Chuyển `Demo cho khách` (`id = 2`, Phòng Mai `2026-12-15 14:00–15:30`) sang Phòng Trúc (`roomId = 2`) → `HTTP 200` với `id = 4`; `npm run show:bookings` xác nhận `id = 2` giữ nguyên `room_id = 3` kèm `cancelled_at = '2026-12-11T08:59:43.361Z'`, và `id = 4` có `room_id = 2`, `cancelled_at = null`.
- **Kịch bản 2 — Đổi sang phòng đích bị trùng giờ:** Tạo lịch ở Phòng Sen (`id = 5`, `2026-12-15 14:30–15:00`), thử chuyển `id = 4` sang Phòng Sen (`roomId = 1`) → `HTTP 409` (`Phòng đã có người đặt trong giờ này`); `npm run show:bookings` xác nhận số dòng không tăng và `id = 4` vẫn giữ `room_id = 2`, `cancelled_at = null`.
- **Trường hợp biên:** Đổi dòng đã hủy (`id = 2`) → `404`; đổi sang cùng phòng hiện tại hoặc phòng không tồn tại (`roomId = 999`) → `400`.

## 5. Hướng dẫn chạy và kiểm tra trực tiếp
```powershell
npm install
npm run server
# Mở cửa sổ terminal thứ 2:
npm run dev
# Xem dữ liệu bảng bookings:
npm run show:bookings
```
Web chạy tại `http://localhost:5190`, API chạy tại `http://localhost:5191` (nhớ tắt server của bài khác đang dùng cổng `5190`/`5191` trước khi chạy).
