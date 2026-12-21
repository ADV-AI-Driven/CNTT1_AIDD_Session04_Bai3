# Yêu cầu: lệnh `undone`

- **Mục tiêu:** Thêm lệnh `undone <số>` vào `todo.js` để bỏ đánh dấu hoàn thành một việc (chuyển từ `[x]` về `[ ]`), giúp người dùng sửa lại nếu đánh dấu nhầm.
- **Bối cảnh:** Ứng dụng hiện có các lệnh `add`, `list`, `done` trong `todo.js`, lưu dữ liệu tại `todos.json` cùng thư mục với `todo.js` và tuân theo `HOP_DONG.md`.
- **Ràng buộc:**
  - Chỉ sửa `todo.js`. Không sửa `HOP_DONG.md`, `kiem_tra.js`, `NHAT_KY.md` hay thêm gói npm ngoài.
  - Giữ nguyên hành vi và định dạng đầu ra của các lệnh cũ (`add`, `list`, `done`).
  - Nếu `<số>` thiếu, không phải số nguyên dương, hoặc không tồn tại trong danh sách thì in một dòng báo lỗi, giữ nguyên dữ liệu và thoát với mã `1`.
- **Tiêu chí hoàn thành:**
  - `node kiem_tra.js` đạt `8/8`.
  - `git status --short` chỉ hiện `M todo.js`.
  - `node todo.js undone 1` chuyển việc `#1` về `[ ]` và in `Đã bỏ xong #1: <tên việc>`.
