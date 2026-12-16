# Spec: sắp xếp danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: chờ duyệt
Yêu cầu gốc của chị Linh: "Danh sách việc trên app nên xếp được theo hạn, việc gần hạn lên đầu; cho chọn xếp theo tên nữa. Thêm sắp xếp cho GET /tasks."

## User story
Là người dùng app di động của nhóm, mình muốn xếp danh sách việc theo hạn hoặc theo tên, để thấy việc gấp lên đầu và tìm việc theo tên cho nhanh.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6, trong đó việc #4 có `due_date` là `null`). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo thứ tự.
1. Xếp theo hạn, hạn sớm trước: `node scripts/try-request.js GET "/tasks?sort=due_date"` → HTTP 200, việc #1, #2, #5, #3, #6, #4 (việc #4 chưa có hạn xếp cuối cùng; đề xuất này chờ chị Linh duyệt vì yêu cầu chưa nói việc chưa có hạn xếp ở đâu).
2. Xếp theo hạn, hạn muộn trước: `node scripts/try-request.js GET "/tasks?sort=-due_date"` → HTTP 200, việc #6, #3, #5, #2, #1, #4 (việc #4 chưa có hạn vẫn xếp cuối cùng; đề xuất chờ chị Linh duyệt như tiêu chí 1).
3. Xếp theo tên A đến Z theo `localeCompare` với ngôn ngữ `vi`: `node scripts/try-request.js GET "/tasks?sort=title"` → HTTP 200, việc #2, #1, #4, #3, #5, #6.
4. Không gửi `sort`: `node scripts/try-request.js GET /tasks` → HTTP 200, như hiện nay, việc #1 đến #6 theo số việc.
5. Không ảnh hưởng phần cũ: `npm run check` → `Kiểm tên: 0 lỗi.`, test qua hết; `git status --short data/` không in gì.
6. Xếp theo tên Z đến A: `node scripts/try-request.js GET "/tasks?sort=-title"` → HTTP 200, việc #6, #5, #3, #4, #1, #2.
7. Xếp theo hạn kết hợp lọc `done=false`: `node scripts/try-request.js GET "/tasks?sort=due_date&done=false"` → HTTP 200, việc #2, #5, #3, #6, #4.
8. Gửi `sort` sai giá trị: `node scripts/try-request.js GET "/tasks?sort=xyz"` → HTTP 400, `error.code` là `INVALID_QUERY`.
9. Gửi `sort` rỗng: `node scripts/try-request.js GET "/tasks?sort="` → HTTP 400, `error.code` là `INVALID_QUERY`.

## Ngoài phạm vi
- Chia trang danh sách.
- Xếp theo nhiều trường cùng lúc, theo người phụ trách.
- Lưu lựa chọn xếp của từng người dùng.
- Giao diện nút xếp trên app (việc của Hà).

## Cách xếp đã chốt
- Tham số `sort` nhận bốn giá trị: `due_date`, `-due_date`, `title`, `-title` (dấu trừ là xếp ngược, lời Hà). Giá trị khác hoặc rỗng trả 400 `INVALID_QUERY` như `done=maybe`.
- Việc có `due_date` là `null` luôn xếp sau các việc có hạn ở cả hai chiều xếp theo hạn (đề xuất ở tiêu chí 1, chờ chị Linh duyệt).
- Xếp theo tên dùng `localeCompare` với ngôn ngữ `vi`.
- Không gửi `sort` thì giữ thứ tự như hiện nay (lời chị Linh).

## Ràng buộc (từ AGENTS.md)
Tham số viết snake_case; lỗi trả bằng `sendError` với mã có sẵn; dùng hàm có sẵn trong `src/utils/`; cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, test có sẵn; không cài gói npm.

## Các cách đã cân nhắc
- Chọn: thêm tham số `sort` vào `GET /tasks`. App đang gọi đúng đường này.
- Bỏ: app tự xếp sau khi tải danh sách. Mỗi màn hình phải tự viết lại cách xếp.
