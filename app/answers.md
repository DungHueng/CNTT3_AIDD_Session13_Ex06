# Bài 06: Tách phần đọc request body bị lặp

## 1. Ba vị trí code bị lặp

Số dòng tính theo `server/index.js` trước refactor. Cả ba chỗ đều có cùng hai dòng:

```js
let raw = '';
for await (const chunk of request) raw += chunk;
```

| Vị trí | API | Dòng trước refactor | Dòng gọi hàm sau refactor |
|---|---|---|---|
| Thứ nhất | Đặt lịch: `POST /api/bookings` | 108–109 | 115 |
| Thứ hai | Hủy lịch: `PATCH` hoặc `POST /api/bookings/:id/cancel` | 202–203 | 208 |
| Thứ ba | Đổi giờ: `PATCH /api/bookings/:id/reschedule` | 252–253 | 257 |

## 2. Sự khác nhau trước refactor

Phần đọc giống nhau, nhưng phần hiểu dữ liệu thì khác:

| Body gửi lên | Đặt lịch | Hủy lịch | Đổi giờ |
|---|---|---|---|
| Rỗng | `400` "Dữ liệu không hợp lệ" | **Chấp nhận**, mặc định `scope = 'single'`, trả `200` | `400` "Giờ kết thúc phải sau giờ bắt đầu" |
| `null` | `400` "Thông tin chưa hợp lệ" | **Chấp nhận**, `scope = 'single'`, trả `200` | `400` "Giờ kết thúc phải sau giờ bắt đầu" |
| `{bad` | `400` "Dữ liệu không hợp lệ" | `400` "Dữ liệu không hợp lệ" | `400` "Dữ liệu không hợp lệ" |

Lý do:

- **Đặt lịch** gọi thẳng `JSON.parse(raw)`, nên chuỗi rỗng là lỗi JSON. `null` được đổi thành `{}`, rồi bị từ chối vì thiếu thông tin.
- **Hủy lịch** chỉ parse khi `raw.trim()` có nội dung. Chỉ `scope: "following"` mới đổi cách hủy, mọi giá trị khác đều là hủy một lịch.
- **Đổi giờ** đổi body rỗng và `null` thành `{}`, nên lỗi nằm ở bước kiểm tra giờ chứ không phải lỗi JSON.

## 3. Giải pháp refactor

- **Tên hàm:** `readRawBody(request)`.
- **Vị trí:** `server/index.js` dòng 41, cạnh hàm dùng chung `send`.

```js
// Returns the body as plain text; each API decides what an empty or invalid body means.
const readRawBody = async (request) => {
  let raw = '';
  for await (const chunk of request) raw += chunk;
  return raw;
};
```

- **Cách dùng:** cả ba API thay hai dòng lặp bằng `const raw = await readRawBody(request);`.
- **Cách giữ hành vi riêng:** hàm chỉ trả về chuỗi thô, không parse JSON, không đặt mặc định và không trả lỗi. Các đoạn `JSON.parse`, `raw.trim()`, `|| {}` và `scope = 'single'` vẫn nằm nguyên ở từng API. Nếu gộp cả phần parse thì phải chọn một cách hiểu body rỗng, và ít nhất một API sẽ đổi hành vi.

## 4. Bằng chứng kiểm thử

| Nội dung | Trước refactor | Sau refactor |
|---|---|---|
| `npm test` | 27 PASS / 0 FAIL ([ảnh](evidence/01-before-npm-test.png)) | 27 PASS / 0 FAIL ([ảnh](evidence/03-after-npm-test.png)) |
| Capture responses | `before.txt`, 15 response ([ảnh](evidence/02-before-capture.png)) | `after.txt`, 15 response ([ảnh](evidence/04-after-capture.png)) |
| So sánh response | Chưa thực hiện | Giống nhau: `git diff --no-index` trả exit code 0, hai file cùng SHA-256 ([ảnh](evidence/05-diff-before-after.png)) |

![So sánh before và after](evidence/05-diff-before-after.png)

Kiểm tra thêm ngoài script mẫu: gửi cùng 63 request vào code cũ và code mới, gồm body chỉ có khoảng trắng, `{}`, `[]`, số, chuỗi, `scope: "following"` và một body tiếng Việt khoảng 600 KB. Kết quả hai bên giống nhau. Phần này chạy bằng script tạm, không nằm trong bài nộp.

## 5. Kết luận

Refactor đã xong. Không thấy thay đổi hành vi nào trong 27 test, 15 response của script mẫu và 63 request kiểm tra thêm. File code duy nhất thay đổi là `server/index.js`; không sửa file test.
