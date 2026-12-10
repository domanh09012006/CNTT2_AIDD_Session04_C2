# Yêu cầu cho lệnh `undone`

Họ tên: Đỗ Đức Mạnh
Lớp: HN_KS24_CNTT2

Trong thư mục này còn có: `todo.js` (app hiện tại, chạy thử để biết app in ra gì), `VI_DU_KHUNG_TOT.md` (một khung tốt cho lệnh khác) và `kiem_khung.js` (công cụ kiểm hình thức khung).

Chạy thử (không bắt buộc): `node todo.js add "Đặt phòng họp"`, `node todo.js done 1`, `node todo.js list`, và thử `node todo.js done abc` để xem một thông báo lỗi trông thế nào.

Nhiệm vụ: viết khung bốn phần cho lệnh mới `undone <số>`, dựa trên `HOP_DONG.md` (hợp đồng app Todo hiện tại) và mục "Việc cần làm" bên dưới. Chỉ viết, chưa giao cho agent (việc giao là Bài 3).

## Việc cần làm (đề bài)

Thêm lệnh `undone <số>`: mở lại một việc đã đánh dấu xong, để nó trở lại chưa xong.

- Làm được: in `Đã mở lại #<số>: <tên việc>`, việc đó trở lại `[ ]` khi `list`.
- Chỉ đổi đúng việc được chỉ định, các việc khác giữ nguyên.
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: thiếu số, số không hợp lệ (ví dụ `abc`), số không có trong danh sách, việc đó chưa xong.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi tên hay đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Phần Tiêu chí hoàn thành từ 4 đến 6 gạch, mỗi gạch kiểm được bằng một lệnh cụ thể và nêu kết quả mong đợi (nhớ có cả trường hợp lỗi và lệnh cũ).

```text
Mục tiêu: Bổ sung lệnh `node todo.js undone <id>` vào `todo.js` để đánh dấu một công việc đã hoàn thành quay lại trạng thái chưa xong và in ra `Đã mở lại #<id>: <tên việc>`.

Bối cảnh: App Todo chạy bằng Node 22 (JavaScript) trong terminal với cú pháp `node todo.js <lệnh> [tham số]`. Tệp chạy chính là `todo.js` ở thư mục gốc, dùng hai mô-đun có sẵn `node:fs` và `node:path`, đọc và ghi tệp `todos.json` nằm cùng thư mục qua `path.join(__dirname, 'todos.json')` (chạy từ thư mục nào cũng đọc và ghi đúng tệp này). Dữ liệu JSON có dạng `{ nextId, tasks }`, mỗi phần tử trong `tasks` là `{ id, title, done }` (`done: false` là chưa xong, `done: true` là đã xong). Tệp `todo.js` hiện có ba lệnh trong `commands`: `add "<tên việc>"` in `Đã thêm #<số>: <tên việc>`, `list` in từng việc theo thứ tự tăng dần `id` dạng `#<số> [ ] <tên việc>` (chưa xong) hoặc `#<số> [x] <tên việc>` (đã xong) và in `Chưa có việc nào.` khi rỗng, `done <số>` in `Đã xong #<số>: <tên việc>`. Theo quy ước trong `fail()` và `HOP_DONG.md`, khi lệnh không thực hiện được phải in đúng một dòng nêu lý do ra `stderr`, thoát mã `1` và giữ nguyên `todos.json` (tương tự `done` in `Số việc không hợp lệ: "<giá trị>".` hoặc `Không có việc #<số>.`).

Ràng buộc: Chỉ sửa tệp `todo.js`, không sửa `HOP_DONG.md` hay các tệp khác. Chỉ dùng Node.js thuần với các mô-đun tích hợp sẵn (`node:fs`, `node:path`), tuyệt đối không cài thư viện ngoài. Không đổi tên, vị trí hay cấu trúc lưu trữ của `todos.json` (`nextId`, `tasks` gồm `id`, `title`, `done`). Lệnh `undone <id>` chỉ đổi `done` của đúng công việc được chỉ định từ `true` sang `false`, các công việc khác và `nextId` giữ nguyên. Khi gặp một trong bốn lỗi (thiếu `<id>`, `<id>` không phải số nguyên dương hợp lệ như `abc`/`0`/`-1`, không có công việc mang `<id>`, hoặc công việc vốn đang ở trạng thái chưa xong), phải in đúng một dòng nêu lý do ra `stderr`, thoát mã `1` và giữ nguyên `todos.json`. Giữ nguyên hoàn toàn hành vi, định dạng đầu ra và mã thoát của ba lệnh cũ (`add`, `list`, `done`).

Tiêu chí hoàn thành:
- Có việc `#1 [x] Đặt phòng họp` và `#2 [x] Gửi lịch demo`: chạy `node todo.js undone 1` in ra chính xác `Đã mở lại #1: Đặt phòng họp`, thoát mã `0`, sau đó chạy `node todo.js list` in lần lượt 2 dòng `#1 [ ] Đặt phòng họp` và `#2 [x] Gửi lịch demo`.
- Thiếu tham số `<id>`: chạy `node todo.js undone` in ra chính xác một dòng `Số việc không hợp lệ: "".` (trên `stderr`), thoát mã `1` và giữ nguyên nội dung `todos.json`.
- Tham số `<id>` không phải số nguyên dương hợp lệ: chạy `node todo.js undone abc` in ra `Số việc không hợp lệ: "abc".`, chạy `node todo.js undone 0` in ra `Số việc không hợp lệ: "0".`, chạy `node todo.js undone -1` in ra `Số việc không hợp lệ: "-1".` (mỗi lệnh 1 dòng trên `stderr`), đều thoát mã `1` và giữ nguyên `todos.json`.
- Không tìm thấy công việc mang `<id>` chỉ định: khi `todos.json` chỉ có việc `#1`, chạy `node todo.js undone 99` in ra chính xác một dòng `Không có việc #99.` (trên `stderr`), thoát mã `1` và giữ nguyên `todos.json`.
- Công việc vốn đang ở trạng thái chưa xong: khi có việc `#1 [ ] Đặt phòng họp`, chạy `node todo.js undone 1` in ra chính xác một dòng `Việc #1 chưa xong.` (trên `stderr`), thoát mã `1` và giữ nguyên `todos.json`.
- Ba lệnh cũ giữ nguyên hành vi: trên dữ liệu ban đầu chưa có `todos.json`, `node todo.js add "Đặt phòng họp"` in `Đã thêm #1: Đặt phòng họp`, `node todo.js list` in `#1 [ ] Đặt phòng họp`, `node todo.js done 1` in `Đã xong #1: Đặt phòng họp` và `node todo.js list` in `#1 [x] Đặt phòng họp` (đều thoát mã `0`).
```

## Tự kiểm

- [ ] Chạy `node kiem_khung.js YEU_CAU.md 4 6`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [ ] Mục tiêu chỉ một việc.
- [ ] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [ ] Ràng buộc nêu rõ cái gì không được đụng tới.
- [ ] Mỗi tiêu chí là một lệnh gõ được cộng với kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [ ] Đủ bốn trường hợp lỗi và cả lệnh cũ.
