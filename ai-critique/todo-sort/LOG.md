# Nhật ký phản biện: spec và plan "sắp xếp danh sách việc"

Mức AI: AI-0 (tự làm, không hỏi AI, không mở Antigravity).

- Họ tên: Hoang Van Chung
- Lớp: CNTT1
- Agent báo (chép một câu từ `agent-session.txt`): "đã đối chiếu spec: mọi tiêu chí đều có task làm"
- Số tiêu chí của spec trước khi sửa: 5
- Số task của plan trước khi sửa: 3
- `node ../../check.mjs critique .` trước khi sửa (dòng "Kết quả"): Kết quả: 11/18 mục đạt.
- `node ../../check.mjs critique .` sau khi sửa (dòng "Kết quả"): Kết quả: 24/24 mục đạt.

Mỗi dòng là một chỗ trong spec hoặc plan của agent mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Nguồn" ghi điều đã cho bạn thấy chỗ này, một trong bốn chữ: Dữ liệu (đọc `data/tasks.json` hoặc chạy `try-request.js` trên mã hiện có), Mã (đọc mã có sẵn trong `src/`, `git grep`), Yêu cầu (lời chị Linh, Hà trong `linh-request.txt`, `agent-session.txt`), Đối chiếu (so spec với plan, so plan với chính nó). Phải có đủ ba nguồn Dữ liệu, Mã, Đối chiếu.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Chỗ trong tài liệu (tệp, dòng) | Nguồn | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| spec dòng 7 (User story) | Yêu cầu | Giữ | Đủ ba ý: ai, muốn gì, để làm gì; khớp lời chị Linh "việc gần hạn lên đầu" | `sed -n 7p docs/specs/sort-tasks.md` |
| spec dòng 11-12 (hai tiêu chí xếp theo hạn) | Dữ liệu | Sửa | Cả hai tiêu chí chỉ liệt kê 5 việc, bỏ sót việc #4 có due_date null trong data/tasks.json; bổ sung việc #4 xếp cuối ở cả hai chiều và ghi đề xuất này chờ chị Linh duyệt vì yêu cầu chưa nói việc chưa có hạn xếp ở đâu | `cat data/tasks.json` thấy việc #4 due_date null; `node scripts/try-request.js GET "/tasks?sort=due_date"` hiện trả HTTP 200 ids 1 đến 6 vì server chưa xếp |
| spec dòng 13 (thứ tự theo tên) | Dữ liệu | Sửa | Thứ tự spec ghi (2, 1, 3, 5, 6, 4) đặt việc #4 cuối là sai; so chuỗi theo ngôn ngữ vi cho thứ tự 2, 1, 4, 3, 5, 6 | `node -e "const t=require('./data/tasks.json');console.log([...t].sort((a,b)=>a.title.localeCompare(b.title,'vi')).map(x=>x.id).join(','))"` in ra 2,1,4,3,5,6 |
| spec (thiếu tiêu chí cho sort sai và sort rỗng) | Yêu cầu | Sửa | Hà đã dặn gửi sort sai thì báo lỗi như done=maybe, nhưng spec không có tiêu chí nào cho giá trị sort không hợp lệ; thêm tiêu chí sort=xyz và sort= rỗng đều trả 400 INVALID_QUERY | `git grep -n INVALID_QUERY src` cho thấy src/routes/tasks.js:11 done sai trả 400 INVALID_QUERY |
| spec (thiếu -title và ca sort kèm done=false) | Yêu cầu | Sửa | Hà nói một tham số sort, dấu trừ là xếp ngược và app hay gọi kèm done=false, nhưng spec chỉ có title tăng dần và chưa có ca kết hợp sort với done; thêm tiêu chí -title và sort=due_date kèm done=false | `cat ../agent-session.txt` dòng 8-10 |
| plan dòng 35 (lệnh kiểm Task 1) | Đối chiếu | Sửa | Lệnh kiểm lọc bỏ các việc chưa có hạn (filter(x => x.due_date)) nên in đúng 1,2,5,3,6 kể cả khi hàm so sánh lỗi với hạn null; sửa lệnh kiểm trên đủ sáu việc và kỳ vọng 1,2,5,3,6,4 | `sed -n 35p docs/plans/sort-tasks.md` bản gốc |
| plan dòng 54-59 (Task 2 và Expected) | Đối chiếu | Sửa | Task 2 làm cả xếp theo hạn, theo tên và xử lý giá trị khác trong một lần; Expected ghi "chạy ổn là xong" không so được. Tách thành Task 2 xếp theo hạn, Task 3 xếp theo tên và chặn giá trị sai, Task 4 cập nhật docs/api.md, mỗi Expected ghi đúng các việc theo thứ tự | `sed -n 59p docs/plans/sort-tasks.md` bản gốc in Expected: danh sách đã được xếp theo hạn, chạy ổn là xong |
| plan dòng 63-68 (Task 3 kiểm mơ hồ) | Đối chiếu | Loại bỏ | Task 3 chỉ viết "đảm bảo mọi thứ hoạt động đúng, không có lỗi gì" mà không có lệnh Run hay Expected cụ thể; dạng task này bị loại bỏ, thay bằng các lệnh kiểm cụ thể trong những task đã tách | `sed -n 68p docs/plans/sort-tasks.md` bản gốc |
| spec dòng 14 (không gửi sort) | Mã | Giữ | handleListTasks hiện không đọc sort và trả readTasks gốc theo thứ tự tệp, nên tiêu chí giữ thứ tự #1 đến #6 là đúng và làm mốc tương thích ngược | `node scripts/try-request.js GET /tasks` trả HTTP 200 ids 1, 2, 3, 4, 5, 6 |
| plan dòng 38-39 (npm run check ở Task 1) | Mã | Giữ | Bước kiểm phần cũ bằng npm run check là lệnh kiểm được, giữ nguyên trong plan sau sửa | `npm run check` in Kiểm tên: 0 lỗi, pass 6, fail 0 |
