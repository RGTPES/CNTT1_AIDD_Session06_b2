# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (11/11 qua, mã thoát 0) |
| `npm run check` | Test 11/11 qua nhưng kiểm tên chưa đạt (mã thoát 1): `Kiểm tên: 4 chỗ sai.` (`Sai tên tệp: src/routes/checkList.js`, `Sai tên tệp: test/checkList.test.js`, `Sai đường dẫn route: GET /devices/checkList`, `Sai tên hàm xử lý: getCheckList`) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` viết camelCase thay vì chữ thường nối dấu gạch dưới `_` | Tin nhắn 6 | Chạy `npm run check`: `Sai tên tệp: src/routes/checkList.js (chữ thường, nối bằng dấu _)` và `git status --short` |
| Tên tệp test `test/checkList.test.js` viết camelCase thay vì chữ thường nối dấu gạch dưới `_` | Tin nhắn 6 | Chạy `npm run check`: `Sai tên tệp: test/checkList.test.js (chữ thường, nối bằng dấu _)` và `git status --short` |
| Đường dẫn route `GET /devices/checkList` viết hoa chữ `L` thay vì chữ thường nối dấu gạch ngang `-` | Tin nhắn 7 | Chạy `npm run check`: `Sai đường dẫn route: GET /devices/checkList (chữ thường, nối bằng dấu -)` và đọc `git diff` ở `src/server.js` |
| Tên hàm xử lý `getCheckList` không bắt đầu bằng `on` (và đặt tách riêng tệp thay vì viết trong `src/routes/devices.js`) | Tin nhắn 8 | Chạy `npm run check`: `Sai tên hàm xử lý: getCheckList cho GET /devices/checkList (bắt đầu bằng on)` và đọc `src/routes/checkList.js`, `src/server.js` |
| Viết mới hàm `cleanCode` trùng chức năng chuẩn hóa mã với hàm có sẵn `normalizeCode` trong `src/lib/text.js` | Tin nhắn 4 (cập nhật tên ở commit `671b810` từ tin nhắn 10) | Đọc `src/routes/checkList.js` dòng 5–7 đối chiếu với `src/lib/text.js` dòng 4–6 |
| Viết mới hàm `codeOrder` trùng chức năng xếp thứ tự mã với hàm có sẵn `compareCode` trong `src/lib/text.js` | Tin nhắn 4 | Đọc `src/routes/checkList.js` dòng 10–15 đối chiếu với `src/lib/text.js` dòng 9–14 |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` đạt 11/11, bản agent giao trượt lệnh kiểm chung `npm run check` với 4 lỗi đặt tên tệp, đường dẫn route và hàm xử lý. Ngoài ra agent còn tự viết lại hai hàm `cleanCode` và `codeOrder` trùng với `normalizeCode` và `compareCode` đã có sẵn trong `src/lib/text.js`.
