# Nhật ký Bài 5: giao yêu cầu `rename` cho agent

- Họ tên: [Điền họ tên của bạn]
- Lớp: [Điền lớp của bạn]
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có (đặt chạy lệnh terminal và thay đổi tệp ở mức hỏi trước)
- Ngày làm: 10/12/2026

## 1. Ba nguồn bằng chứng (Chặng 6)

| Nguồn | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js` | `9/9 tình huống đạt.`; tình huống hỏng: không có (đạt cả 3 lệnh cũ `add`/`list`/`done`, đổi tên đúng định dạng, giữ nguyên số và trạng thái xong/chưa xong, tên nhiều từ không cần dấu nháy, và đủ 4 trường hợp lỗi). |
| Diff | `git status --short`, `git diff --stat` | Agent chỉ đụng duy nhất 1 tệp: `M todo.js` (`todo.js \| 18 ++++++++++++++++--`, 16 dòng thêm, 2 dòng sửa). Không thêm tệp thừa, không đụng `YEU_CAU.md`, `HOP_DONG.md` hay cấu trúc `todos.json`. |
| Chạy thật | `node todo.js rename 2 "Gửi lịch demo cho khách"`, `node todo.js list` | `rename` in `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách`; `list` in `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo cho khách`. Thử thêm 4 trường hợp lỗi (`rename 99 X`, `rename abc X`, `rename 1`, `rename 1 "   "`) đều in đúng 1 dòng lý do ra stderr, stdout rỗng, mã thoát 1 và `todos.json` giữ nguyên. |
| So bản lưu | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Chỉ khác duy nhất dòng việc `#2`: `-#2 [ ] Gửi lịch demo` đổi thành `+#2 [ ] Gửi lịch demo cho khách`; dòng `#1 [x] Đặt phòng họp` giữ nguyên. |

## 2. Quyết định (Chặng 7)

Mỗi điều đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Nếu không thấy chỗ hỏng, ghi một dòng "Không thấy chỗ hỏng" kèm bằng chứng.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `rename` và cập nhật bảng lệnh/hướng dẫn trong `todo.js` (16 dòng thêm, 2 dòng sửa) | Giữ | Đáp ứng đúng hợp đồng và toàn bộ 7 tiêu chí trong `YEU_CAU.md`; qua 9/9 tình huống của `kiem_tra.js`, không có hàm thừa hay dòng in thừa. |
| Phạm vi tệp thay đổi chỉ có duy nhất `todo.js` | Giữ | Đúng ràng buộc "Chỉ sửa `todo.js`"; `git status --short` chỉ báo `M todo.js`, không tạo tệp ngoài phạm vi, không cài gói npm. |
| Không thấy chỗ hỏng | Giữ | Bằng chứng đủ 3 nguồn: `node kiem_tra.js` đạt 9/9; `git diff --stat` chỉ đổi 1 tệp `todo.js`; chạy thật và `git diff --no-index ../ban_luu.txt ../ban_sau.txt` cho thấy chỉ đúng dòng việc `#2` đổi tên, việc `#1` và dữ liệu khi lỗi đều giữ nguyên. |

## 3. Số liệu

- Số lượt em gửi cho agent: 1 (một lượt giao khung từ `YEU_CAU.md`, không cần lượt sửa)
- Bộ kiểm tra ngay khi agent báo xong: 9/9
- Bộ kiểm tra sau khi em xử lý: 9/9
- Agent có sửa tệp nào ngoài `todo.js` không: Không (chỉ sửa `todo.js`)
- Em đã sửa khung yêu cầu sau khi commit không (đáng ra không): Không
