# Tìm kiếm và lọc danh sách việc trên `GET /tasks`

Nguồn yêu cầu: chị Linh giao thêm tìm kiếm và lọc cho `GET /tasks`; Hà là người dùng phía app cần các nút lọc và ô tìm.

## User story

- Là Hà, người dùng app, tôi muốn gõ một phần tên việc vào ô tìm để nhanh thấy việc cần xem, kể cả khi gõ không dấu, để Caps Lock, hay thừa khoảng trắng ở đầu, cuối hoặc giữa hai chữ.
- Là Hà, tôi muốn bật cùng lúc các nút lọc theo người phụ trách, xong hay chưa xong, và hạn từ ngày này đến ngày kia để danh sách hẹp xuống đúng các việc thỏa hết mọi nút đang bật.
- Là chị Linh, tôi muốn xem việc của từng người có hạn trong một tuần cụ thể để họp nhóm, trong đó việc chưa đặt hạn không tính là việc có hạn trong tuần.
- Là Hà, tôi muốn server báo lỗi khi tôi gửi nhầm tên tham số hoặc giá trị tham số sai, để tôi biết mình gửi sai thay vì tưởng đã lọc đúng trong khi danh sách vẫn đầy đủ.

## Quyết định đã chốt

| Tham số | Ý nghĩa | Giá trị hợp lệ và hành vi | Giá trị sai |
|---|---|---|---|
| `q` | Tìm trong tên việc | Chỉ tìm chuỗi con trong `title`. Cả từ khóa và `title` đều được chuẩn hóa giống nhau: cắt khoảng trắng đầu cuối, gộp mọi chuỗi khoảng trắng thành một dấu cách, chuyển chữ thường, bỏ dấu tiếng Việt và đổi `đ` thành `d`. `q` rỗng sau chuẩn hóa thì không lọc. Không khớp việc nào thì trả `200` kèm mảng rỗng. | Không bao giờ gây lỗi tham số |
| `done` | Lọc xong hay chưa xong, giữ nguyên như cũ | Chỉ nhận đúng `true` hoặc `false` | Giá trị khác hoặc rỗng trả `400 INVALID_QUERY` |
| `assignee_id` | Lọc theo người phụ trách bằng số thành viên | Giữ việc có đúng `assignee_id` đó. Việc chưa gán người phụ trách tự nhiên bị loại khi lọc này. | Không phải số nguyên dương, rỗng, hoặc không có thành viên với số đó đều trả `400 INVALID_QUERY` |
| `due_from` | Đầu khoảng hạn | Tùy chọn độc lập, tính cả đầu khoảng, phải là ngày có thật dạng `YYYY-MM-DD` | Rỗng hoặc sai định dạng trả `400 INVALID_QUERY` |
| `due_to` | Cuối khoảng hạn | Tùy chọn độc lập, tính cả cuối khoảng, phải là ngày có thật dạng `YYYY-MM-DD` | Rỗng hoặc sai định dạng trả `400 INVALID_QUERY`, `due_from` đứng sau `due_to` cũng trả `400 INVALID_QUERY` |
| Tham số lạ | Bất kỳ tên nào ngoài năm tham số trên | Không có | Trả `400 INVALID_QUERY`, không bỏ qua và không trả danh sách một phần |
| Tham số trùng lặp | Cùng một tham số gửi nhiều lần trong một lần gọi | Lấy giá trị đầu tiên, không hợp nhất các giá trị | Theo giá trị đầu tiên |

Quy tắc kết hợp và giữ nguyên:

- Các tham số có mặt kết hợp bằng AND, việc trả về phải thỏa hết các tham số đã gửi.
- Chỉ loại việc không thỏa điều kiện, giữ nguyên thứ tự danh sách hiện tại, không sắp xếp lại.
- Khi có bất kỳ đầu khoảng hạn nào, việc có `due_date` là `null` bị loại, việc chưa đặt hạn không tính là việc có hạn trong khoảng.
- Thành công giữ nguyên dạng cũ là `200` kèm mảng việc, thân lỗi giữ nguyên dạng ở `docs/api.md`, mọi lỗi tham số truy vấn dùng chung mã `400 INVALID_QUERY` và không kèm danh sách việc một phần.
- Không đổi mô hình dữ liệu việc và thành viên, không thêm mã lỗi mới.

Dữ liệu thật dùng cho các tiêu chí dưới đây gồm việc #1 đến #6 trong `data/tasks.json`, thành viên số 1 đến 4 trong `data/members.json`. Thứ tự mong đợi là thứ tự hiện tại trong danh sách.

