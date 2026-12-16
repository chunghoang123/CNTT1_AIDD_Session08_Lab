# Sắp xếp danh sách việc Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để đọc diff, chưa sang task sau.

**Goal:** `GET /tasks` nhận tham số `sort` (`due_date`, `-due_date`, `title`, `-title`) để app xếp danh sách việc.

**Architecture:** Thêm `src/utils/sort.js` chứa `compareByDue` (hạn `null` luôn xếp sau) và `compareByTitle` (`localeCompare` với `vi`); `handleListTasks` kiểm tra giá trị `sort` theo danh sách đã chốt rồi mới xếp danh sách đã lọc trước khi trả.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

**Spec:** `docs/specs/sort-tasks.md`

## Global Constraints

- Tham số snake_case; giá trị `sort` sai hoặc rỗng trả 400 `INVALID_QUERY` qua `sendError`.
- Tệp mới trong `src/` viết thường nối gạch ngang; `src/routes/*.js` chỉ xuất hàm `handle...`.
- Việc có `due_date` là `null` xếp sau các việc có hạn ở cả hai chiều xếp theo hạn.
- Không sửa `data/`, test có sẵn; không cài gói npm; không commit, xong mỗi task dừng để Nam đọc diff.

---

### Task 1: Hàm so sánh theo hạn và theo tên

**Files:**
- Create: `src/utils/sort.js`

**Interfaces:**
- Produces: `compareByDue(a, b) -> number` (âm nếu `a` có hạn trước `b`; việc hạn `null` xếp sau, cả hai cùng `null` thì bằng 0) và `compareByTitle(a, b) -> number` (`a.title.localeCompare(b.title, 'vi')`).

- [ ] **Step 1: Viết `compareByDue` và `compareByTitle` trong `src/utils/sort.js`**

So hai chuỗi `due_date` dạng YYYY-MM-DD bằng `localeCompare`; xử lý `null` trước khi so chuỗi.

- [ ] **Step 2: Kiểm bằng lệnh trên đủ sáu việc, kể cả việc #4 chưa có hạn**

Run: `node -e "const { compareByDue } = require('./src/utils/sort'); console.log(require('./data/tasks.json').sort(compareByDue).map(x => x.id).join(','))"`
Expected: `1,2,5,3,6,4`

Run: `node -e "const { compareByTitle } = require('./src/utils/sort'); console.log(require('./data/tasks.json').sort(compareByTitle).map(x => x.id).join(','))"`
Expected: `2,1,4,3,5,6`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 2: Xếp theo hạn trong GET /tasks

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `compareByDue` (Task 1).
- Produces: `GET /tasks?sort=due_date` trả danh sách xếp hạn sớm trước; `GET /tasks?sort=-due_date` trả hạn muộn trước nhưng việc chưa có hạn vẫn xếp cuối.

- [ ] **Step 1: Trong `handleListTasks`, đọc `sort` bằng `query.get('sort')`; khi giá trị là `due_date` xếp bằng `compareByDue`, khi là `-due_date` xếp ngược thứ tự của `compareByDue` trên nhóm việc có hạn rồi đặt nhóm hạn `null` xuống cuối; để nguyên khối lọc `done` hiện tại chạy trước khi xếp**

- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node scripts/try-request.js GET "/tasks?sort=due_date"`
Expected: HTTP 200, các việc #1, #2, #5, #3, #6, #4 theo đúng thứ tự này.

Run: `node scripts/try-request.js GET "/tasks?sort=-due_date"`
Expected: HTTP 200, các việc #6, #3, #5, #2, #1, #4 theo đúng thứ tự này.

Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200, các việc #1, #2, #3, #4, #5, #6 theo đúng thứ tự này.

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 3: Xếp theo tên, chặn giá trị sort sai, giữ kết hợp với done

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `src/utils/sort.js`

**Interfaces:**
- Consumes: cách đọc `sort` và thứ tự sau lọc của `GET /tasks` (Task 2).
- Produces: `GET /tasks?sort=title` và `sort=-title` xếp theo tên A→Z và Z→A; giá trị `sort` ngoài bốn giá trị đã chốt hoặc rỗng trả 400 `INVALID_QUERY`; `sort` kết hợp được với `done`.

- [ ] **Step 1: Trong `handleListTasks`, thêm nhánh `title` xếp bằng `compareByTitle`, nhánh `-title` xếp ngược; trước khi xếp, đối chiếu giá trị `sort` với bốn giá trị đã chốt (`due_date`, `-due_date`, `title`, `-title`), ngoài danh sách này hoặc rỗng thì trả `sendError(res, 400, 'INVALID_QUERY', ...)` rồi dừng**

- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node scripts/try-request.js GET "/tasks?sort=title"`
Expected: HTTP 200, các việc #2, #1, #4, #3, #5, #6 theo đúng thứ tự này.

Run: `node scripts/try-request.js GET "/tasks?sort=-title"`
Expected: HTTP 200, các việc #6, #5, #3, #4, #1, #2 theo đúng thứ tự này.

Run: `node scripts/try-request.js GET "/tasks?sort=xyz"`
Expected: HTTP 400, `error.code` là `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?sort="`
Expected: HTTP 400, `error.code` là `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?sort=due_date&done=false"`
Expected: HTTP 200, các việc #2, #5, #3, #6, #4 theo đúng thứ tự này.

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 4: Ghi sort vào docs/api.md và chạy kiểm cuối

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: hành vi `sort` của `GET /tasks` (Task 3).
- Produces: dòng `GET /tasks` trong `docs/api.md` ghi đủ bốn giá trị `sort`, việc chưa có hạn xếp cuối khi xếp theo hạn, và lỗi 400 `INVALID_QUERY` cho giá trị `sort` sai hoặc rỗng.

- [ ] **Step 1: Cập nhật dòng `GET /tasks` trong `docs/api.md` theo đúng các giá trị và lỗi ở Outputs của task này, không đổi các dòng API khác**

- [ ] **Step 2: Kiểm bằng lệnh**

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

Run: `git status --short data/`
Expected: không in gì.

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)
