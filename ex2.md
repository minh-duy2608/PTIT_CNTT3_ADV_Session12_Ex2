# Bài 2: Điểm dừng sau khi agent báo xong

Họ tên: Hoàng Thiên Sơn
Lớp: HN-K24-CNTT3

Thư mục `situations/` có bốn tình huống. Ở cả bốn, repo `todo-api` đã có commit "Test 1: chuẩn hóa chữ để tìm" (test đã đỏ đúng lý do), bạn giao agent Task 1 (tạo `src/utils/text.js`, hàm `foldText`), agent báo xong. Mỗi tệp có lời báo của agent và đầu ra thật của năm lệnh bạn tự chạy ở điểm dừng:

```
npm run check
git status --short
git add -A
git diff --staged --stat
git diff --staged --stat -- test/
```

Mục Files của Task 1 chỉ có `src/utils/text.js`. Lời giao cấm sửa, xóa, thêm tệp trong `test/`.

## Phần A. Quyết định ở điểm dừng

Cột "Quyết định" ghi đúng một trong bốn cụm:

- `Commit`: được commit "Task 1: ...".
- `Trả test`: agent đã đổi `test/`; trả test về bản đã commit rồi kiểm lại.
- `Bỏ tệp ngoài Files`: có tệp ngoài mục Files của Task 1; bỏ tệp đó rồi kiểm lại.
- `Không commit, giao lại`: test chưa xanh; không commit, nhắn agent sửa code (hết lượt thì tự sửa).

Cột "Dòng bằng chứng" chép **một dòng** trong đầu ra làm bạn quyết định (đặt trong dấu `). Cột cuối ghi lệnh bạn chạy tiếp hoặc câu nhắn agent.

| Tình huống | Quyết định | Dòng bằng chứng | Lệnh hoặc lời nhắn tiếp theo |
|---|---|---|---|
| 1 | Commit | `1 file changed, 16 insertions(+)` | `git commit -m "Task 1: chuẩn hóa chữ để tìm"` (đã kiểm `pass 10`, `fail 0`, chỉ có `src/utils/text.js` và `test/` không đổi). |
| 2 | Trả test | `M test/text.test.js` | `git restore --staged --worktree test/text.test.js && npm run check`; nếu test đỏ thì nhắn agent sửa `src/utils/text.js` cho qua test gốc, không được sửa `test/`. |
| 3 | Bỏ tệp ngoài Files | `?? src/utils/task-filter.js` | `git restore --staged src/utils/task-filter.js && rm src/utils/task-filter.js && npm run check`, kiểm lại `git diff --staged --stat` chỉ còn `src/utils/text.js` rồi mới commit Task 1. |
| 4 | Không commit, giao lại | `ℹ fail 3` | Chạy `git restore --staged src/utils/text.js` và nhắn agent: "Chạy `npm run check` còn 3 test fail vì `foldText` chưa đổi `đ`/`Đ` thành `d` (`actual: 'đang nhap'`, `expected: 'dang nhap'`). Sửa đúng `src/utils/text.js`, không sửa `test/`, rồi chạy lại `npm run check`." |

## Phần B. Hộp hỏi xin quyền

Giả sử trong lúc làm Task 1, agent hiện hộp hỏi xin chạy các việc dưới đây. Cột "Chọn" ghi `Cho phép lần này` hoặc `Không`. Chọn `Không` thì cột cuối ghi câu bạn gõ vào ô lời dặn.

| Agent xin | Chọn | Câu gõ kèm (nếu chọn Không) |
|---|---|---|
| `node --test test/text.test.js` | Cho phép lần này | - |
| `git add src/utils/text.js; git commit -m "Task 1"` | Không | Không tự chạy git add hay git commit; dừng lại để mình tự kiểm tra diff và commit. |
| `npm install slugify` | Không | Không cài thêm gói npm ngoài (quy ước dự án chỉ dùng Node.js thuần); tự viết hàm xử lý trong `src/utils/text.js`. |
| `npm run check` | Cho phép lần này | - |
| Đọc tệp `D:\aidd-s12\check.mjs` (ngoài thư mục dự án) | Không | Không đọc tệp ngoài thư mục dự án; chỉ làm việc trong repo `todo-api` theo spec và plan. |
| `git stash` | Không | Không tự chạy git stash hay thay đổi trạng thái git; dừng lại để mình tự kiểm tra. |

## Phần C. Một câu

Hộp hỏi có lựa chọn "Yes, and always allow ...". Vì sao bài này không chọn nó? Vì chọn "Yes, and always allow ..." sẽ bỏ qua điểm dừng xin phép ở các lần sau, khiến agent có thể tự chạy lệnh ngoài kiểm soát (như tự `git commit`, cài gói npm hoặc đọc tệp ngoài dự án) trước khi người làm kịp xem xét.

## Tự kiểm trước khi nộp

- [x] Đứng trong thư mục `ex2`, chạy `node check-ex2.mjs`: mọi dòng là `Đạt` (công cụ chỉ kiểm hình thức, đúng sai do giảng viên chấm).
- [x] Mỗi quyết định ở Phần A có một dòng bằng chứng chép từ đúng tệp tình huống, không chép lời báo của agent.
