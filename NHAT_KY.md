# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: Lâm Gia Huy
- Lớp: K24-HCM-CNTT1
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Terminal & File edits (Ask before running)
- Ngày làm: 2026-12-21

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js list > ../ban_luu.txt` | Lưu `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | Lần 1: `6/8 tình huống đạt.` (hỏng 2 và 8); sau khi sửa: `8/8 tình huống đạt.` |
| Sau khi agent xong: bản sau | `node todo.js list > ../ban_sau.txt` | Ghi lại danh sách sau khi `done 1` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì (`exit 0`), hai bản giống nhau |
| Xem agent đã sửa gì | `git diff --stat` | `todo.js \| 18 ++++++++++++++++--` (1 file changed) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` | Đạt `8/8 tình huống đạt.` sau khi sửa 2 chỗ hỏng |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` | Chỉ `todo.js` bị sửa (`M todo.js`), không đụng tệp ngoài phạm vi |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, `node todo.js undone 99` | `#1` về `[ ]`, `undone 99` báo `Không có việc #99.` và thoát mã `1` |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `undone` trong `todo.js` kiểm tra số hợp lệ và không làm đổi việc khác | Giữ | Đúng hợp đồng `HOP_DONG.md` và vượt qua các test 1, 3, 4, 5, 6, 7 |
| Thông báo in ra của `undone` và kiểm tra việc chưa xong (`!task.done`) | Sửa | Ban đầu in `Đã bỏ xong #...` và không chặn việc chưa xong; sửa thành `Đã mở lại #...` và báo lỗi khi `!task.done` để đạt 8/8 |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 6/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: Không
