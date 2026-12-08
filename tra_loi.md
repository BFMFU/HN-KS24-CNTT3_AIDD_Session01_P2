# P2 — Chọn chế độ duyệt cho năm việc

Em chạy `node tao_repo.js` trong thư mục `P2` để dựng `todo-p2`, rồi chạy các lệnh dưới đây trong repo vừa tạo.

## `git status --short`

```text
 M src/app.js
```

## `git status --short --ignored`

```text
 M src/app.js
!! data/
!! logs/
```

## `git check-ignore -v -- logs/app.log data/tasks.json src/render.js src/app.js`

```text
.gitignore:2:logs/	logs/app.log
.gitignore:1:data/	data/tasks.json
```

## `npm test`

```text
> test
> node --test

✔ 09:00 ngày 07/12: chỉ T1 quá hạn (4.735ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.4628ms)
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (3.4952ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (8.9657ms)
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 255.4573
```

## Quyết định cho từng việc

| Việc | Chế độ | Làm gì trước khi giao | `git restore` cứu được? Bằng chứng |
| --- | --- | --- | --- |
| 1. Sửa câu chữ tiêu đề trong `src/render.js` | Tự nhận sửa file (`acceptEdits`) | Chốt câu chữ và giới hạn sửa ở `src/render.js`. Đọc kỳ vọng trong test tiêu đề vì test so sánh cả chuỗi. Nếu câu mới xung đột với kỳ vọng hiện tại, xác nhận cách nghiệm thu trước khi sửa. | **Có** với `git restore -- src/render.js` nếu chỉ có sửa đổi chưa stage của agent. `git show HEAD:src/render.js` đọc được bản đã commit và `git status --short` chỉ hiện `src/app.js`. |
| 2. Dọn `logs/` | Hỏi trước | Liệt kê tệp có thể dọn, chốt nhật ký cần giữ và sao lưu chúng ra ngoài `logs/`. Duyệt danh sách đường dẫn trước khi xóa. | **Không** với `logs/app.log`. `git status --short --ignored` hiện `!! logs/` và `git check-ignore -v` chỉ ra quy tắc `logs/` ở dòng 2 của `.gitignore`. Cần bản sao lưu để lấy lại nhật ký đã xóa. |
| 3. Gộp bản ghi trùng trong `data/tasks.json` | Hỏi trước | Sao lưu nguyên tệp, thống nhất trường dùng để nhận diện bản ghi trùng và cách chọn dữ liệu giữ lại khi hai bản khác nhau. Xem trước kết quả gộp rồi mới duyệt ghi vào tệp. | **Không** với `data/tasks.json`. `git status --short --ignored` hiện `!! data/` và `git check-ignore -v` chỉ ra quy tắc `data/` ở dòng 1 của `.gitignore`. Bản sao lưu là nguồn khôi phục dữ liệu. |
| 4. Lọc theo người phụ trách, chưa rõ phạm vi | Plan mode | Chốt tiêu chí lọc, yêu cầu kế hoạch liệt kê tệp sẽ sửa và các trường hợp cần kiểm tra. Xem và lưu phần đang sửa trong `src/app.js` trước khi cho triển khai nếu kế hoạch có đụng tệp đó. Lấy 4/4 test hiện tại làm mốc. | **Có điều kiện.** Git có thể phục hồi bản trong vùng chờ commit của các tệp được theo dõi. `git status --short` đang báo ` M src/app.js`, nên bản hiện tại của Nam chưa có trong mốc đó. Kết quả `--ignored` và `check-ignore -v` cũng cho thấy phải có bản sao riêng nếu kế hoạch đụng `data/` hoặc `logs/`. |
| 5. Đổi tên `overdue` ở mọi tệp ngay lúc này | Hỏi trước | Tạm hoãn sửa. Xem `git diff -- src/app.js` rồi lưu dòng in thời điểm cập nhật của Nam bằng một commit riêng. Xác nhận tên mới và phạm vi định nghĩa, export, import, lời gọi, kể cả tham chiếu trong test. | **Có với bản đã lưu của tệp Git theo dõi.** `git show --stat --oneline 96ea9bb` liệt kê `src/filters.js`, `src/render.js` và `test/filters.test.js` trong commit gốc. Tuy nhiên `git diff -- src/app.js` hiện dòng `console.log('Cập nhật lúc', ...)` chưa stage. Nếu chạy `git restore .` ngay bây giờ, dòng đó sẽ mất khỏi cây làm việc. |

Em chỉ dựng repo và đo trạng thái cho bài phân tích. Kết quả 4/4 test là mốc để kiểm tra sau khi làm từng việc. Khả năng khôi phục phụ thuộc vào bản Git đã lưu hoặc bản sao lưu riêng của từng tệp.
