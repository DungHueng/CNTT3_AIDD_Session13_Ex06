# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đề bài "TASK: REFACTOR DUPLICATED REQUEST BODY READING – EX06", nguyên văn ở [Phụ lục](#phụ-lục-nguyên-văn-lời-giao) | Hàm `readRawBody` trong `server/index.js`, thay 3 đoạn đọc body bị lặp; `before.txt`, `after.txt`, `answers.md`, `ai-log.md` và 5 ảnh trong `evidence/`. | *(Bạn tự điền. Gợi ý: chạy `npm test`, chạy `git diff --no-index before.txt after.txt`, đọc `git show` của commit refactor.)* |

### Các bước agent đã thực hiện

1. Khảo sát `package.json`, `server/index.js`, `scripts/capture-responses.js`; xác định 3 chỗ lặp và cách từng API xử lý body rỗng.
2. Tạo repo Git và commit mốc `chore: starting point`, vì thư mục chưa có Git.
3. Trước khi sửa: `npm test` được 27 PASS / 0 FAIL, tạo `before.txt` với 15 response.
4. Tách hàm `readRawBody`, giữ nguyên phần parse và giá trị mặc định ở từng API.
5. Sau khi sửa: `npm test` được 27 PASS / 0 FAIL, tạo `after.txt` với 15 response.
6. Đối chiếu: `git diff --no-index before.txt after.txt` trả exit code 0, hai file cùng SHA-256.

### File đã thay đổi

- Sửa: `server/index.js`.
- Thêm: `before.txt`, `after.txt`, `answers.md`, `ai-log.md`, `evidence/`.
- Không sửa file test nào.

## 2. Một chỗ agent làm lệch hoặc làm thiếu

Không thấy chỗ lệch về hành vi. Đã kiểm:

- `git diff` của `server/index.js` chỉ có hàm mới và 3 chỗ gọi hàm.
- 27 test và 15 response trước/sau giống nhau ngay lần chạy đầu, không phải sửa lại.
- Script mẫu không thử body chỉ có khoảng trắng hoặc `scope: "following"`. Agent gửi thêm 63 request vào code cũ và code mới, kết quả giống nhau.

Vấn đề phát sinh: thư mục chưa phải repo Git nên chưa commit được như đề yêu cầu. Đã xử lý bằng `git init` và commit mốc trước khi chạy baseline.

## Phụ lục: nguyên văn lời giao

````text
# TASK: REFACTOR DUPLICATED REQUEST BODY READING – EX06

## 1. Vai trò

Bạn là Senior Backend Developer chuyên Node.js, có kinh nghiệm refactoring, bảo toàn hành vi hệ thống và kiểm thử hồi quy.

Làm việc trực tiếp trên dự án `ex06/app`.

Mục tiêu: Tách phần đọc dữ liệu request body đang bị lặp ở 3 vị trí trong `server/index.js` thành một hàm dùng chung, nhưng phải đảm bảo toàn bộ hành vi trước và sau refactor giống hệt nhau.

### Nguyên tắc bắt buộc

- Đây là bài refactoring, không phải bài sửa lỗi.
- Không thay đổi logic nghiệp vụ.
- Không thay đổi response của API.
- Không sửa bất kỳ file test nào.
- Không thêm tính năng mới.
- Không tiện tay sửa những lỗi khác.
- Không xóa hoặc làm mất các chức năng hiện tại.
- Phải có bằng chứng trước và sau refactor.
- Chỉ commit khi đã xác nhận kết quả giống nhau.

---

## 2. Giai đoạn 1 – Khảo sát dự án

Trước khi chỉnh sửa:

1. Kiểm tra cấu trúc thư mục `ex06/app`.
2. Đọc `package.json` để xác định các lệnh test.
3. Đọc toàn bộ `server/index.js`.
4. Xác định chính xác 3 vị trí đang đọc dữ liệu request body.
5. Phân tích cách xử lý dữ liệu trống tại từng API:
   - API đặt lịch.
   - API hủy lịch.
   - API đổi giờ.
6. Ghi nhận sự khác nhau giữa 3 cách xử lý.

