# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | 7ee8f0b | Auto | src/filters.js | tests 14, pass 7, fail 7 | Giữ | Diff chỉ thêm thân hàm filterByStatus ở src/filters.js; 3 test phần A và 4 test cũ qua; thử ' Done ' ra T3, không truyền/null/số trả mảng mới 6 việc, done='false'/1/thiếu coi là chưa xong |
| 2 | B | 69d785b | Auto | src/report.js | tests 14, pass 9, fail 5 | Giữ | Diff chỉ thêm thân hàm countOverdueByAssignee ở src/report.js; 2 test phần B, 3 test phần A và 4 test cũ qua; thử thêm new Date(2026,11,8,0,30) ở TZ=UTC và America/New_York đều đúng, dữ liệu xấu và now không hợp lệ đều xử lý đúng |
| 3 | C | 25af8c7 | Auto | src/tasks.js | tests 14, pass 12, fail 2 | Giữ | Diff chỉ thêm thân hàm renameTask ở src/tasks.js; 3 test phần C và toàn bộ phần A, B, test cũ qua (chỉ còn 2 test phần D); thử thêm khoảng trắng/null/số, 60 và 61 ký tự, mã T99 và danh sách gốc không đổi đều đúng |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1
Phần A: Chỉ sửa `src/filters.js`, hoàn thiện hàm `filterByStatus(tasks, status)` trả mảng mới giữ nguyên thứ tự: `'all'` lấy mọi việc, `'active'` lấy việc chưa xong (`done !== true`), `'done'` lấy việc đã xong (`done === true`). `status` bỏ khoảng trắng hai đầu, không phân biệt hoa thường; giá trị khác (kể cả không truyền, `null`, số) thì lấy mọi việc, không báo lỗi. Không sửa `tasks` truyền vào và không đụng các tệp khác.

### Lượt 2
Phần B: Chỉ sửa `src/report.js`, hoàn thiện hàm `countOverdueByAssignee(tasks, now)` trả đối tượng đếm số việc quá hạn (`done !== true`, `due` dạng `YYYY-MM-DD` trước ngày của `now` theo giờ máy; hạn trống/null/không có không tính) theo người phụ trách (bỏ khoảng trắng hai đầu; trống/null/không có ghi `'Chưa giao'`), không có việc quá hạn trả `{}`. Dùng đúng `now` ở mọi múi giờ; nếu `now` không phải ngày giờ hợp lệ thì ném `Error('Thời điểm không hợp lệ')`. Không sửa `tasks` và không đụng các tệp khác.

### Lượt 3
Phần C: Chỉ sửa `src/tasks.js`, hoàn thiện hàm `renameTask(list, id, newTitle)` trả danh sách mới với việc có mã `id` mang tiêu đề đã bỏ khoảng trắng hai đầu và giữ nguyên các trường/việc khác. Nếu `newTitle` không phải chuỗi hoặc rỗng sau khi trim thì ném `Error('Tiêu đề phải là chuỗi khác rỗng')`; dài hơn 60 ký tự sau khi trim thì ném `Error('Tiêu đề tối đa 60 ký tự')`; không tìm thấy `id` thì ném `Error('Không có việc ' + id)`. Không sửa `list` gốc và không đụng các tệp khác.
