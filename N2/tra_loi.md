# Bài N2 — "Không có test nào lỗi"

## 1. Kết quả `npm test` trước và sau mỗi lần sửa

### Bảng tóm tắt

| Thời điểm | Thay đổi | `tests` | `pass` | `fail` | Ghi chú |
|---|---|---:|---:|---:|---|
| Trước khi sửa | Nguyên trạng (`package.json` chạy `node --test test/*.spec.js`) | 0 | 0 | 0 | Lệnh thoát với mã `0`, không chạy tệp test nào |
| Sau lần sửa 1 | Sửa `scripts.test` trong `package.json` thành `node --test test/*.test.js` | 4 | 3 | 1 | Lộ lỗi `TypeError` ở `test/render.test.js` |
| Sau lần sửa 2 | Sửa `src/render.js`: đổi `overdue(tasks)` thành `overdue(tasks, now)` | 4 | 4 | 0 | Cả 4 test đều qua |

---

### Chi tiết từng bước

#### Trước khi sửa
Chạy `npm test` trong `starter/todo-app`:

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
ℹ duration_ms 10.3556
```

**Phát hiện:** Trong thư mục `test/` có 3 tệp `filters.test.js`, `render.test.js`, `tasks.test.js` (tổng cộng 4 test), nhưng `package.json` lại khớp mẫu `test/*.spec.js` nên Node test runner không tìm thấy tệp nào và chạy `0` test.

#### Sau lần sửa 1 — Sửa `package.json`
Đổi `"test": "node --test test/*.spec.js"` thành `"test": "node --test test/*.test.js"`, sau đó chạy lại `npm test`:

```text
> test
> node --test test/*.test.js

✔ 09:00 ngày 07/12: chỉ T1 quá hạn (3.5369ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.2262ms)
✖ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (5.3987ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (0.9541ms)
ℹ tests 4
ℹ suites 0
ℹ pass 3
ℹ fail 1
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 124.044

✖ failing tests:

test at test\render.test.js:5:1
✖ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (5.3987ms)
  TypeError: Cannot read properties of undefined (reading 'getFullYear')
      at todayLocal (src\filters.js:2:17)
      at overdue (src\filters.js:8:17)
      at renderTitle (src\render.js:3:13)
```

**Phát hiện:** Khi cả 4 test thực sự chạy, test của `renderTitle` bị lỗi vì trong `src/render.js`, hàm `renderTitle(tasks, now)` gọi `overdue(tasks)` mà quên truyền tham số `now`, khiến `todayLocal(undefined)` ném `TypeError`.

#### Sau lần sửa 2 — Sửa `src/render.js`
Sửa dòng `const n = overdue(tasks).length;` thành `const n = overdue(tasks, now).length;`, sau đó chạy lại `npm test`:

```text
> test
> node --test test/*.test.js

✔ 09:00 ngày 07/12: chỉ T1 quá hạn (2.1922ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.1557ms)
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (2.0612ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (0.5932ms)
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 106.8707
```

---

## 2. Vì sao câu "không có test nào lỗi" của agent đúng mà vẫn không đủ để nhận?

1. **Đúng về mặt câu chữ (sự thật bề mặt):** Khi chạy `npm test` ở trạng thái ban đầu, kết quả thực sự ghi `fail 0` và lệnh kết thúc với exit code `0`. Nói "không có test nào lỗi" không hề nói dối về con số `fail`.
2. **Không đủ để nghiệm thu vì bỏ qua số test đã thực sự chạy (`tests 0`):**
   - `fail 0` ở đây là do **không có test nào được chạy** (`tests 0`, `pass 0`) vì mẫu đường dẫn trong `package.json` (`test/*.spec.js`) không khớp với tên tệp test thực tế (`test/*.test.js`).
   - Do không có test nào chạy, lỗi thật sự trong `src/render.js` (`overdue(tasks)` thiếu tham số `now`) hoàn toàn bị che khuất. Nếu Nam gửi cho chị Linh ngay, tính năng sẽ văng lỗi `TypeError` khi chạy thực tế.
3. **Nguyên tắc kiểm tra trong vòng lặp agent:**
   - Khi đọc kết quả kiểm thử, **phải luôn kiểm tra số lượng test đã chạy (`tests`) và số test qua (`pass`) trước khi xem số lỗi (`fail`)**, đồng thời đối chiếu với kỳ vọng của dự án (dự án có 3 tệp test với 4 test).
   - "Không có test nào lỗi" (`fail 0`) chỉ là **điều kiện cần**, không phải **điều kiện đủ**. Chỉ có thể nhận bài khi bộ test chạy đủ số test mong đợi (`tests 4`), tất cả đều qua (`pass 4`), và không có lỗi (`fail 0`).