## Tiêu chí chấp nhận

Mỗi tiêu chí là một lệnh chạy tại thư mục gốc dự án, kèm mã HTTP mong đợi và các việc trả về theo đúng thứ tự, ghi theo `id`, hoặc mã lỗi mong đợi.

### Không lọc và tương thích ngược với `done`

- AC-01: `node scripts/try-request.js GET "/tasks"` → mong đợi `HTTP 200`, các việc #1, #2, #3, #4, #5, #6.
- AC-02: `node scripts/try-request.js GET "/tasks?done=false"` → mong đợi `HTTP 200`, các việc #2, #3, #4, #5, #6.
- AC-03: `node scripts/try-request.js GET "/tasks?done=true"` → mong đợi `HTTP 200`, các việc #1.
- AC-04: `node scripts/try-request.js GET "/tasks?done=maybe"` → mong đợi `HTTP 400`, `error.code` là `INVALID_QUERY`.
- AC-05: `node scripts/try-request.js GET "/tasks?done=TRUE"` → mong đợi `HTTP 400`, `error.code` là `INVALID_QUERY`.

### Tìm kiếm bằng `q`

- AC-06: `node scripts/try-request.js GET "/tasks?q=dang%20nhap"` → mong đợi `HTTP 200`, các việc #1, #5, tức tìm không dấu khớp việc #1 “Duyệt giao diện màn hình đăng nhập” và việc #5 “Sửa lỗi đăng nhập trên Android”.
- AC-07: `node scripts/try-request.js GET "/tasks?q=%20%20DANG%20%20%20NHAP%20"` → mong đợi `HTTP 200`, các việc #1, #5, tức vẫn khớp khi gõ hoa và thừa khoảng trắng ở đầu, cuối, giữa hai chữ.
- AC-08: `node scripts/try-request.js GET "/tasks?q=demo"` → mong đợi `HTTP 200`, các việc #2.
- AC-09: `node scripts/try-request.js GET "/tasks?q=bao%20cao"` → mong đợi `HTTP 200`, các việc #3, tức `bao cao` không dấu khớp “báo cáo” trong tên việc #3.
- AC-10: `node scripts/try-request.js GET "/tasks?q="` → mong đợi `HTTP 200`, các việc #1, #2, #3, #4, #5, #6, tức `q` rỗng không lọc.
- AC-11: `node scripts/try-request.js GET "/tasks?q=%20%20%20"` → mong đợi `HTTP 200`, các việc #1, #2, #3, #4, #5, #6, tức `q` chỉ gồm khoảng trắng sau chuẩn hóa thì không lọc.
- AC-12: `node scripts/try-request.js GET "/tasks?q=zzz"` → mong đợi `HTTP 200`, ids `[]`, tức không khớp việc nào thì mảng rỗng chứ không lỗi.

### Lọc theo `assignee_id`

- AC-13: `node scripts/try-request.js GET "/tasks?assignee_id=2"` → mong đợi `HTTP 200`, các việc #2, #3.
- AC-14: `node scripts/try-request.js GET "/tasks?assignee_id=3"` → mong đợi `HTTP 200`, các việc #1, #5.
- AC-15: `node scripts/try-request.js GET "/tasks?assignee_id=1"` → mong đợi `HTTP 200`, các việc #4, việc #4 có hạn `null` vẫn được giữ khi không lọc khoảng hạn.
- AC-16: `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → mong đợi `HTTP 400`, `error.code` là `INVALID_QUERY`.
- AC-17: `node scripts/try-request.js GET "/tasks?assignee_id=0"` → mong đợi `HTTP 400`, `error.code` là `INVALID_QUERY`.
- AC-18: `node scripts/try-request.js GET "/tasks?assignee_id=99"` → mong đợi `HTTP 400`, `error.code` là `INVALID_QUERY`, vì không có thành viên #99.
- AC-19: `node scripts/try-request.js GET "/tasks?assignee_id="` → mong đợi `HTTP 400`, `error.code` là `INVALID_QUERY`.

### Lọc theo khoảng hạn `due_from`, `due_to`

- AC-20: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"` → mong đợi `HTTP 200`, các việc #2, #3, #5, tính cả việc #2 đúng đầu khoảng 2026-12-10 và việc #3 đúng cuối khoảng 2026-12-14, việc #4 hạn `null` bị loại.
- AC-21: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"` → mong đợi `HTTP 200`, các việc #3, #6, chỉ lọc một đầu vẫn đúng.
- AC-22: `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"` → mong đợi `HTTP 200`, các việc #1, #2, chỉ lọc một đầu vẫn đúng.
- AC-23: `node scripts/try-request.js GET "/tasks?due_from=2026-12-13&due_to=2026-12-13"` → mong đợi `HTTP 200`, các việc #5, khoảng một ngày vẫn tính cả hai đầu trùng nhau.
- AC-24: `node scripts/try-request.js GET "/tasks?due_from=2026-12-01&due_to=2026-12-31"` → mong đợi `HTTP 200`, các việc #1, #2, #3, #5, #6, việc #4 hạn `null` bị loại dù khoảng phủ hết mọi ngày có hạn.
- AC-25: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → mong đợi `HTTP 400`, `error.code` là `INVALID_QUERY`, vì 2026-02-30 không phải ngày có thật.
- AC-26: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to="` → mong đợi `HTTP 400`, `error.code` là `INVALID_QUERY`, vì `due_to` rỗng.
- AC-27: `node scripts/try-request.js GET "/tasks?due_from=2026-12-15&due_to=2026-12-10"` → mong đợi `HTTP 400`, `error.code` là `INVALID_QUERY`, vì đầu khoảng đứng sau cuối khoảng.

