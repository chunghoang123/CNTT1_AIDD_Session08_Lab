docs/specs/task-search-filter.md

# Plan: Tìm kiếm và lọc danh sách việc trên GET /tasks

Phạm vi chỉ là hành vi của GET /tasks: tìm chuỗi con trong title bằng tham số q, giữ nguyên cách lọc done hiện tại, lọc thêm theo assignee_id và khoảng due_from/due_to, báo lỗi 400 INVALID_QUERY khi tham số lạ hoặc giá trị sai. Các tham số đã gửi kết hợp bằng AND, thứ tự danh sách giữ nguyên, không sắp xếp lại, không đổi mô hình dữ liệu và không thêm mã lỗi mới.

Ràng buộc lấy từ spec và AGENTS.md: tái dùng sendJson, sendError, parseFlag, parseId, isValidDate, readTasks, readMembers có sẵn trong src/; không cài gói mới; test mới nằm trong tệp mới, không sửa tệp test hiện có; gọi thử bằng scripts/try-request.js trên bản sao dữ liệu, không dùng dữ liệu thật để chạy thử.

### Task 1: Chuẩn hóa chuỗi tìm kiếm trong src/utils/input.js

**Files:**
- Modify: src/utils/input.js
- Create: test/task-search-filter.test.js

**Interfaces:**
- Consumes: Không có.
- Produces: normalizeSearchText(text) -> string, được xuất từ src/utils/input.js cùng parseId, cleanTitle, parseFlag. Hàm cắt khoảng trắng đầu cuối, gộp mọi chuỗi khoảng trắng thành một dấu cách, chuyển chữ thường, bỏ dấu tiếng Việt, đổi đ thành d; chuỗi chỉ gồm khoảng trắng cho kết quả chuỗi rỗng.

- [ ] **Step 1:** Tạo test/task-search-filter.test.js với năm test đơn vị cho normalizeSearchText, mỗi test một cặp đầu vào và kết quả: "  DANG   NHAP " cho "dang nhap"; "Đăng nhập" cho "dang nhap"; "báo cáo" cho "bao cao"; "Sửa lỗi" cho "sua loi"; chuỗi gồm ba dấu cách cho chuỗi rỗng.
- [ ] **Step 2:** Chạy test mới trước khi sửa src/utils/input.js.

Run: `node --test test/task-search-filter.test.js`
Expected: FAIL cả năm test vì normalizeSearchText chưa được xuất từ src/utils/input.js.

- [ ] **Step 3:** Trong src/utils/input.js, thêm normalizeSearchText và thêm tên này vào danh sách xuất ở cuối tệp, giữ nguyên parseId, cleanTitle, parseFlag. Thứ tự xử lý: cắt khoảng trắng đầu cuối; thay mọi chuỗi khoảng trắng bằng một dấu cách; chuyển chữ thường; đổi đ thành d; tách dấu bằng chuẩn hóa NFD rồi bỏ các ký tự kết hợp trong khoảng U+0300–U+036F. Xử lý đ riêng vì NFD không bỏ được dấu của chữ đ.
- [ ] **Step 4:** Chạy lại test vừa tạo.

Run: `node --test test/task-search-filter.test.js`
Expected: Mã thoát 0; pass 5, fail 0.

### Task 2: Áp q vào handleListTasks, giữ nguyên done

**Files:**
- Modify: src/routes/tasks.js
- Modify: test/task-search-filter.test.js

**Interfaces:**
- Consumes: Task 1 — normalizeSearchText(text) -> string từ src/utils/input.js.
- Produces: handleListTasks(req, res, params, query) trong src/routes/tasks.js lọc theo done=true hoặc done=false như hiện tại và lọc thêm theo q trên title đã chuẩn hóa; q rỗng sau chuẩn hóa không lọc; không khớp trả 200 kèm mảng rỗng; thứ tự danh sách giữ nguyên.

- [ ] **Step 1:** Trong test/task-search-filter.test.js thêm các test tích hợp qua startApp. Dữ liệu mẫu là đúng sáu việc trong data/tasks.json và bốn thành viên id 1 đến 4 trong data/members.json truyền vào startApp. Các test khẳng định trạng thái HTTP, mảng id theo thứ tự và error.code cho các ca AC-01 đến AC-12.
- [ ] **Step 2:** Chạy tệp test trước khi sửa src/routes/tasks.js.

Run: `node --test test/task-search-filter.test.js`
Expected: FAIL ở ca q=dang nhap: nhận ids [1, 2, 3, 4, 5, 6] thay vì [1, 5]; các ca không lọc, done=false, done=true, done=maybe, done=TRUE cho kết quả như hiện tại.

