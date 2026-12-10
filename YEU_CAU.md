# Yêu cầu cho lệnh `rename`

Họ tên: [Điền họ tên của bạn]
Lớp: [Điền lớp của bạn]

Nhiệm vụ: viết khung bốn phần cho lệnh mới `rename`, dựa trên `HOP_DONG.md` (hợp đồng app hiện tại) và đề bài bên dưới. Việc giao cho agent làm ở Chặng 5 của `../CAC_BUOC.md`.

## Việc cần làm (đề bài)

Thêm lệnh `rename <số> <tên mới>`: đổi tên một việc đã có.

- Làm được: in `Đã đổi tên #<số>: <tên cũ> -> <tên mới>`. Khi `list`, việc đó hiện tên mới.
- Số của việc và trạng thái xong / chưa xong giữ nguyên. Việc khác không bị đụng tới.
- Tên mới có thể gồm nhiều từ, kể cả khi gõ không có dấu nháy (ví dụ `node todo.js rename 1 Gửi lịch demo` thì tên mới là `Gửi lịch demo`).
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: số không hợp lệ (ví dụ `abc`), số không có trong danh sách, thiếu tên mới, tên mới rỗng.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Tiêu chí hoàn thành 5 đến 7 gạch; mỗi gạch là một lệnh cụ thể cộng kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `rename <số> <tên mới>` vào app Todo để đổi tên một việc đã có.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chạy chính là `todo.js` ở thư mục gốc của dự án, đang có ba lệnh `add`, `list`, `done` theo `HOP_DONG.md`. Dữ liệu lưu trong `todos.json` nằm cùng thư mục với `todo.js`. Khi chạy `list`, mỗi việc in theo dạng `#<số> [ ] <tên việc>` hoặc `#<số> [x] <tên việc>`.

Ràng buộc: Chỉ sửa `todo.js`, không thêm hoặc sửa tệp nào khác. Không cài gói npm, chỉ dùng mô-đun có sẵn của Node. Không đổi tên hay cách lưu của `todos.json`. Khi đổi tên phải giữ nguyên số của việc, trạng thái xong / chưa xong và không ảnh hưởng các việc khác. Tên mới có thể gồm nhiều từ kể cả khi gõ không có dấu nháy. Ba lệnh cũ `add`, `list`, `done` giữ nguyên. Khi không làm được phải in đúng một dòng nêu lý do ra stderr, thoát mã 1 và giữ nguyên dữ liệu.

Tiêu chí hoàn thành:
- Có việc #1 "Đặt phòng họp" và #2 "Gửi lịch demo": `node todo.js rename 2 "Gửi lịch demo cho khách"` in `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách` (mã 0), sau đó `node todo.js list` in `#1 [ ] Đặt phòng họp` và `#2 [ ] Gửi lịch demo cho khách`.
- Có việc #1 "A" đã hoàn thành (`[x]`): `node todo.js rename 1 "A mới"` đổi tên thành công và `node todo.js list` in `#1 [x] A mới` (giữ nguyên số và trạng thái xong).
- Tên mới nhiều từ không dùng dấu nháy: với việc #1 "A", `node todo.js rename 1 Gửi lịch demo` in `Đã đổi tên #1: A -> Gửi lịch demo` và `node todo.js list` in `#1 [ ] Gửi lịch demo`.
- Số không hợp lệ: `node todo.js rename abc X` in đúng một dòng lý do ra stderr, không in stdout, thoát mã 1 và giữ nguyên `todos.json`.
- Số không có trong danh sách: `node todo.js rename 99 X` in đúng một dòng lý do ra stderr, không in stdout, thoát mã 1 và giữ nguyên `todos.json`.
- Thiếu tên mới hoặc tên mới rỗng: `node todo.js rename 1` và `node todo.js rename 1 "   "` đều in đúng một dòng lý do ra stderr, không in stdout, thoát mã 1 và giữ nguyên `todos.json`.
- Ba lệnh cũ giữ nguyên: `node todo.js add "Đặt phòng họp"`, `node todo.js done 1`, `node todo.js list` lần lượt in `Đã thêm #1: Đặt phòng họp`, `Đã xong #1: Đặt phòng họp`, `#1 [x] Đặt phòng họp`.
```

## Tự kiểm

- [x] Chạy `node kiem_khung.js YEU_CAU.md 5 7`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Mục tiêu chỉ một việc.
- [x] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [x] Ràng buộc nêu rõ cái gì không được đụng tới.
- [x] Mỗi tiêu chí là một lệnh gõ được cộng kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [x] Có trường hợp thành công, bốn trường hợp lỗi và lệnh cũ.
