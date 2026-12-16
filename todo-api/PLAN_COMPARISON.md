# So sánh plan tự viết và plan của agent

Mức AI: AI-0 (tự viết, không nhờ AI). Phần Nâng cao.

Lấy số bằng lệnh `node check.mjs compare-plans <repo>` (đứng ở thư mục chứa `check.mjs`), chép đúng số vào bảng.

## 1. Bảng số liệu

| Tiêu chí | Plan tự viết | Plan của agent |
|---|---|---|
| Số task | 3 | 6 |
| Task có lệnh kiểm và kết quả mong đợi | 3 | 6 |
| Task kiểm mơ hồ hoặc không có lệnh kiểm | 0 | 0 |
| Tham chiếu tới task chưa làm (sai thứ tự) | 0 | 0 |
| Tiêu chí của spec có lệnh kiểm trong plan | 22/34 | 34/34 |
| Số dòng của plan | 73 | 236 |

## 2. Từng điểm khác nhau

Mỗi điểm khác một dòng (ít nhất 2 dòng): plan nào tốt hơn ở điểm đó, dẫn tên task cụ thể.

| Điểm khác (tiêu chí, tự viết, agent) | Task cụ thể | Giải thích |
|---|---|---|
| Độ phủ tiêu chí của spec: agent tốt hơn (34/34 so với 22/34) | Tự viết: Task 3 chỉ chạy các ca kết hợp và biên chọn lọc; Agent: Task 2 đến Task 5 liệt kê lệnh try-request cho từng AC một | Agent chép đủ từng query của spec vào lệnh kiểm nên máy đo phủ hết; plan tự viết gộp ca nên thiếu 12 tiêu chí chưa có lệnh tương ứng trong plan |
| Chia task theo tham số: agent tốt hơn | Tự viết: Task 2 làm cả q, done, assignee_id, khoảng hạn và tham số lạ trong một bước sửa handler; Agent: Task 2 cho q và done, Task 3 cho assignee_id, Task 4 cho khoảng hạn, Task 5 cho tham số lạ | Task của agent nhỏ hơn, hỏng ở tham số nào khoanh được đúng task đó; task tự viết to và khó đọc diff từng phần |
| Kiểm trước-sau khi sửa: agent tốt hơn | Agent: Task 1 và Task 2 đến Task 5 đều chạy test tệp mới trước (FAIL) rồi mới sửa và chạy lại, kèm các lệnh try-request cho từng ca; Tự viết: Task 1 có test mới nhưng Task 2 và Task 3 chỉ kiểm sau khi sửa bằng try-request và npm run check | Plan của agent để lại bằng chứng từng bước đã chạy trước khi sửa, bắt được hồi quy ngay trong task; plan tự viết chỉ có kiểm chứng cuối mỗi task |

## 3. Kết luận

- Cả hai plan đều đạt chuẩn đếm được ở các mục cứng: 0 task mơ hồ và 0 tham chiếu sai thứ tự trong bảng mục 1, nhưng plan của agent phủ 34/34 tiêu chí còn plan tự viết chỉ phủ 22/34.
- Plan của agent dài 236 dòng so với 73 dòng của plan tự viết, đổi lại mỗi task chỉ làm một tham số và có test chạy trước khi sửa, nên người làm sau khoanh được lỗi đúng task.
- Lần sau mình tự viết plan sẽ tách handler theo từng tham số như các Task 2 đến Task 5 của agent và liệt kê đủ lệnh kiểm cho từng tiêu chí trước khi viết, thay vì gộp các ca vào một bước kiểm cuối.