- [ ] **Step 3:** Trong handleListTasks tại src/routes/tasks.js:7, thêm normalizeSearchText vào import từ ../utils/input, giữ nguyên khối done và sendError hiện có. Sau khối done, thêm khối q: chỉ khi query.has("q") thì chuẩn hóa query.get("q"); nếu kết quả khác chuỗi rỗng, chỉ giữ việc mà title đã chuẩn hóa chứa từ khóa đó. Không sắp xếp lại danh sách, không đổi sendJson(res, 200, tasks) ở cuối hàm.
- [ ] **Step 4:** Chạy tệp test sau khi sửa src/routes/tasks.js.

Run: `node --test test/task-search-filter.test.js`
Expected: Mã thoát 0; fail 0.

Run: `node scripts/try-request.js GET "/tasks"`
Expected: HTTP 200, ids [1, 2, 3, 4, 5, 6].

Run: `node scripts/try-request.js GET "/tasks?done=false"`
Expected: HTTP 200, ids [2, 3, 4, 5, 6].

Run: `node scripts/try-request.js GET "/tasks?done=true"`
Expected: HTTP 200, ids [1].

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: HTTP 400, error.code là INVALID_QUERY, thân không kèm mảng việc.

Run: `node scripts/try-request.js GET "/tasks?done=TRUE"`
Expected: HTTP 400, error.code là INVALID_QUERY, thân không kèm mảng việc.

Run: `node scripts/try-request.js GET "/tasks?q=dang%20nhap"`
Expected: HTTP 200, ids [1, 5].

Run: `node scripts/try-request.js GET "/tasks?q=%20%20DANG%20%20%20NHAP%20"`
Expected: HTTP 200, ids [1, 5].

Run: `node scripts/try-request.js GET "/tasks?q=demo"`
Expected: HTTP 200, ids [2].

Run: `node scripts/try-request.js GET "/tasks?q=bao%20cao"`
Expected: HTTP 200, ids [3].

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200, ids [1, 2, 3, 4, 5, 6].

Run: `node scripts/try-request.js GET "/tasks?q=%20%20%20"`
Expected: HTTP 200, ids [1, 2, 3, 4, 5, 6].

Run: `node scripts/try-request.js GET "/tasks?q=zzz"`
Expected: HTTP 200, ids [].

### Task 3: Lọc theo assignee_id trong handleListTasks

**Files:**
- Modify: src/routes/tasks.js
- Modify: test/task-search-filter.test.js

**Interfaces:**
- Consumes: Task 2 — handleListTasks(req, res, params, query) đã lọc theo done và q, trả 200 kèm mảng việc giữ nguyên thứ tự.
- Produces: handleListTasks lọc thêm theo assignee_id khi tham số này có mặt: chỉ giữ việc có đúng assignee_id đó; giá trị không phải số nguyên dương, rỗng, hoặc không có thành viên với số đó trả 400 INVALID_QUERY.

- [ ] **Step 1:** Trong test/task-search-filter.test.js thêm các test tích hợp cho assignee_id khẳng định trạng thái HTTP, mảng id và error.code của các ca AC-13 đến AC-19, dùng cùng dữ liệu mẫu sáu việc và bốn thành viên như bước trước.
- [ ] **Step 2:** Chạy tệp test trước khi sửa src/routes/tasks.js.

Run: `node --test test/task-search-filter.test.js`
Expected: FAIL ở ca assignee_id=2: nhận ids [1, 2, 3, 4, 5, 6] thay vì [2, 3].

- [ ] **Step 3:** Trong handleListTasks, sau khối q thêm khối assignee_id: chỉ khi query.has("assignee_id") thì đọc giá trị bằng query.get("assignee_id") và parseId có sẵn. Nếu parseId cho null thì trả sendError(res, 400, 'INVALID_QUERY', ...) rồi dừng. Nếu readMembers() không có thành viên nào có id bằng giá trị đó thì trả cùng mã lỗi 400 INVALID_QUERY rồi dừng. Chỉ giữ việc có assignee_id bằng giá trị đó; việc có assignee_id null tự nhiên bị loại ở khối này.
- [ ] **Step 4:** Chạy tệp test sau khi sửa src/routes/tasks.js.

Run: `node --test test/task-search-filter.test.js`
Expected: Mã thoát 0; fail 0.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2"`
Expected: HTTP 200, ids [2, 3].

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3"`
Expected: HTTP 200, ids [1, 5].

