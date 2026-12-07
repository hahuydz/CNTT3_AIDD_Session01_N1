# Bài tập N2 — "Không có test nào lỗi"

## 1. Kết quả `npm test` thực tế trước và sau mỗi lần sửa

### 1.1. Trước khi sửa

Chạy `npm test` tại `starter/todo-app` (lúc này `package.json` cấu hình `"test": "node --test test/*.spec.js"`, trong khi 3 tệp kiểm thử thực tế là `test/filters.test.js`, `test/render.test.js`, `test/tasks.test.js`):

```text
> test
> node --test test/*.spec.js

ℹ tests 0
ℹ suites 0
ℹ pass 0
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 2.955958
```

- Tóm tắt: `# tests 0`, `# pass 0`, `# fail 0` (exit code 0).

### 1.2. Sau lần sửa 1 — sửa `package.json`

Đổi script `"test"` trong `starter/todo-app/package.json` từ `node --test test/*.spec.js` thành `node --test test/*.test.js` để `node --test` quét đúng 3 tệp kiểm thử. Chạy lại `npm test`:

```text
> test
> node --test test/*.test.js

✔ 09:00 ngày 07/12: chỉ T1 quá hạn (0.797916ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.057042ms)
✖ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (0.769667ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (0.5515ms)
ℹ tests 4
ℹ suites 0
ℹ pass 3
ℹ fail 1
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 33.704375

✖ failing tests:

test at test/render.test.js:5:1
✖ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (0.769667ms)
  TypeError: Cannot read properties of undefined (reading 'getFullYear')
      at todayLocal (/Users/hahuy/Downloads/N2/N2/starter/todo-app/src/filters.js:2:17)
      at overdue (/Users/hahuy/Downloads/N2/N2/starter/todo-app/src/filters.js:8:17)
      at renderTitle (/Users/hahuy/Downloads/N2/N2/starter/todo-app/src/render.js:3:13)
```

- Tóm tắt: `# tests 4`, `# pass 3`, `# fail 1` (exit code 1). Lỗi xảy ra vì `renderTitle(tasks, now)` trong `src/render.js` gọi `overdue(tasks)` mà quên truyền tham số `now`.

### 1.3. Sau lần sửa 2 — sửa `src/render.js`

Sửa dòng 3 trong `starter/todo-app/src/render.js` từ `const n = overdue(tasks).length;` thành `const n = overdue(tasks, now).length;`. Chạy lại `npm test`:

```text
> test
> node --test test/*.test.js

✔ 09:00 ngày 07/12: chỉ T1 quá hạn (1.066167ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.057167ms)
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (0.718791ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (0.274125ms)
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 33.64275
```

- Tóm tắt: `# tests 4`, `# pass 4`, `# fail 0` (exit code 0).

---

## 2. Vì sao câu báo cáo `"không có test nào lỗi"` (`# fail 0`) đúng sự thật nhưng vẫn không đủ điều kiện nghiệm thu?

- **Đúng sự thật về mặt hình thức:** Khi chạy `npm test` ban đầu, lệnh kết thúc với mã thoát `0` và in `# fail 0`, nghĩa là đúng là không có ca kiểm thử nào bị báo lỗi (`fail`).
- **Không đủ điều kiện nghiệm thu:** Mẫu glob `test/*.spec.js` trong `package.json` không khớp với bất kỳ tệp nào trong `test/` (vì các tệp test mang đuôi `*.test.js`), dẫn đến `# tests 0` — bộ chạy test đã **không tìm thấy và không thực thi bất kỳ ca kiểm thử nào**. Vì vậy `# fail 0` chỉ là kết quả rỗng ("0 lỗi trên 0 test được chạy"), hoàn toàn không kiểm chứng được hành vi của `renderTitle` hay các hàm khác (thực tế khi chạy đủ 4 test thì `render.test.js` ném `TypeError`). Để nghiệm thu, phải kiểm tra số test đã chạy (`# tests` phải khớp số test kỳ vọng là `4`) trước khi nhìn `# fail 0`.
