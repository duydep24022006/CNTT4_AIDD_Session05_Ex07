# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 (soạn quy ước) | `Đọc mã nguồn starter-booking-app (server/db.js, server/index.js, src/*) và nhu cầu lễ tân cần màn "Lịch theo phòng" chỉ để xem. Soạn AGENTS.md tối đa 15 dòng, mỗi dòng kiểm được rõ ràng; bỏ hết các dòng mô tả lại những thứ code đã kể rõ (như stack hay schema).` | Soạn `AGENTS.md` gồm 11 dòng quy ước kiểm chứng được (tiếng Việt, định dạng ngày giờ, CSS thuần, xóa mềm `cancelled_at`, thứ tự sắp xếp, `.empty-state`, lấy dữ liệu thật từ API, giữ nguyên schema/API cũ, màn chỉ xem không có nút ghi, không làm hỏng 3 màn cũ). | Đếm số dòng (`11 <= 15`), rà từng dòng xem có tiêu chí đúng/sai rõ ràng và không lặp thông tin từ `package.json`/`db.js`. |
| 2 (hội thoại mới dựng màn) | `Hãy đọc tệp AGENTS.md trong thư mục dự án trước tiên và tuân thủ chặt chẽ mọi quy ước trong đó. Yêu cầu: Dựng thêm màn "Lịch theo phòng" giúp lễ tân chọn một phòng họp và xem nhanh ai đặt khung giờ nào để trả lời điện thoại: - Thêm nút điều hướng "Lịch theo phòng" vào app-nav và tiêu đề tương ứng trong src/main.jsx. - Ở backend (server/index.js), mở rộng GET /api/bookings hỗ trợ thêm query roomId (lọc theo b.room_id = ?, vẫn chỉ lấy b.cancelled_at IS NULL và sắp xếp ORDER BY b.date ASC, b.start_time ASC), giữ nguyên hành vi cũ khi truyền owner hoặc không truyền tham số. - Tạo màn src/RoomSchedule.jsx: tải danh sách phòng thật từ GET /api/rooms đưa vào ô chọn phòng (<select>), mặc định chọn phòng đầu tiên; khi chọn phòng gọi GET /api/bookings?roomId=<id>; mỗi lịch hiển thị nội dung cuộc họp (title), người đặt (owner), ngày dạng "<Thứ>, dd/mm" và giờ dạng "HH:MM–HH:MM" đồng nhất với màn "Lịch của tôi"; nếu phòng không có lịch nào chưa hủy thì hiển thị khối .empty-state với lời nhắn tiếng Việt rõ nghĩa; màn này chỉ để xem, không có nút đặt/sửa/hủy lịch. - Giữ nguyên hoạt động của 3 màn cũ. Chạy npm run build để kiểm tra, không commit.` | Mở rộng `GET /api/bookings` trong `server/index.js` hỗ trợ `roomId`, tạo `src/RoomSchedule.jsx`, gắn điều hướng vào `src/main.jsx`, bổ sung CSS thuần trong `src/styles.css`, kiểm tra API và `npm run build` đạt (`exit code 0`). | Chạy web tại `http://localhost:5190`, kiểm tra từng phòng (*Phòng Sen*, *Phòng Trúc*), hủy lịch *Phòng Mai* để kiểm tra trạng thái rỗng & ẩn lịch đã hủy, đối chiếu đủ 10/10 quy ước trong `docs/convention-checklist.md` và mở lại cả 3 màn cũ (`evidence/01` đến `06`). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Không phát hiện chỗ lệch so với quy ước `AGENTS.md`.**
- **Đã kiểm những gì và thấy gì:**
  - Chạy `npm run build` (thành công, 0 lỗi) và chạy trực tiếp cả server (`5191`) + web (`5190`).
  - Kiểm tra chọn *Phòng Sen* (hiện `Họp nhóm tuần · Người đặt: Nam · Thứ Hai, 14/12 · 09:00–10:00`), chọn *Phòng Trúc* (hiện `Phỏng vấn · Người đặt: Hà · Thứ Hai, 14/12 · 13:30–14:30`) — xác nhận hiển thị được lịch của mọi người đặt chứ không bị lọc nhầm theo `owner=Nam`, không có nút sửa/hủy.
  - Gửi `PATCH /api/bookings/2/cancel` để hủy lịch của *Phòng Mai*, sau đó chọn *Phòng Mai* trên màn `Lịch theo phòng` — xác nhận lịch đã hủy biến mất và hiện khối `.empty-state` với câu `"Phòng này hiện chưa có lịch đặt nào."`.
  - Mở lại cả 3 màn cũ (`Phòng họp`, `Đặt phòng`, `Lịch của tôi`) — cả 3 màn hiển thị và hoạt động bình thường (`evidence/01`, `05`, `06`).
