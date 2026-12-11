# Nhật ký giao việc — S05 Bài 09 (Đổi phòng qua hai hội thoại)

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `S05 Bài 09 - Đổi phòng qua hai hội thoại ...` (gửi đề bài yêu cầu Hội thoại 1 chỉ dựng giao diện, chưa lưu và viết `docs/handoff.md`) | Đọc mã nguồn `starter-booking-app`, đề xuất giao diện inline-form "Đổi phòng" đồng nhất với "Đổi giờ" (nạp danh sách từ `GET /api/rooms`, chọn phòng đích khác phòng hiện tại, giữ nguyên ngày/giờ, chưa gọi API lưu) và đề xuất nội dung `docs/handoff.md` đủ 6 mục kèm 2 quy tắc nghiệp vụ. | Kiểm tra đề xuất khớp đủ yêu cầu Hội thoại 1 (chỉ dựng UI, chưa sửa backend) rồi xác nhận `BẮT ĐÀU`. |
| 2 | `BẮT ĐÀU` (Hội thoại 1) | Dựng giao diện Đổi phòng trong `src/MyBookings.jsx` và `src/styles.css` (chưa nối API lưu), tạo `docs/handoff.md` đủ 6 mục, ghi rõ quy tắc nghiệp vụ mục 3 và ghi trung thực những gì đã thử (`npm run show:bookings` giữ nguyên 3 dòng, rà soát code, lưu ý `node_modules` chưa cài). | Đọc toàn bộ `src/MyBookings.jsx` và `docs/handoff.md`, kiểm tra `npm run show:bookings` xác nhận DB chưa thay đổi. |
| 3 | `https://github.com/nguyenbabie1/CNTT4_AIDD_Session05_Ex09.git` -> `XÁC NHẬN` | Khởi tạo Git trong `starter-booking-app/` và push mốc kết thúc Hội thoại 1 (commit `023fd93`) lên GitHub. | Khi chấm lần 1 đạt 24/100 do mới push mốc Hội thoại 1, chưa có phần triển khai Hội thoại 2 (`change-room` API + nối frontend) và thiếu `ai-log.md`, `evidence/`, `README.md`. |
| 4 | Gửi nhận xét chấm lần 1 -> `BẮT ĐẦU` (Hội thoại 2 — triển khai theo `docs/handoff.md`) | Thêm `PATCH /api/bookings/:id/change-room` trong `server/index.js` (validate `400`/`404`, kiểm tra trùng giờ phòng đích `409` không hủy lịch cũ, transaction SQLite hủy dòng cũ + `INSERT` dòng mới và trả `200` `{ok: true, booking}` với `id` mới); nối `saveRoomChange` trong `src/MyBookings.jsx` gọi API thật + disable nút khi gửi + xử lý lỗi `409`; chạy `npm ci` & `npm run build` (pass); test đầy đủ kịch bản đổi phòng thành công & trùng giờ kèm `npm run show:bookings`; gọi `security-code-reviewer` kiểm toán độc lập (`PASS WITH MINOR NOTES`); tạo `evidence/`, `ai-log.md`, `README.md`. | Xác minh `npm run build` thành công (`4.85s`), đọc kết quả chạy thực tế trong `evidence/01-change-room-verification.txt` và bảng `npm run show:bookings` (dòng cũ `id = 2` giữ nguyên Phòng Mai kèm `cancelled_at`, dòng mới `id = 4` ở Phòng Trúc `cancelled_at = null`, và sau khi thử chuyển sang Phòng Sen trùng giờ `409` thì `id = 4` giữ nguyên không bị hủy). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:** Ở lần nộp đầu tiên (commit `023fd93`), mới push mốc kết thúc Hội thoại 1 (giao diện chưa nối API + `docs/handoff.md`) mà chưa hoàn thành Hội thoại 2 (`PATCH /api/bookings/:id/change-room` ở server, nối lưu ở frontend) và chưa có `ai-log.md`, `evidence/`, `README.md`. Ngoài ra trong quá trình kiểm thử UI tự động trên Chrome, trình duyệt chưa bật remote debugging (`DevToolsActivePort` không tồn tại) nên không chụp ảnh tự động qua DevTools được.
- **Phát hiện bằng cách nào:** Phát hiện qua nhận xét chấm lần 1 (24/100) và thông báo lỗi `ENOENT DevToolsActivePort` từ tác vụ kiểm thử trình duyệt.
- **Đã xử lý và kiểm lại ra sao:**
  1. Triển khai hoàn chỉnh backend `PATCH /api/bookings/:id/change-room` và nối frontend `src/MyBookings.jsx` bám sát 100% `docs/handoff.md`.
  2. Chạy `npm ci` và `npm run build` thành công (0 lỗi).
  3. Chạy kiểm thử thực tế 8 bước API + `npm run show:bookings` chứng minh đủ cả 2 kịch bản (đổi phòng thành công giữ nguyên lịch sử + đổi sang phòng đích trùng giờ trả `409` không hủy lịch cũ) và lưu toàn bộ bằng chứng vào `evidence/01-change-room-verification.txt`.
  4. Kiểm toán độc lập bằng `security-code-reviewer` đạt `PASS WITH MINOR NOTES`, không có lỗi bảo mật hay logic chặn nghiệm thu.