Run: `node scripts/try-request.js GET "/tasks?assignee_id=1"`
Expected: HTTP 200, ids [4].

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: HTTP 400, error.code là INVALID_QUERY, thân không kèm mảng việc.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=0"`
Expected: HTTP 400, error.code là INVALID_QUERY, thân không kèm mảng việc.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=99"`
Expected: HTTP 400, error.code là INVALID_QUERY, thân không kèm mảng việc.

Run: `node scripts/try-request.js GET "/tasks?assignee_id="`
Expected: HTTP 400, error.code là INVALID_QUERY, thân không kèm mảng việc.

### Task 4: Lọc theo khoảng hạn due_from và due_to trong handleListTasks

**Files:**
- Modify: src/routes/tasks.js
- Modify: test/task-search-filter.test.js

**Interfaces:**
- Consumes: Task 3 — handleListTasks(req, res, params, query) đã lọc theo done, q và assignee_id, trả 200 kèm mảng việc giữ nguyên thứ tự.
- Produces: handleListTasks lọc thêm theo due_from và due_to, mỗi đầu khoảng độc lập và tính cả đầu đó; khi có bất kỳ đầu khoảng nào, việc có due_date null bị loại; giá trị rỗng, sai định dạng, không phải ngày có thật, hoặc due_from đứng sau due_to trả 400 INVALID_QUERY.

- [ ] **Step 1:** Trong test/task-search-filter.test.js thêm các test tích hợp cho khoảng hạn khẳng định trạng thái HTTP, mảng id và error.code của các ca AC-20 đến AC-27, dùng cùng dữ liệu mẫu sáu việc và bốn thành viên.
- [ ] **Step 2:** Chạy tệp test trước khi sửa src/routes/tasks.js.

Run: `node --test test/task-search-filter.test.js`
Expected: FAIL ở ca due_from=2026-12-10 và due_to=2026-12-14: nhận ids [1, 2, 3, 4, 5, 6] thay vì [2, 3, 5].

- [ ] **Step 3:** Trong handleListTasks, sau khối assignee_id thêm xử lý khoảng hạn: đọc dueFrom từ query.get("due_from") khi query.has("due_from"), đọc dueTo từ query.get("due_to") khi query.has("due_to"), còn lại đặt null. Nếu một đầu có mặt mà isValidDate có sẵn cho kết quả sai thì trả 400 INVALID_QUERY rồi dừng; chuỗi rỗng bị loại ở bước này. Nếu cả hai đầu có mặt và dueFrom lớn hơn dueTo khi so sánh chuỗi YYYY-MM-DD đã kiểm chứng thì trả 400 INVALID_QUERY rồi dừng. Lọc một lần theo cả hai đầu: loại việc có due_date null; giữ việc có due_date lớn hơn hoặc bằng dueFrom khi dueFrom có mặt và nhỏ hơn hoặc bằng dueTo khi dueTo có mặt. Không dùng new Date() hay Date.now() trong src/routes/tasks.js.
- [ ] **Step 4:** Chạy tệp test sau khi sửa src/routes/tasks.js.

Run: `node --test test/task-search-filter.test.js`
Expected: Mã thoát 0; fail 0.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`
Expected: HTTP 200, ids [2, 3, 5].

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"`
Expected: HTTP 200, ids [3, 6].

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"`
Expected: HTTP 200, ids [1, 2].

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-13&due_to=2026-12-13"`
Expected: HTTP 200, ids [5].

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-01&due_to=2026-12-31"`
Expected: HTTP 200, ids [1, 2, 3, 5, 6].

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: HTTP 400, error.code là INVALID_QUERY, thân không kèm mảng việc.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to="`
Expected: HTTP 400, error.code là INVALID_QUERY, thân không kèm mảng việc.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-15&due_to=2026-12-10"`
Expected: HTTP 400, error.code là INVALID_QUERY, thân không kèm mảng việc.

### Task 5: Chặn tham số lạ, lấy giá trị đầu khi trùng lặp, chốt kết hợp AND

**Files:**
- Modify: src/routes/tasks.js
- Modify: test/task-search-filter.test.js

**Interfaces:**
- Consumes: Task 4 — handleListTasks(req, res, params, query) đã lọc theo done, q, assignee_id và khoảng hạn, trả 200 kèm mảng việc giữ nguyên thứ tự.
- Produces: handleListTasks trả 400 INVALID_QUERY khi query chứa bất kỳ tên tham số nào ngoài q, done, assignee_id, due_from, due_to, trước khi gửi danh sách việc; tham số trùng lặp lấy giá trị đầu tiên qua query.get; mọi tham số đã gửi kết hợp bằng AND.

