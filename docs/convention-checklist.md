# Bảng đối chiếu quy ước `AGENTS.md` và kiểm tra 3 màn cũ (Bài 07)

## 1. Đối chiếu từng dòng quy ước trong `AGENTS.md`

`AGENTS.md` gồm **11 dòng** (dưới giới hạn 15 dòng), không lặp lại các thông tin code đã thể hiện sẵn (stack React/Vite, tên cột trong `db.js`).

| STT | Dòng quy ước trong `AGENTS.md` | Kết quả | Đã bấm / kiểm tra gì | Bằng chứng |
|---|---|---|---|---|
| 1 | Mọi nhãn, nút, thông báo và lỗi trên giao diện viết bằng tiếng Việt có dấu. | **Đạt** | Mở màn `Lịch theo phòng`, kiểm tra tiêu đề, nút điều hướng, nhãn `"Chọn phòng họp"`, `"Sức chứa: ..."`, `"Người đặt: ..."`, thông báo rỗng `"Phòng này hiện chưa có lịch đặt nào."`. | `evidence/02`, `03`, `04` |
| 2 | Ngày hiển thị theo mẫu `"<Thứ>, dd/mm"` (ví dụ `"Thứ Hai, 14/12"`), khung giờ theo mẫu `"HH:MM–HH:MM"` (dấu en-dash). | **Đạt** | Chọn *Phòng Sen* thấy `Thứ Hai, 14/12 · 09:00–10:00`, chọn *Phòng Trúc* thấy `Thứ Hai, 14/12 · 13:30–14:30`, trùng khớp định dạng màn `Lịch của tôi`. | `evidence/02`, `03`, `06` |
| 3 | Chỉ dùng CSS thuần và các biến màu sẵn có trong `src/styles.css`; không cài thêm thư viện UI ngoài. | **Đạt** | Kiểm tra `package.json` không thêm dependency mới; kiểm tra `src/styles.css` chỉ dùng biến màu sẵn có (`--border`, `--muted`, `--primary`). | `package.json`, `src/styles.css` |
| 4 | Hủy lịch chỉ đánh dấu mềm qua `cancelled_at`; mọi màn danh sách lịch chỉ hiển thị lịch chưa hủy (`cancelled_at IS NULL`). | **Đạt** | Gọi hủy lịch id 2 (*Demo cho khách* ở *Phòng Mai*) qua `PATCH /api/bookings/2/cancel`, chọn lại *Phòng Mai* trên màn `Lịch theo phòng` -> lịch đã hủy không còn xuất hiện. | `evidence/04-lich-theo-phong-phong-mai-trong-sau-huy.png` |
| 5 | Danh sách lịch luôn sắp xếp tăng dần theo ngày (`date ASC`) rồi giờ bắt đầu (`start_time ASC`). | **Đạt** | Kiểm tra câu truy vấn SQL trong `server/index.js` (`ORDER BY b.date ASC, b.start_time ASC`) và kiểm tra phản hồi `GET /api/bookings?roomId=...`. | `server/index.js` |
| 6 | Khi danh sách không có dữ liệu phải hiển thị khối `.empty-state` kèm lời nhắn tiếng Việt rõ ràng. | **Đạt** | Sau khi hủy lịch duy nhất của *Phòng Mai*, chọn *Phòng Mai* trên ô chọn phòng -> hiện khối `.empty-state` với câu `"Phòng này hiện chưa có lịch đặt nào."`. | `evidence/04-lich-theo-phong-phong-mai-trong-sau-huy.png` |
| 7 | Mọi màn lấy dữ liệu thật từ API `/api/*`, không hardcode danh sách phòng hoặc lịch đặt mẫu ở frontend. | **Đạt** | Kiểm tra `src/RoomSchedule.jsx` gọi `GET /api/rooms` và `GET /api/bookings?roomId=<id>`, hiển thị đúng dữ liệu thật gồm cả lịch của người khác (*Hà — Phỏng vấn*). | `evidence/03-lich-theo-phong-phong-truc.png` |
| 8 | Không sửa cấu trúc bảng `rooms`/`bookings` hoặc phá vỡ đường dẫn và định dạng JSON của các API đang có. | **Đạt** | `server/db.js` không bị sửa; các endpoint `/api/rooms`, `/api/bookings`, `/api/bookings?owner=Nam`, `POST`, `PATCH` giữ nguyên cấu trúc JSON. | `server/db.js`, `server/index.js` |
| 9 | Màn chỉ xem (`Lịch theo phòng`) không hiển thị nút đặt/sửa/hủy lịch và không gửi yêu cầu ghi dữ liệu. | **Đạt** | Quan sát toàn bộ thẻ lịch trên *Phòng Sen* và *Phòng Trúc*: không có nút `Đổi giờ`, `Hủy lịch`, `Đặt phòng` hay form sửa nào; `RoomSchedule.jsx` chỉ dùng `GET`. | `evidence/02`, `03` |
| 10 | Thay đổi phải giữ nguyên hoạt động của 3 màn cũ (`Phòng họp`, `Đặt phòng`, `Lịch của tôi`) và chạy đạt `npm run build`. | **Đạt** | Bấm mở lại lần lượt 3 màn cũ trên thanh điều hướng và chạy `npm run build` thành công (`exit code 0`). | `evidence/01`, `05`, `06` |

---

## 2. Kết quả mở lại kiểm tra 3 màn cũ

| Màn cũ | Đã kiểm tra | Trạng thái | Bằng chứng |
|---|---|---|---|
| **Phòng họp** | Hiện đủ 3 phòng (*Phòng Sen*, *Phòng Trúc*, *Phòng Mai*) kèm sức chứa và nút `"Đặt phòng này"` | Hoạt động bình thường | `evidence/01-man-cu-phong-hop.png` |
| **Đặt phòng** | Hiện đủ form chọn phòng, nội dung, ngày, từ giờ, đến giờ và nút `"Đặt phòng"` | Hoạt động bình thường | `evidence/05-man-cu-dat-phong.png` |
| **Lịch của tôi** | Hiện lịch của Nam kèm định dạng ngày giờ, nút `"Đổi giờ"` và `"Hủy lịch"` | Hoạt động bình thường | `evidence/06-man-cu-lich-cua-toi.png` |
