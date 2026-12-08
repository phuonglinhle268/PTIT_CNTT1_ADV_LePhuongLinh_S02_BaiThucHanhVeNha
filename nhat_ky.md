# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `abfef43` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ thêm thân hàm `filterByStatus` trong `src/filters.js` (+8/-1 dòng), không đụng hàm cũ hay tệp khác; cả 3 test phần A và 4 test cũ đều qua; thử thêm `node -e` với `' Done '` ra `T3`, `undefined`/`null`/`123` trả mảng mới đủ 6 việc, dữ liệu bẩn (`done: 'false'`, `done: 1`, thiếu `done`) được tính là chưa xong. |
| 2 | B | `ae24585` | Hỏi trước (Manual) | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | Diff chỉ sửa `countOverdueByAssignee` trong `src/report.js` (+22/-1 dòng), dùng ngày theo giờ máy (`getFullYear`/`getMonth`/`getDate`) nên đúng ở mọi múi giờ; 2 test phần B, 3 test phần A và 4 test cũ qua; thử thêm `node -e` lúc `00:30` ngày 08/12 ra `{ Nam: 2, Linh: 1, 'Chưa giao': 1 }`, tên thừa khoảng trắng và `done: 'false'` được xử lý đúng, `now` không hợp lệ ném đúng lỗi `Thời điểm không hợp lệ`. |
| 3 | C | `2446466` | Hỏi trước (Manual) | `src/tasks.js` | tests 14, pass 12, fail 2 | Giữ | Diff chỉ thêm thân hàm `renameTask` trong `src/tasks.js` (+11/-1 dòng), giữ nguyên `tasks` và `markDone`; 3 test phần C cùng toàn bộ test trước đó đều qua; thử thêm `node -e` với `'   '`, `null`, `123`, chuỗi 61 ký tự, chuỗi 60 ký tự có khoảng trắng hai đầu và mã `'T99'` đều ném đúng lỗi hoặc trả danh sách mới mà không đổi danh sách gốc. |
| - | D | `28f111b` | Không dùng agent | `src/tabs.js` | tests 14, pass 14, fail 0 | Giữ | Tự viết `renderTabs` trong `src/tabs.js` (+19/-1 dòng), không dùng agent; toàn bộ 14/14 test đều qua; thử thêm `node -e` với `'ACTIVE'`, `'  Done  '`, `undefined`/`null`/`123`, dữ liệu bẩn (`done: 'false'`, `done: 1`, thiếu `done`) và mảng rỗng `[]` đều ra đúng định dạng ngăn cách ` · `. |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1

Chỉ sửa hàm `filterByStatus(tasks, status)` trong tệp `src/filters.js`, không sửa các hàm khác hay tệp khác, không cài thêm gói ngoài.
- Quy ước chung: một việc đã xong khi và chỉ khi `done === true`; mọi giá trị khác (`false`, không có trường `done`, chuỗi `'false'`, số `1`) là chưa xong. Không làm thay đổi danh sách hay các việc truyền vào.
- Chuẩn hóa `status` bằng cách bỏ khoảng trắng hai đầu và không phân biệt hoa thường (`' Done '` hiểu như `'done'`).
- `'done'` trả các việc đã xong, `'active'` trả các việc chưa xong, `'all'` hoặc bất kỳ giá trị nào khác (kể cả không truyền, `null`, số) trả mọi việc và không báo lỗi.
- Luôn trả về một mảng mới và giữ nguyên thứ tự ban đầu.

### Lượt 2

Chỉ sửa hàm `countOverdueByAssignee(tasks, now)` trong tệp `src/report.js`, không sửa tệp khác, không dùng thư viện ngoài.
- Quy ước chung: việc đã xong khi và chỉ khi `done === true`; mọi giá trị khác (`false`, thiếu `done`, `'false'`, `1`) là chưa xong. Không làm thay đổi danh sách hay việc truyền vào.
- Nếu `now` không phải đối tượng `Date` hợp lệ (kể cả `Invalid Date`, `null`, chuỗi, số, `undefined`) thì ném `Error('Thời điểm không hợp lệ')`.
- So sánh `due` (dạng `YYYY-MM-DD`) với ngày của `now` theo giờ máy (không dùng `toISOString` để tránh lệch múi giờ). Hạn đúng ngày hôm nay chưa quá hạn; `due` trống (`null`, chuỗi rỗng, không có trường `due`) không tính.
- Tên người phụ trách bỏ khoảng trắng hai đầu; nếu trống hoặc không có (`null`, chuỗi rỗng, toàn khoảng trắng, thiếu trường `assignee`) thì ghi là `'Chưa giao'`.
- Trả về đối tượng `{ [tenNguoi]: soViecQuaHan }`, chỉ gồm người có ít nhất 1 việc quá hạn; không ai thì trả `{}`.

### Lượt 3

Chỉ sửa hàm `renameTask(list, id, newTitle)` trong tệp `src/tasks.js`, giữ nguyên mảng `tasks`, hàm `markDone` và không sửa tệp khác.
- Không được làm thay đổi `list` hay bất kỳ đối tượng việc nào trong `list`.
- Nếu `newTitle` không phải chuỗi hoặc rỗng sau khi bỏ khoảng trắng hai đầu thì ném `Error('Tiêu đề phải là chuỗi khác rỗng')`.
- Nếu tiêu đề sau khi bỏ khoảng trắng hai đầu dài hơn 60 ký tự thì ném `Error('Tiêu đề tối đa 60 ký tự')`.
- Nếu không tìm thấy việc có mã `id` trong `list` thì ném `Error('Không có việc ' + id)` (ví dụ `Không có việc T9`).
- Khi hợp lệ, trả về mảng mới trong đó việc có mã `id` mang `title` đã bỏ khoảng trắng hai đầu, các trường khác của việc đó và các việc khác giữ nguyên.
