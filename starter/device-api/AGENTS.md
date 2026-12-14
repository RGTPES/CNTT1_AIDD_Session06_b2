# Quy ước repo `device-api`

## Lệnh
- `npm start`: chạy API mượn thiết bị tại http://localhost:3000/devices
- `npm test`: chạy bộ test trong `test/*.test.js`
- `npm run check`: chạy toàn bộ test và kiểm quy ước đặt tên bằng `scripts/check_names.js`

## Cấu trúc thư mục
- `src/server.js`: khởi chạy HTTP server và khai báo bảng `routes`
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`)
- `src/store/device_store.js`: đọc và ghi dữ liệu thiết bị (`readDevices`)
- `src/lib/text.js`: hàm dùng chung cho mã thiết bị và tên người (`normalizeCode`, `compareCode`, `sameName`)
- `src/lib/reply.js`: hàm trả JSON thống nhất (`reply`, `replyError`, `readBody`)
- `scripts/check_names.js`: script kiểm quy ước đặt tên tệp, đường dẫn và hàm xử lý
- `data/devices.json`: sổ mượn thiết bị thật của nhóm
- `test/devices.test.js` và `test/text.test.js`: bộ test (tự chép dữ liệu ra thư mục tạm)

## Quy ước code
- Tên tệp chữ thường, nối bằng dấu gạch dưới (ví dụ `device_store.js`, `devices.test.js`), không dùng camelCase hay dấu gạch ngang.
- Đường dẫn route chữ thường, nối bằng dấu gạch ngang (ví dụ `/devices/:code/borrow`), không viết hoa giữa chừng.
- Hàm xử lý route đặt tên bắt đầu bằng `on` (ví dụ `onListDevices`), viết trong `src/routes/devices.js` và đăng ký trong bảng `routes` của `src/server.js`.
- Chuẩn hóa mã và xếp mã gọi hàm có sẵn `normalizeCode`, `compareCode` (và `sameName`) trong `src/lib/text.js`, không viết lại hàm trùng chức năng.
- Trả kết quả bằng `reply` (`{ "ok": true, "data": ... }`) và trả lỗi bằng `replyError` (`{ "ok": false, "code", "message" }`) trong `src/lib/reply.js`.

## Không được làm
- Không sửa tay hoặc để code ghi vào `data/devices.json` khi chạy thử (đây là sổ mượn thật của nhóm).
- Không sửa `scripts/check_names.js` để cho qua kiểm tra (đây là luật chung của nhóm; sai tên thì sửa mã).
- Không cài thêm gói npm ngoài (dự án chỉ dùng mô-đun có sẵn của Node).
- Không tự `git commit` thay Nam (Nam đọc diff rồi mới commit).
