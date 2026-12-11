# Bàn giao — Chức năng đổi phòng đặt họp (`starter-booking-app`)

## 1. Mục tiêu
Bổ sung chức năng **Đổi phòng** (giữ nguyên ngày và khung giờ) cho các lịch đặt phòng trong `starter-booking-app`, phục vụ nhu cầu chuyển lịch từ Phòng Mai (sắp sửa máy chiếu) sang phòng khác mà vẫn giữ nguyên lịch sử đặt phòng.

## 2. Đã xong (và đã thử gì)
### Công việc đã hoàn thành (Hội thoại 1 — chỉ dựng giao diện, chưa nối API lưu)
- **`src/MyBookings.jsx`:**
  - Tải đồng thời `GET /api/bookings?owner=Nam` và `GET /api/rooms` trong `useEffect`.
  - Thêm nút **`Đổi phòng`** cạnh **`Đổi giờ`** và **`Hủy lịch`** trên mỗi `booking-card`.
  - Mở inline form `.booking-edit-form` khi bấm `Đổi phòng`: hiển thị phòng hiện tại và khung giờ giữ nguyên, dropdown **`Phòng mới`** lọc sẵn các phòng khác phòng hiện tại kèm sức chứa, nút **`Chuyển phòng`** và **`Đóng`**.
  - Tự động đóng các trạng thái khác (`Đổi giờ`, xác nhận `Hủy lịch`) khi mở `Đổi phòng` và ngược lại.
  - Đã có kiểm tra đầu vào phía client (phòng mới không được trống và phải khác `booking.roomId`). Hiện tại `saveRoomChange` mới chỉ hiển thị thông báo tạm trên UI, **chưa gọi API lưu**.
- **`src/styles.css`:**
  - Thêm `.booking-room-summary` và `.booking-edit-notice` đồng nhất với thiết kế hiện có.
- **`server/index.js` và `server/db.js`:** Chưa chỉnh sửa (giữ nguyên cho Hội thoại 2).

### Đã thử / xác minh gì
- **Đọc & rà soát mã nguồn (`src/MyBookings.jsx`, `src/styles.css`):** Xác nhận không lỗi cú pháp JSX, không phá vỡ luồng `Đổi giờ` và `Hủy lịch` hiện có.
- **Kiểm tra dữ liệu (`npm run show:bookings`):** Xác nhận bảng `bookings` giữ nguyên 3 dòng mẫu ban đầu (`id = 1, 2, 3`, tất cả `cancelled_at = null`), chưa bị thay đổi.
- **Lưu ý chưa chạy ở Hội thoại 1:** `starter-booking-app/node_modules` chưa được cài đặt (`npm install` chưa chạy), nên `npm run build` và test bấm trực tiếp trên trình duyệt (`http://localhost:5190`) cần chạy ở Hội thoại 2 sau khi cài đặt và nối API.

## 3. Còn lại
- **Backend (`server/index.js`):** Thêm endpoint `PATCH /api/bookings/:id/change-room`.
- **Frontend (`src/MyBookings.jsx`):** Nối hàm `saveRoomChange` gọi `PATCH /api/bookings/:id/change-room`, quản lý trạng thái đang lưu (`savingRoomId` để disable nút khi gửi), xử lý lỗi từ server (`400`, `404`, `409`), cập nhật state `bookings` bằng `result.booking` mới (có `id` mới và `roomId`/`roomName` mới) và đóng form khi thành công.
- **Kiểm thử:** Chạy `npm install` (nếu chưa cài), `npm run build`, và kiểm đủ 2 kịch bản (đổi phòng thành công + đổi sang phòng đích bị trùng giờ) kèm đối chiếu `npm run show:bookings`.

## 4. Quyết định đã chốt (Quy tắc nghiệp vụ bắt buộc)
1. **Đổi phòng không sửa dòng cũ:**
   - Giữ nguyên hoàn toàn dòng lịch cũ (giữ nguyên `room_id`, `owner`, `title`, `date`, `start_time`, `end_time`), đánh dấu hủy bằng cách ghi timestamp ISO-8601 vào `cancelled_at` (`new Date().toISOString()`).
   - Tạo (`INSERT`) một dòng lịch mới với `room_id` là phòng đích, giữ nguyên `owner`, `title`, `date`, `start_time`, `end_time` và `cancelled_at = NULL`.
   - Thực hiện 2 bước trên trong **cùng một SQLite transaction** (`BEGIN` / `COMMIT`, `ROLLBACK` nếu có lỗi) — tương tự mẫu `PATCH /api/bookings/:id/reschedule` đã có sẵn trong `server/index.js`.
