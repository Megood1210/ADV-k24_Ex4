# Bài N2 – Quay vòng kiểm tra kết quả test

## 1. Kết quả trước khi sửa

Chạy `npm test` trong `starter/todo-app`.

```text
> node --test test/*.spec.js
# tests 0
# suites 0
# pass 0
# fail 0
```

Nhận xét: `fail 0` chỉ cho biết không có test nào báo lỗi. Tuy nhiên `tests 0` cho biết không có test nào được phát hiện và thực thi, nên chưa có bằng chứng ứng dụng hoạt động đúng.

Nguyên nhân: `package.json` chỉ định mẫu `test/*.spec.js`, trong khi ba tệp test thực tế đều có đuôi `.test.js`.

## 2. Sau lần sửa thứ nhất: sửa lệnh test

Đổi `scripts.test` trong `package.json` từ `node --test test/*.spec.js` thành `node --test test/*.test.js`. Không sửa, xóa hoặc thêm tệp test.

Chạy lại `npm test`:

```text
# tests 4
# pass 3
# fail 1
```

Kết quả này xác nhận cả bốn test đã được phát hiện. Một test còn lỗi tại `renderTitle`: hàm gọi `overdue(tasks)` mà không truyền thời điểm `now`, khiến `todayLocal` nhận `undefined`.

## 3. Sau lần sửa thứ hai: sửa src/render.js

Trong `renderTitle`, truyền tham số thời điểm vào hàm `overdue`:

```js
const n = overdue(tasks, now).length;
```

Chạy lại `npm test`:

```text
# tests 4
# pass 4
# fail 0
```

Cả bốn test đã chạy và đều qua.

## 4. Giải thích vì sao không thể chỉ nhìn số lỗi

Thông báo “không có test nào lỗi” là đúng theo nghĩa số test thất bại bằng 0. Nhưng trước lần sửa đầu tiên, số test được chạy cũng bằng 0. Khi không có test nào chạy, kết quả `fail 0` không chứng minh chức năng đã đúng. Cần kiểm tra số test đã chạy trước, sau đó mới xem số test qua và số test lỗi.

Vòng kiểm tra phù hợp là: chạy test → đọc `tests` → nếu test đã được phát hiện thì xem `pass` và `fail` → sửa lỗi → chạy lại test.

## 5. Phạm vi thay đổi

- `package.json`: sửa mẫu tệp test để npm phát hiện đúng ba tệp `*.test.js`.
- `src/render.js`: truyền `now` vào `overdue(tasks, now)`.
- Không sửa, xóa hoặc thêm tệp test.
- Trong `src/`, chỉ sửa `src/render.js`.