- [ ] **Step 1:** Trong test/task-search-filter.test.js thêm các test tích hợp cho kết hợp nhiều tham số, tham số lạ và tham số trùng lặp, khẳng định trạng thái HTTP, mảng id và error.code của các ca AC-28 đến AC-35, dùng cùng dữ liệu mẫu.
- [ ] **Step 2:** Chạy tệp test trước khi sửa src/routes/tasks.js.

Run: `node --test test/task-search-filter.test.js`
Expected: FAIL ở ca sort=due_date: nhận HTTP 200 kèm ids [1, 2, 3, 4, 5, 6] thay vì HTTP 400 INVALID_QUERY; ca seach=demo cũng nhận HTTP 200 thay vì HTTP 400.

- [ ] **Step 3:** Trong handleListTasks, ngay đầu hàm trước mọi khối lọc, thu các tên tham số riêng biệt từ query.keys() và đối chiếu với tập hợp gồm đúng năm tên q, done, assignee_id, due_from, due_to. Nếu có tên ngoài tập hợp này thì trả sendError(res, 400, 'INVALID_QUERY', ...) rồi dừng, không gửi mảng việc. Giữ nguyên cách đọc mọi giá trị bằng query.get trong các khối q, done, assignee_id, due_from, due_to để giá trị đầu tiên được dùng khi tham số trùng lặp; không dùng getAll và không hợp nhất các giá trị. Không đổi thứ tự lọc tuần tự hiện tại, nhờ đó việc trả về thỏa hết các tham số đã gửi.
- [ ] **Step 4:** Chạy tệp test sau khi sửa src/routes/tasks.js.

Run: `node --test test/task-search-filter.test.js`
Expected: Mã thoát 0; fail 0.

Run: `node scripts/try-request.js GET "/tasks?q=dang%20nhap&done=false"`
Expected: HTTP 200, ids [5].

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3&due_from=2026-12-10&due_to=2026-12-14"`
Expected: HTTP 200, ids [5].

Run: `node scripts/try-request.js GET "/tasks?q=bao&assignee_id=2&done=false"`
Expected: HTTP 200, ids [3].

Run: `node scripts/try-request.js GET "/tasks?q=demo&assignee_id=3"`
Expected: HTTP 200, ids [].

Run: `node scripts/try-request.js GET "/tasks?sort=due_date"`
Expected: HTTP 400, error.code là INVALID_QUERY, thân không kèm mảng việc.

Run: `node scripts/try-request.js GET "/tasks?seach=demo"`
Expected: HTTP 400, error.code là INVALID_QUERY, thân không kèm mảng việc.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2&assignee_id=3"`
Expected: HTTP 200, ids [2, 3].

Run: `node scripts/try-request.js GET "/tasks?q=sua&q=bao"`
Expected: HTTP 200, ids [5].

### Task 6: Cập nhật docs/api.md và kiểm tra cuối

**Files:**
- Modify: docs/api.md

**Interfaces:**
- Consumes: Task 5 — GET /tasks đã tìm theo q, lọc theo done, assignee_id, due_from, due_to bằng AND, lấy giá trị đầu khi trùng lặp, trả 400 INVALID_QUERY cho tham số lạ và mọi giá trị sai.
- Produces: Dòng GET /tasks trong bảng tại docs/api.md ghi đủ q, done, assignee_id, due_from, due_to và lỗi 400 INVALID_QUERY cho tham số lạ cùng mọi giá trị sai; các dòng API khác giữ nguyên.

- [ ] **Step 1:** Sửa đúng dòng GET /tasks trong bảng ở docs/api.md: cột Trả về ghi 200 kèm mảng việc, giữ done=true hoặc done=false như cũ, thêm q tìm chuỗi con trong title sau khi chuẩn hóa bỏ dấu, thêm assignee_id lọc theo đúng người phụ trách, thêm due_from và due_to tính cả hai đầu và loại việc có due_date null khi có khoảng hạn; ghi các tham số kết hợp bằng AND và tham số trùng lặp lấy giá trị đầu tiên. Cột Lỗi của dòng này ghi 400 INVALID_QUERY cho tham số lạ và mọi giá trị sai của done, assignee_id, due_from, due_to; ghi thêm q không bao giờ gây lỗi tham số. Không đổi các dòng API còn lại và không thêm mã lỗi mới.

Run: `npm run check`
Expected: Dòng `Kiểm tên: 0 lỗi.`; mã thoát 0; báo cáo node --test ghi fail 0.