Đặc biệt chú ý:
- API nào chấp nhận body rỗng?
- API nào trả lỗi khi body rỗng?
- API nào sử dụng giá trị mặc định?
- API nào có cách xử lý riêng đối với dữ liệu thiếu hoặc không hợp lệ?

Không được tự ý thống nhất hành vi của 3 API.

---

## 3. Giai đoạn 2 – Chụp trạng thái BEFORE

Trước khi sửa code, thực hiện chính xác hai lệnh sau:

```powershell
npm test
```

Sau khi xác nhận kết quả test, chạy:

```powershell
node scripts/capture-responses.js before.txt
```

Yêu cầu:

1. Ghi nhận đầy đủ kết quả `npm test`.
2. Xác nhận file `before.txt` đã được tạo.
3. Kiểm tra nội dung file `before.txt`.
4. Không chỉnh sửa nội dung file này sau khi tạo.
5. Không chạy lại lệnh capture với tên `before.txt` sau khi bắt đầu refactor.

Nếu test hoặc script capture gặp lỗi, phải dừng và báo cáo nguyên nhân, không được tự ý sửa lỗi ngoài phạm vi bài tập.

---

## 4. Giai đoạn 3 – Refactor code

Sau khi hoàn thành baseline:

Tiến hành refactor `server/index.js`.

### Yêu cầu thực hiện

1. Tách phần đọc dữ liệu request body thành một hàm dùng chung.
2. Thay thế 3 đoạn code đọc dữ liệu lặp lại bằng cách gọi hàm dùng chung.
3. Giữ nguyên cách xử lý dữ liệu trống của từng API.
4. Giữ nguyên các giá trị mặc định hiện tại.
5. Giữ nguyên điều kiện kiểm tra dữ liệu.
6. Giữ nguyên HTTP status.
7. Giữ nguyên response body.
8. Giữ nguyên thứ tự và nội dung xử lý nghiệp vụ.

### Giới hạn

- Không sửa file test.
- Không thêm test.
- Không thay đổi API endpoint.
- Không đổi tên trường dữ liệu request hoặc response.
- Không thay đổi cấu trúc dữ liệu trả về.
- Không thêm middleware hoặc thư viện nếu không thực sự cần thiết.
- Không refactor các phần code khác ngoài phạm vi đọc request body.

### Tiêu chí code

Hàm dùng chung cần:
- Có tên rõ ràng, thể hiện đúng trách nhiệm.
- Dễ đọc và dễ bảo trì.
- Có thể tái sử dụng cho các API hiện tại và API mới.
- Không làm mất sự khác biệt trong cách xử lý body của từng API.

---

## 5. Giai đoạn 4 – Kiểm thử AFTER

Sau khi refactor hoàn tất, chạy lại:

```powershell
npm test
```

Tiếp theo chạy:

```powershell
node scripts/capture-responses.js after.txt
```

Sau đó thực hiện đối chiếu:

```powershell
git diff --no-index before.txt after.txt
```

### Cách đánh giá kết quả

- Exit code `0`: Hai file giống nhau.
- Exit code `1`: Hai file có sự khác biệt.
- Exit code khác: Kiểm tra lỗi thực thi lệnh.

**Yêu cầu bắt buộc:** Nếu hai file khác nhau, phải:

1. Đọc phần khác biệt.
2. Xác định nguyên nhân do refactor.
3. Kiểm tra lại cách xử lý dữ liệu trống của từng API.
4. Điều chỉnh code để khôi phục hành vi ban đầu.
5. Chạy lại `npm test`.
6. Tạo lại `after.txt`.
7. Tiếp tục đối chiếu cho đến khi hai file giống nhau.

Không được sửa `before.txt` để khiến kết quả đối chiếu giống nhau.

---

## 6. Giai đoạn 5 – Hoàn thiện tài liệu bài tập

### A. File answers.md

Tạo hoặc cập nhật:

`answers.md`

Ghi đầy đủ:

**1. Ba vị trí code bị lặp**
- Vị trí thứ nhất.
- Vị trí thứ hai.
- Vị trí thứ ba.

**2. Sự khác nhau trước refactor**