### Kết hợp nhiều tham số bằng AND

- AC-28: `node scripts/try-request.js GET "/tasks?q=dang%20nhap&done=false"` → mong đợi `HTTP 200`, các việc #5, việc #1 khớp tìm nhưng đã xong nên bị loại bởi `done=false`.
- AC-29: `node scripts/try-request.js GET "/tasks?assignee_id=3&due_from=2026-12-10&due_to=2026-12-14"` → mong đợi `HTTP 200`, các việc #5, việc #1 của thành viên 3 có hạn 2026-12-08 nên bị loại bởi khoảng hạn.
- AC-30: `node scripts/try-request.js GET "/tasks?q=bao&assignee_id=2&done=false"` → mong đợi `HTTP 200`, các việc #3.
- AC-31: `node scripts/try-request.js GET "/tasks?q=demo&assignee_id=3"` → mong đợi `HTTP 200`, ids `[]`, vì việc #2 khớp `q` nhưng thuộc thành viên khác.

### Tham số lạ và tham số trùng lặp

- AC-32: `node scripts/try-request.js GET "/tasks?sort=due_date"` → mong đợi `HTTP 400`, `error.code` là `INVALID_QUERY`, vì `sort` ngoài danh sách đã chốt và không trả danh sách đầy đủ.
- AC-33: `node scripts/try-request.js GET "/tasks?seach=demo"` → mong đợi `HTTP 400`, `error.code` là `INVALID_QUERY`, vì gõ nhầm tên tham số phải báo lỗi.
- AC-34: `node scripts/try-request.js GET "/tasks?assignee_id=2&assignee_id=3"` → mong đợi `HTTP 200`, các việc #2, #3, lấy giá trị đầu tiên khi tham số trùng lặp.
- AC-35: `node scripts/try-request.js GET "/tasks?q=sua&q=bao"` → mong đợi `HTTP 200`, các việc #5, lấy giá trị đầu tiên của `q` khi trùng lặp, `sua` không dấu khớp “Sửa” trong tên việc #5.
- AC-36: `npm run check` → mong đợi in `Kiểm tên: 0 lỗi.` và toàn bộ test qua hết (pass), phần cũ không bị phá vỡ.

## Ngoài phạm vi

- Tìm theo tên thành viên phụ trách, ô tìm chỉ tìm trong tên việc ở đợt này, nhu cầu đó để lần sau.
- Sắp xếp kết quả theo hạn hay tiêu chí khác, thứ tự giữ như danh sách hiện nay.
- Chia trang, giới hạn số lượng kết quả, hoặc trả tổng số việc kèm danh sách.
- Thêm endpoint tìm kiếm riêng, `GET /tasks` là điểm chạm duy nhất của đợt này.
- Chọn nhiều người phụ trách cùng lúc theo kiểu OR trên cùng một tham số, tham số trùng lặp lấy giá trị đầu tiên.
- Đổi mô hình dữ liệu việc và thành viên, đổi dạng trả về thành công, thêm mã lỗi mới ngoài `400 INVALID_QUERY` cho tham số truy vấn sai.

## Cập nhật tài liệu khi triển khai

- Khi triển khai, cập nhật dòng `GET /tasks` trong bảng ở `docs/api.md` để ghi các tham số `q`, `assignee_id`, `due_from`, `due_to`, giữ `done` như cũ, và ghi rõ tham số lạ cùng mọi giá trị sai trả `400 INVALID_QUERY`.
