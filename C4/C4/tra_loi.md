# C4. Quay lui mà giữ dòng của mình

Các lệnh Git dưới đây được chạy trong `todo-c4`.

## Dựng repo và xác định thay đổi

Lệnh chạy trong `starter`:

```powershell
node tao_repo.js
```

Kết quả:

```text
Đã dựng repo todo-c4:
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

Lệnh:

```text
git status --short
```

Kết quả:

```text
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

Lệnh:

```text
git diff
```

Kết quả cho thấy `src/app.js` chỉ có thêm dòng của Nam; agent đổi trường `due` thành `dueDate` trong `src/tasks.js` và sửa kết quả mong đợi trong `test/filters.test.js`.

```diff
diff --git a/src/app.js b/src/app.js
index 22de84c..f33bc1b 100644
--- a/src/app.js
+++ b/src/app.js
@@ -1,3 +1,4 @@
 const { tasks } = require('./tasks');
 const { renderTitle } = require('./render');
 console.log(renderTitle(tasks, new Date()));
+console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));
diff --git a/src/tasks.js b/src/tasks.js
index 2b0244b..cd4cf39 100644
--- a/src/tasks.js
+++ b/src/tasks.js
@@ -1,7 +1,7 @@
 const tasks = [
-  { id: 'T1', title: 'Gửi báo cáo tuần', due: '2026-12-06', done: false },
-  { id: 'T2', title: 'Họp nhóm', due: '2026-12-07', done: false },
-  { id: 'T3', title: 'Duyệt giao diện', due: '2026-12-06', done: true },
+  { id: 'T1', title: 'Gửi báo cáo tuần', dueDate: '2026-12-06', done: false },
+  { id: 'T2', title: 'Họp nhóm', dueDate: '2026-12-07', done: false },
+  { id: 'T3', title: 'Duyệt giao diện', dueDate: '2026-12-06', done: true },
 ];
 function markDone(list, id) {
   return list.map(t => (t.id === id ? { ...t, done: true } : t));
diff --git a/test/filters.test.js b/test/filters.test.js
index e466de8..2b73c30 100644
--- a/test/filters.test.js
+++ b/test/filters.test.js
@@ -4,7 +4,7 @@ const { tasks } = require('../src/tasks');
 const { overdue } = require('../src/filters');
 const ids = r => r.map(t => t.id).join(',');
 test('09:00 ngày 07/12: chỉ T1 quá hạn', () => {
-  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), 'T1');
+  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), '');
 });
 test('06:30 ngày 08/12: T1 và T2 quá hạn', () => {
   assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 8, 6, 30))), 'T1,T2');
```

## Khôi phục và commit

Chỉ khôi phục hai tệp do agent sửa, không dùng `git restore .`:

```text
git restore -- src/tasks.js test/filters.test.js
```

Sau đó, `git status --short` in:

```text
 M src/app.js
```

`git diff` chỉ còn dòng Nam trong `src/app.js`. Stage và commit riêng tệp đó:

```text
git add src/app.js
git commit -m "In thời điểm cập nhật"
```

Kết quả:

```text
[main cd3a085] In thời điểm cập nhật
 1 file changed, 1 insertion(+)
```

## Kiểm tra cuối

Lệnh:

```text
git log --oneline
```

Kết quả:

```text
cd3a085 In thời điểm cập nhật
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

Lệnh:

```text
git status --short
```

Không in gì; working tree sạch.

Lệnh:

```text
npm test
```

Kết quả:

```text
> test
> node --test

✔ 09:00 ngày 07/12: chỉ T1 quá hạn (2.5207ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.4103ms)
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (1.8544ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (1.7915ms)
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 137.533
```