Giải thích cách từng API xử lý dữ liệu trống.

**3. Giải pháp refactor**
- Tên hàm dùng chung.
- Hàm được đặt ở đâu.
- Ba API sử dụng hàm như thế nào.
- Cách bảo toàn hành vi riêng của từng API.

**4. Bằng chứng kiểm thử**

| Nội dung | Trước refactor | Sau refactor |
|---|---|---|
| npm test | Kết quả thực tế | Kết quả thực tế |
| Capture responses | before.txt | after.txt |
| So sánh response | Chưa thực hiện | Kết quả thực tế |

**5. Kết luận**

Xác nhận refactor đã hoàn thành mà không thay đổi hành vi hệ thống.

### B. File ai-log.md

Sử dụng đúng file mẫu:

`templates/ai-log.md`

Thực hiện:
1. Sao chép nội dung mẫu.
2. Tạo file `ai-log.md` theo đúng định dạng mẫu.
3. Điền đầy đủ quá trình làm việc với AI.

Ghi nhận:
- Prompt đã giao cho Agent.
- Các bước Agent đã thực hiện.
- Những file đã thay đổi.
- Kết quả kiểm thử trước và sau.
- Kết quả đối chiếu before/after.
- Những vấn đề phát sinh và cách xử lý (nếu có).

Không tự bịa nội dung hoặc kết quả.

### C. Thư mục evidence/

Tạo hoặc cập nhật thư mục:

`evidence/`

Lưu bằng chứng thực tế gồm:

1. Kết quả chạy `npm test` trước refactor.
2. Kết quả tạo `before.txt`.
3. Kết quả chạy `npm test` sau refactor.
4. Kết quả tạo `after.txt`.
5. Kết quả chạy `git diff --no-index before.txt after.txt`.
6. Bằng chứng xác nhận hai file giống nhau.

Có thể sử dụng ảnh chụp terminal hoặc file văn bản lưu nguyên kết quả lệnh.

Không tạo bằng chứng giả.

---

## 7. Giai đoạn 6 – Kiểm tra Git và commit

Trước khi commit, chạy:

```powershell
git status
git diff
```

Kiểm tra:
- Không có file test bị chỉnh sửa.
- Không có thay đổi ngoài phạm vi bài tập.
- Không có thay đổi nghiệp vụ.
- `before.txt` và `after.txt` giống nhau.
- Tài liệu và evidence đã hoàn thiện.

Sau khi tất cả điều kiện đạt yêu cầu, tạo một commit riêng:

```powershell
git add server/index.js answers.md ai-log.md evidence/ before.txt after.txt
git commit -m "refactor: extract shared request body reader"
```

Nếu có file nào không tồn tại hoặc không thuộc phạm vi thay đổi, điều chỉnh danh sách staging cho phù hợp.

Không push lên remote.

---

## 8. Báo cáo hoàn thành

Sau khi hoàn tất, trả về báo cáo gồm:

### A. Code
- Đã tìm thấy 3 đoạn code lặp ở đâu?
- Đã tách thành hàm dùng chung nào?
- Những file nào đã thay đổi?

### B. Kiểm thử
- Kết quả `npm test` trước refactor.
- Kết quả `npm test` sau refactor.
- Hai file before/after có giống nhau không?
- Có thay đổi hành vi nào không?

### C. Tài liệu
- Đã tạo `answers.md` chưa?
- Đã hoàn thiện `ai-log.md` chưa?
- Đã lưu đầy đủ evidence chưa?

### D. Git
- Commit hash.
- Commit message.
- Trạng thái Git sau commit.

### E. Kết luận
Đánh giá rõ ràng bài tập đã đạt hay chưa đạt từng tiêu chí.

**THỨ TỰ BẮT BUỘC:**

Khảo sát → Test BEFORE → Capture BEFORE → Refactor → Test AFTER → Capture AFTER → Diff → Sửa nếu khác biệt → Hoàn thiện tài liệu → Evidence → Git commit.

Không được bỏ qua bất kỳ giai đoạn nào. Chỉ báo cáo hoàn thành khi đã có bằng chứng thực tế.
````
