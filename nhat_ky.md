# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `abfef43` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ thêm thân hàm `filterByStatus` trong `src/filters.js` (+8/-1 dòng), không đụng hàm cũ hay tệp khác; cả 3 test phần A và 4 test cũ đều qua; thử thêm `node -e` với `' Done '` ra `T3`, `undefined`/`null`/`123` trả mảng mới đủ 6 việc, dữ liệu bẩn (`done: 'false'`, `done: 1`, thiếu `done`) được tính là chưa xong. |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1

Chỉ sửa hàm `filterByStatus(tasks, status)` trong tệp `src/filters.js`, không sửa các hàm khác hay tệp khác, không cài thêm gói ngoài.
- Quy ước chung: một việc đã xong khi và chỉ khi `done === true`; mọi giá trị khác (`false`, không có trường `done`, chuỗi `'false'`, số `1`) là chưa xong. Không làm thay đổi danh sách hay các việc truyền vào.
- Chuẩn hóa `status` bằng cách bỏ khoảng trắng hai đầu và không phân biệt hoa thường (`' Done '` hiểu như `'done'`).
- `'done'` trả các việc đã xong, `'active'` trả các việc chưa xong, `'all'` hoặc bất kỳ giá trị nào khác (kể cả không truyền, `null`, số) trả mọi việc và không báo lỗi.
- Luôn trả về một mảng mới và giữ nguyên thứ tự ban đầu.
