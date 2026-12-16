# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Hoang Van Chung
- Lớp: CNTT1
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): không thấy - phiên làm việc này dùng agent ngoài Antigravity, vẫn theo đúng hai lời giao cố định của buổi học
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review (mặc định theo tài liệu buổi học; phiên hiện tại không có hộp xin quyền của Antigravity)
- Ngày làm: 16/12/2026

## 1. Nhật ký brainstorm

Mỗi lượt agent nhắn một dòng. Cột 2 chép nguyên văn câu hỏi của agent (câu có dấu hỏi) hoặc tóm tắt điều agent đề xuất, trình bày lại. Cột 3 ghi một trong năm loại: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác (lời của agent không thuộc bốn loại đầu, ví dụ báo đã ghi spec). Cột 4 chép câu các bạn đã gửi. Cột 5 ghi một trong bốn nguồn: Lời chị Linh, Lời Hà (chép từ `requester-notes.md`), Mình quyết (kèm lý do ngắn), Đồng ý đề xuất.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Hà cần tìm kiếm và lọc danh sách việc theo những trường nào là chính, chọn một trong các phương án A, B hoặc C? | Lựa chọn | Hà: "Nút lọc gồm: theo người phụ trách (app có sẵn số của từng thành viên), xong hay chưa xong (cái này API đã có rồi), và theo hạn từ ngày đến ngày. Người dùng hay bật nhiều nút cùng lúc, kết quả phải thỏa hết các nút đang bật." Chị Linh: "Ô tìm chỉ tìm trong tên việc thôi." Chọn phương án B. | Lời Hà |
| 2 | Tên các tham số query mới nên đặt là q, assignee_id, due_from, due_to theo phương án A, hay chọn một tên khác theo phương án B hoặc C? | Lựa chọn | Đồng ý phương án A: q, assignee_id, due_from, due_to, khớp snake_case và tên trường đã có trong docs/api.md. | Đồng ý đề xuất |
| 3 | Từ khóa q nên khớp với tên việc theo cách nào trong ba cách sau? | Lựa chọn | Hà: "Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra. Người dùng gõ trên điện thoại nên hay gõ không dấu, có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ." Đồng ý phương án A kèm bổ sung: gộp mọi chuỗi khoảng trắng trong từ khóa thành một dấu cách; q rỗng sau xử lý thì không lọc. | Lời Hà |
| 4 | Khi assignee_id không dùng được thì GET /tasks nên trả lỗi hay trả danh sách rỗng theo cách nào trong ba cách sau? | Lựa chọn | Đồng ý phương án A: sai định dạng hoặc không có thành viên đều trả 400 INVALID_QUERY, không trả danh sách đầy đủ hay mảng rỗng. | Đồng ý đề xuất |
| 5 | Khoảng hạn due_from và due_to nên hiểu theo cách nào trong ba cách sau? | Lựa chọn | Đồng ý phương án A. Chị Linh: "Việc chưa đặt hạn thì không tính là việc có hạn trong tuần." Khoảng tính cả hai đầu, rỗng/sai định dạng/due_from sau due_to đều 400 INVALID_QUERY. | Đồng ý đề xuất |
| 6 | Thứ tự kết quả của GET /tasks khi có tìm kiếm và lọc nên giữ hay đổi theo cách nào trong ba cách sau? | Lựa chọn | Chị Linh: "Lần này chưa cần sắp xếp hay chia trang. Thứ tự cứ như danh sách hiện nay." Chọn phương án A: giữ nguyên thứ tự. | Lời chị Linh |
| 7 | Ba cách làm A mở rộng handleListTasks, B tách module truy vấn riêng, C thêm endpoint tìm kiếm riêng. Bạn chọn cách A, cách B hay cách C? | Cách làm | Cách A. | Đồng ý đề xuất |
| 8 | Phần 1 tổng quan và phạm vi: chỉ mở rộng GET /tasks theo cách A, giữ thứ tự, không sắp xếp chia trang. Điều gì sai hoặc còn thiếu? | Trình bày lại | Đúng rồi. | Đồng ý đề xuất |
| 9 | Phần 2 tìm kiếm bằng q: chỉ trong title, chuẩn hóa hoa thường, dấu, khoảng trắng kể cả ở giữa; q rỗng không lọc; không khớp trả mảng rỗng. Điều gì sai hoặc còn thiếu? | Trình bày lại | Đúng rồi. | Đồng ý đề xuất |
| 10 | Phần 3 lọc done và assignee_id: done giữ nguyên; assignee_id sai định dạng hoặc không có thành viên trả 400 INVALID_QUERY. Điều gì sai hoặc còn thiếu? | Trình bày lại | Đúng rồi. | Đồng ý đề xuất |
| 11 | Phần 4 khoảng hạn: tính cả hai đầu, một đầu vẫn lọc được, việc due_date null bị loại khi có khoảng hạn, due_from sau due_to trả 400. Điều gì sai hoặc còn thiếu? | Trình bày lại | Đúng rồi. | Đồng ý đề xuất |
| 12 | Phần 5 kết hợp AND, lỗi chung 400 INVALID_QUERY, tham số lạ bỏ qua như hành vi hiện tại. Điều gì sai hoặc còn thiếu? | Trình bày lại | Sai ý tham số lạ bỏ qua. Hà: "Hôm trước mình gõ nhầm tên tham số, server lờ đi, trả đủ cả danh sách, mình tưởng đã lọc. Gửi tham số mà server không hiểu thì báo lỗi giúp mình." Tham số ngoài danh sách đã chốt phải trả 400 INVALID_QUERY. Các ý còn lại đúng. | Lời Hà |
| 13 | Phần 6 cập nhật docs/api.md và nghiệm thu bằng lệnh try-request kèm HTTP và ids hoặc mã lỗi. Điều gì sai hoặc còn thiếu? | Trình bày lại | Đúng rồi. | Đồng ý đề xuất |
| 14 | Tóm tắt 12 quyết định đã chốt và dừng chờ xác nhận. | Khác | Xác nhận toàn bộ các quyết định trên, ghi spec vào docs/specs/task-search-filter.md, không sửa tệp khác, không commit. | Mình quyết (xác nhận sau khi đối chiếu với requester-notes) |
| 15 | Đã ghi spec xong tại docs/specs/task-search-filter.md gồm AC-01 đến AC-35, không sửa tệp khác, không commit, chưa lập plan. | Khác | (Không gửi thêm lượt nào, dừng đúng lời giao: ghi spec xong thì dừng.) | Mình quyết (dừng đúng lời giao) |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi kèm nguồn trong ngoặc (lời chị Linh, lời Hà, mình quyết, đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- Thêm lọc theo assignee_id và khoảng hạn due_from/due_to bên cạnh tìm theo tên việc và lọc done đã có, các lọc kết hợp bằng AND (lời Hà).
- Ô tìm chỉ tìm trong tên việc (trường title), không tìm theo tên người phụ trách ở đợt này (lời chị Linh).
- Tên tham số: q, done, assignee_id, due_from, due_to theo snake_case, ghi vào bảng docs/api.md khi triển khai (đề xuất của agent, mình đồng ý).
- q khớp chuỗi con không phân biệt hoa thường và dấu tiếng Việt (đổi đ thành d), gộp mọi chuỗi khoảng trắng thành một dấu cách kể cả ở giữa hai chữ, q rỗng sau chuẩn hóa thì không lọc (lời Hà).
- Không khớp từ khóa nào thì trả 200 kèm mảng rỗng (lời Hà).
- assignee_id sai định dạng, rỗng hoặc không có thành viên với số đó đều trả 400 INVALID_QUERY (đề xuất của agent, mình đồng ý).
- Khoảng hạn tính cả hai đầu, gửi một đầu vẫn lọc được, due_from sau due_to trả 400 INVALID_QUERY (đề xuất của agent, mình đồng ý).
- Việc due_date null bị loại khi có bất kỳ đầu khoảng hạn nào (lời chị Linh).
- Giữ nguyên thứ tự danh sách hiện tại, không sắp xếp và không chia trang ở đợt này (lời chị Linh).
- Cách làm A: mở rộng handleListTasks, tái dùng parseFlag/parseId/isValidDate sẵn có, thêm helper chuẩn hóa chuỗi tìm kiếm trong src/utils/input.js (đề xuất của agent, mình đồng ý).
- Tham số lạ ngoài danh sách đã chốt trả 400 INVALID_QUERY, không bỏ qua như hành vi cũ (lời Hà, đính chính khi agent trình bày phần 5).
- Tham số gửi trùng lặp lấy giá trị đầu tiên (đề xuất của agent, mình đồng ý).

## 3. Duyệt spec

- Tên tệp spec: docs/specs/task-search-filter.md
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): Kết quả: 5/7 mục đạt. Chưa đạt mục "mỗi tiêu chí có lệnh và kết quả mong đợi" (các tiêu chí ghi kết quả dạng ids [1, 2...] chưa được tính là kết quả cụ thể) và mục "giữ phần cũ chạy đúng" (thiếu tiêu chí npm run check).
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): Tự sửa tay (AI-0). Đổi toàn bộ kết quả dạng ids [...] sang dạng "các việc #n" để máy và người cùng đọc được từng việc, thêm tiêu chí AC-36 `npm run check`. Đã đếm tay kỳ vọng trên data/tasks.json, ví dụ q=dang nhap ra việc #1 và #5, khoảng 2026-12-10 đến 2026-12-14 ra việc #2, #3, #5.
- `node check.mjs spec <tệp spec>` sau khi sửa: Kết quả: 7/7 mục đạt (36 tiêu chí).

## 4. Lập plan

- Tên tệp plan: docs/plans/task-search-filter.md
- `node check.mjs plan <tệp plan>`: Kết quả: 7/7 mục đạt (6 task, độ phủ 34/34 tiêu chí có truy vấn), ngay lần kiểm đầu.
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): Không có task nào ôm cả tính năng — plan chia chuẩn hóa chuỗi (Task 1), q+done (Task 2), assignee_id (Task 3), khoảng hạn (Task 4), tham số lạ và AND (Task 5), docs/api.md (Task 6); mỗi task có test chạy trước khi sửa, lệnh try-request và Expected cụ thể từng việc/mã lỗi. Không cần gửi tin sửa, không sửa tay chỗ nào.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 16 | 0 | Không |
| Plan | 1 | 0 | Không |
