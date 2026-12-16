# Plan tự viết: Tìm kiếm và lọc GET /tasks

**Spec:** `docs/specs/task-search-filter.md`

### Task 1: Chuẩn hóa từ khóa và phân tích tham số truy vấn

**Files:**
- Modify: `src/utils/input.js`
- Create: `test/task-query.test.js`

**Interfaces:**
- Consumes: không có.
- Produces: `normalizeSearchText(text) -> string` (trim, gộp khoảng trắng thành một dấu cách, chữ thường, bỏ dấu, đ thành d); `parseTaskListQuery(query, members) -> { ok: true, filters } | { ok: false, message }` với filters gồm `q`, `done`, `assigneeId`, `dueFrom`, `dueTo`, chỉ chấp nhận năm tham số `q`, `done`, `assignee_id`, `due_from`, `due_to`.

- [ ] **Step 1: Viết hai hàm trong `src/utils/input.js`, tái dùng `parseFlag`, `parseId`, `isValidDate` có sẵn**

- [ ] **Step 2: Viết test mới cho chuẩn hóa và phân tích tham số (không sửa test có sẵn)**

Run: `node -e "const {normalizeSearchText}=require('./src/utils/input'); console.log(normalizeSearchText('  DANG   NHAP '))"`
Expected: `dang nhap`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, test pass hết gồm tệp test mới.

### Task 2: Áp tìm kiếm và lọc vào handleListTasks

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `normalizeSearchText`, `parseTaskListQuery` (Task 1).
- Produces: `GET /tasks` lọc AND theo mọi tham số đã chốt, lỗi tham số trả 400 `INVALID_QUERY`.

- [ ] **Step 1: Trong `handleListTasks`, gọi `parseTaskListQuery` trước, sai thì `sendError(res, 400, 'INVALID_QUERY', message)`; đúng thì lọc lần lượt theo q trên title đã chuẩn hóa, done, assignee_id, khoảng hạn (due_date null bị loại khi có due_from/due_to), giữ nguyên thứ tự danh sách.**

- [ ] **Step 2: Kiểm các ca chính bằng try-request**

Run: `node scripts/try-request.js GET "/tasks?q=dang%20nhap"`
Expected: HTTP 200, các việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=99"`
Expected: HTTP 400, `error.code` là `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-15&due_to=2026-12-10"`
Expected: HTTP 400, `error.code` là `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?sort=due_date"`
Expected: HTTP 400, `error.code` là `INVALID_QUERY`.

### Task 3: Ghi tham số vào docs/api.md và kiểm các ca còn lại của spec

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: hành vi của `GET /tasks` sau khi áp bộ lọc (Task 2).
- Produces: dòng `GET /tasks` trong `docs/api.md` ghi đủ `q`, `done`, `assignee_id`, `due_from`, `due_to` và lỗi 400 `INVALID_QUERY` cho tham số lạ/giá trị sai.

- [ ] **Step 1: Cập nhật dòng `GET /tasks` trong `docs/api.md`, không đổi dạng trả về và các dòng API khác**

- [ ] **Step 2: Chạy các ca kết hợp và biên còn lại**

Run: `node scripts/try-request.js GET "/tasks?q=dang%20nhap&done=false"`
Expected: HTTP 200, các việc #5.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`
Expected: HTTP 200, các việc #2, #3, #5.

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200, các việc #1, #2, #3, #4, #5, #6.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, test pass hết.