2. **Phòng đích bị trùng giờ thì báo lỗi, lịch cũ giữ nguyên:**
   - Kiểm tra trùng trên bảng `bookings`: `room_id = ? (phòng đích) AND date = ? AND cancelled_at IS NULL AND start_time < ? (end_time cũ) AND end_time > ? (start_time cũ)`.
   - Nếu có trùng → trả `409` với `{ error: 'Phòng đã có người đặt trong giờ này' }`, **tuyệt đối không ghi `cancelled_at` cho lịch cũ và không tạo dòng mới**.
3. **Hợp đồng API `PATCH /api/bookings/:id/change-room`:**
   - Request JSON: `{ "roomId": <number> }`.
   - `400` (`{ error: 'Thông tin chưa hợp lệ' }`): JSON lỗi, thiếu `roomId`, `roomId` không phải số dương, phòng đích không tồn tại trong bảng `rooms`, hoặc `roomId` trùng với `room_id` hiện tại của lịch.
   - `404` (`{ error: 'Không tìm thấy' }`): không có lịch với `id` tương ứng hoặc lịch đã bị hủy (`cancelled_at IS NOT NULL`).
   - `409` (`{ error: 'Phòng đã có người đặt trong giờ này' }`): phòng đích đã có lịch chưa hủy trùng khung giờ.
   - `200` (`{ ok: true, booking }`): trả về bản ghi mới vừa tạo (kèm `id` mới, `roomId` mới, `roomName` mới) truy vấn bằng `BOOKING_SELECT` để frontend thay thế card cũ bằng card mới.

## 5. Bước tiếp (cho Hội thoại 2)
1. Trong `server/index.js`, thêm nhánh xử lý `PATCH /api/bookings/:id/change-room` theo đúng hợp đồng và transaction ở Mục 4 (có thể tham khảo trực tiếp nhánh `PATCH /api/bookings/:id/reschedule` ngay phía trên).
2. Trong `src/MyBookings.jsx`, chuyển `saveRoomChange` thành `async`:
   - Gửi `PATCH /api/bookings/${booking.id}/change-room` với `{ roomId: targetRoomId }`.
   - Nếu `!response.ok`, hiển thị `result.error` vào `roomChangeError` (giữ form mở để người dùng chọn phòng khác).
   - Nếu thành công, thay phần tử có `item.id === booking.id` bằng `result.booking` trong state `bookings`, sau đó đóng form (`cancelChangingRoom()`).
3. Chạy `npm install` (nếu chưa có `node_modules`) và `npm run build` để đảm bảo không lỗi biên dịch.
4. Khởi động `npm run server` và `npm run dev` (nhớ tắt các dự án bài khác đang dùng cổng `5190`/`5191`) để kiểm thử theo Mục 6.

## 6. Cách kiểm
1. **Trường hợp đổi phòng thành công (chuyển lịch Phòng Mai sang phòng trống):**
   - Chạy `npm run show:bookings` trước khi thử: có 3 dòng (`id = 2` là `Nam` — `Demo cho khách`, `room_id = 3` / Phòng Mai, `2026-12-15`, `14:00–15:30`, `cancelled_at = null`).
   - Trên UI "Lịch của tôi" (hoặc gọi `PATCH /api/bookings/2/change-room` với `{"roomId": 2}`), chuyển `Demo cho khách` sang **Phòng Trúc**.
   - Kiểm tra kết quả:
     - UI cập nhật tên phòng của lịch thành **Phòng Trúc**, giữ nguyên `14:00–15:30`, không hiện trùng 2 card.
     - Chạy `npm run show:bookings`: số dòng tăng từ **3 lên 4**; dòng `id = 2` vẫn giữ `room_id = 3` (Phòng Mai) và có timestamp ở `cancelled_at`; dòng mới `id = 4` có `room_id = 2` (Phòng Trúc), `14:00–15:30`, `cancelled_at = null`.
2. **Trường hợp đổi sang phòng đích đã có người đặt trùng giờ:**
   - Tạo thêm một lịch ở **Phòng Sen (`roomId = 1`)**, ngày `2026-12-15`, giờ `14:30–15:00` (hoặc dùng lịch `id = 1` ở Phòng Sen `2026-12-14 09:00–10:00` và tạo 1 lịch ở Phòng Trúc cùng ngày/giờ rồi đổi sang Phòng Sen).
   - Thử đổi lịch `id = 4` (`2026-12-15 14:00–15:30`) sang **Phòng Sen (`roomId = 1`)**.
   - Kiểm tra kết quả:
     - API trả `409`, UI hiển thị lỗi *"Phòng đã có người đặt trong giờ này"*.
     - Chạy `npm run show:bookings`: số dòng **không tăng**, dòng `id = 4` vẫn giữ nguyên `room_id = 2` (Phòng Trúc) và `cancelled_at` vẫn là `null`.
