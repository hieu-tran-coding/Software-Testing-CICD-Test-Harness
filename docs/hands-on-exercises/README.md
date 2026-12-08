# 🎯 Hướng Dẫn Thực Hành CI/CD & Automated Testing (5-Minute Hands-on Labs)

> **Môn học:** Kiểm thử phần mềm (Software Testing) – FIT@HCMUS  
> **Chủ đề:** Automated Test Harness tích hợp CI/CD Pipeline (GitHub Actions & Jenkins)  
> **Nhóm thực hiện:** Nhóm Seminar RealWorld Conduit  
> **Phụ trách bài tập:** Person C (Nguyễn Lê Hữu Điền - MSSV: 23120233)  
> **Repository thực hành (SUT):** [`thu2005/realworld`](https://github.com/thu2005/realworld)  

---

## 🚀 Giới thiệu Tổng quan (Quick Introduction)

Chào mừng các bạn đến với phần **Thực hành Tương tác Trực tiếp (Hands-on Mini-Labs)** của buổi Seminar!

Nhóm đã thiết kế **3 bài tập thực hành nhỏ gọn**, giúp bạn trải nghiệm trực tiếp quy trình kiểm thử tự động và chu trình CI/CD chuẩn công nghiệp trên nền tảng **GitHub Actions**:
- ⏱️ **Thời lượng:** Chỉ mất từ **1 – 3 phút** cho mỗi bài tập (toàn bộ quá trình từ lúc sửa code đến khi nhận kết quả kiểm thử trên CI chỉ gói gọn trong **dưới 5 phút**).
- 💻 **Không cần cài đặt (Zero-Setup):** Bạn **không cần** cài Node.js, SQLite hay Docker trên máy. Có thể thực hiện hoàn toàn 100% trên trình duyệt thông qua giao diện GitHub Web Editor (phím tắt `.`).
- 💡 **Gợi ý phân tầng (Progressive Hints):** Mỗi bài tập đều đi kèm 3 nấc gợi ý từ cơ bản đến nâng cao, đảm bảo ai cũng có thể tự tin hoàn thành.

---

## 📋 Danh mục Bài tập Thực hành

| Bài tập | Chủ đề kỹ thuật | Cấp độ | Thời lượng | Kỹ năng đạt được |
|:---:|---|:---:|:---:|---|
| [**Bài tập 1**](./exercise-1-jest-unit-test.md) | **Jest Unit Testing & Assertions** | Khởi động 🟢 | 1 – 2 phút | Viết test case đơn vị, sử dụng Jest matchers và bảo đảm Code Coverage $\ge 80\%$. |
| [**Bài tập 2**](./exercise-2-supertest-api.md) | **SuperTest API Integration Testing** | Nâng cao 🟡 | 2 – 3 phút | Gửi request HTTP thật, kiểm thử mã trạng thái `422 Unprocessable` và bắt lỗi JSON. |
| [**Bài tập 3**](./exercise-3-cicd-quality-gate.md) | **CI/CD Quality Gate & Fail-Fast** | Chuyên sâu 🔴 | 2 – 3 phút | Trải nghiệm cơ chế chặn lỗi tự động của CI/CD khi tụt độ bao phủ code và cách xử lý. |

> 🔑 **Cần trợ giúp hoặc bí ý tưởng?** Xem ngay [Bảng Gợi ý Phân tầng & Đáp án Mẫu](./solutions-and-hints.md).

---

## 🛠️ Quy trình 3 Bước Bắt đầu Nhanh (5-Minute Quickstart)

```
  [ Bước 1: Fork Repository ]
              │
              ▼
  [ Bước 2: Kích hoạt Actions & Sửa file trên Web ] (Phím tắt '.')
              │
              ▼
  [ Bước 3: Commit & Xem Pipeline Báo Xanh ] (Trong 90s)
```

### Bước 1: Fork Repository về tài khoản cá nhân
1. Truy cập vào repository SUT: [**https://github.com/thu2005/realworld**](https://github.com/thu2005/realworld).
2. Nhấn nút **Fork** ở góc trên cùng bên phải màn hình.
3. Giữ nguyên cấu hình mặc định (bỏ tích chọn *"Copy the next branch only"* nếu bạn muốn clone tất cả nhánh, hoặc chỉ cần fork nhánh `ci-github-actions` / `next`) và nhấn **Create fork**.

### Bước 2: Kích hoạt GitHub Actions trên Fork của bạn
Vì lý do bảo mật, GitHub mặc định vô hiệu hóa Workflows trên các repository được fork:
1. Chuyển sang tab **Actions** trên repository vừa fork của bạn.
2. Nhấn vào nút xanh lá: **"I understand my workflows, go ahead and enable them"**.

### Bước 3: Mở trình soạn thảo trực tuyến & Thực hành
1. Quay lại tab **Code**.
2. Nhấn phím `.` (dấu chấm) trên bàn phím để mở **GitHub Web Editor (VS Code in Browser)** ngay trên trình duyệt.
3. Thực hiện lần lượt cả 3 bài tập bên dưới:
   - [Đến Đề bài Bài tập 1 ➔](./exercise-1-jest-unit-test.md)
   - [Đến Đề bài Bài tập 2 ➔](./exercise-2-supertest-api.md)
   - [Đến Đề bài Bài tập 3 ➔](./exercise-3-cicd-quality-gate.md)
4. Sửa code $\rightarrow$ Nhấn tab **Source Control** (hoặc nhấn `Ctrl + Shift + G`) $\rightarrow$ Nhập commit message $\rightarrow$ Nhấn **Commit & Push**.
5. Vào lại tab **Actions** để xem pipeline tự động thực thi và chuyển sang màu xanh ✅!

---

## 📊 Cách Đọc Kết quả Kiểm thử & Báo cáo trên GitHub Actions

Sau khi pipeline thực thi xong (~90 giây cho các bước test), bạn có thể kiểm tra:
1. **GitHub Step Summary:** Kéo xuống cuối trang lượt chạy (Run Overview) để xem bảng thống kê độ bao phủ kiểm thử **Jest Unit Test & Coverage Summary** hiển thị trực tiếp.
2. **Báo cáo Artifacts:** Tải về các tệp báo cáo chuẩn hóa tại mục **Artifacts**:
   - `unit-test-report`: Tệp JUnit XML `jest-unit.xml` ghi nhận chi tiết 31 test cases.
   - `api-test-report`: Tệp JUnit XML `jest-api.xml` ghi nhận 15 test cases API.
   - `coverage-report`: Báo cáo độ bao phủ mã nguồn dạng HTML (mở file `index.html` trong trình duyệt).

---

## 📦 Quy định Đóng gói & Nộp bài Thực hành (Submission Guidelines)

Sau khi thực hiện lần lượt **cả 3 bài tập** trên repository fork cá nhân, các bạn sinh viên đóng gói toàn bộ minh chứng theo đúng quy chuẩn dưới đây để nộp bài:

### 1. Quy ước đặt tên file nén
- **Tên file bắt buộc:** `<MSSV>-CICD.zip` (hoặc `<MSSV>-CI-CD.zip`).
- **Ví dụ:** `23120233-CICD.zip`
- ⚠️ *Lưu ý kỹ thuật:* Hệ điều hành (Windows/macOS/Linux) không cho phép dùng ký tự `/` trong tên tệp, vì vậy các bạn **không** đặt tên chứa dấu `/` (như `MSSV-CI/CD.zip`) mà hãy viết liền `CICD` hoặc dùng dấu gạch nối `CI-CD`.

### 2. Cấu trúc các thành phần cần có bên trong file `.zip`

```text
<MSSV>-CICD.zip
├── submission-info.txt              # Thông tin sinh viên, link repo fork & 4 link CI runs
├── screenshots/
│   ├── ex1-unit-test-pass.png       # Ảnh chụp từ Bài 1: Job Unit Tests Pass
│   ├── ex2-api-test-pass.png        # Ảnh chụp từ Bài 2: Job API Tests Pass
│   ├── ex3a-quality-gate-fail.png   # Ảnh chụp từ Bài 3 (Bước A): Pipeline báo Đỏ (Fail-Fast)
│   └── ex3b-final-pass-summary.png  # Ảnh chụp từ Bài 3 (Bước B): Pipeline Xanh + Coverage Summary
└── reports/
    ├── jest-unit.xml                # Tải từ artifact unit-test-report (sau Bài 3 Bước B)
    └── jest-api.xml                 # Tải từ artifact api-test-report (sau Bài 3 Bước B)
```

### 3. Bảng hướng dẫn chi tiết: Chụp ảnh & Tải XML ở Bài tập nào?

Vì quy trình thực hành gồm **3 bài tập (4 lượt commit chạy CI)**, bảng dưới đây chỉ rõ minh chứng cần lấy ở từng bước:

| Lượt chạy CI | Bạn vừa làm gì? | Ảnh cần chụp (`screenshots/`) | File XML cần tải (`reports/`) |
|---|---|---|---|
| **Bài 1** (`Ex 1`) | Thêm test case biên trong `tests/unit/lib.test.js` | **`ex1-unit-test-pass.png`**: Chụp trang **Summary** hoặc log step *Run Task C-1* thấy Job `Unit Tests` xanh (✅, 32+ tests passed). | *(Có thể tải `jest-unit.xml` ở đây hoặc gộp tải một lần sau Bài 3 Bước B)* |
| **Bài 2** (`Ex 2`) | Sửa/bổ sung assertion trong `tests/api/api.test.js` | **`ex2-api-test-pass.png`**: Chụp trang **Summary** hoặc log step *Run Task C-2* thấy Job `API Tests` xanh (✅, 15/15 tests passed). | *(Có thể tải `jest-api.xml` ở đây hoặc gộp tải một lần sau Bài 3 Bước B)* |
| **Bài 3 - Bước A** (`Ex 3A`) | Thêm hàm mới vào `lib.js` **chưa có test** | **`ex3a-quality-gate-fail.png`**: Chụp trang **Summary** thấy Job `Unit Tests` báo **Đỏ ❌** (lỗi rớt coverage `< 80%`) và các job sau bị skip. | ❌ **Không tải ở bước này** (vì `Unit Tests` fail nên Job `API Tests` bị skip, không có `jest-api.xml` mới). |
| **Bài 3 - Bước B** (`Ex 3B`) | Viết bù unit test cho hàm mới trong `tests/unit/lib.test.js` | **`ex3b-final-pass-summary.png`**: Chụp trang **Summary** lượt chạy cuối thấy cả `Unit Tests` & `API Tests` xanh (✅) kèm bảng **Jest Unit Test & Coverage Summary**. | ✅ **Tải cả 2 file tại đây:** `jest-unit.xml` (đã gồm test của Ex 1 & Ex 3) và `jest-api.xml` (đã gồm test của Ex 2). |

> 💡 **Mẹo tiết kiệm thời gian:** Khi làm nối tiếp 3 bài trên cùng 1 nhánh fork, lượt chạy Pass cuối cùng sau **Bài 3 - Bước B** sẽ tự động chạy lại toàn bộ cả Unit Tests lẫn API Tests trên phiên bản code đầy đủ nhất. Do đó, bạn chỉ cần tải **`jest-unit.xml`** và **`jest-api.xml`** **một lần duy nhất** ở lượt chạy **Bài 3 - Bước B** là đủ cho cả 3 bài!

### 4. Hướng dẫn từng bước cách tải file XML trên GitHub Actions

Rất nhiều bạn nhầm lẫn giữa trang *Job log* (màn hình đen) và trang *Run Summary*. Để tải được file XML, bạn làm theo đúng 5 bước sau:

1. **Đăng nhập GitHub:** Đảm bảo bạn đang **đăng nhập tài khoản GitHub** trên trình duyệt (nếu chưa đăng nhập, GitHub sẽ khóa nút bấm tải Artifacts).
2. **Mở lượt chạy Pass cuối cùng:** Vào tab **Actions** trên repo fork $\rightarrow$ bấm vào tiêu đề commit của lượt chạy **Bài 3 - Bước B** (biểu tượng dấu tích xanh ✅).
3. **Mở trang Summary:** Đảm bảo bạn đang ở mục **Summary** trên thanh menu bên trái (nếu lỡ bấm vào xem log của `Unit Tests`, hãy bấm lại chữ **Summary** ở góc trên bên trái).
4. **Cuộn xuống cuối trang:** Kéo chuột xuống tận cùng trang Summary tới mục **Artifacts** (nằm ngay dưới bảng *Jest Unit Test & Coverage Summary*).
5. **Tải và giải nén 2 file XML:**
   - Bấm vào tên **`unit-test-report`** $\rightarrow$ trình duyệt tải về tệp `unit-test-report.zip` $\rightarrow$ giải nén để lấy tệp **`jest-unit.xml`** và bỏ vào thư mục `reports/`.
   - Bấm vào tên **`api-test-report`** $\rightarrow$ trình duyệt tải về tệp `api-test-report.zip` $\rightarrow$ giải nén để lấy tệp **`jest-api.xml`** và bỏ vào thư mục `reports/`.

### 5. Mẫu nội dung tệp `submission-info.txt`

Các bạn tạo tệp `submission-info.txt` (hoặc `submission.md`) theo mẫu sau:

```text
Họ và tên: Nguyễn Văn A
MSSV: 2312xxxx
GitHub Fork URL: https://github.com/<username>/realworld

Danh sách lượt chạy GitHub Actions đã hoàn thành:
- Bài 1 (Jest Unit Test - Pass): https://github.com/<username>/realworld/actions/runs/<run_id_ex1>
- Bài 2 (SuperTest API Test - Pass): https://github.com/<username>/realworld/actions/runs/<run_id_ex2>
- Bài 3A (Quality Gate Fail-Fast - Fail): https://github.com/<username>/realworld/actions/runs/<run_id_ex3a>
- Bài 3B (Quality Gate Recovery - Pass): https://github.com/<username>/realworld/actions/runs/<run_id_ex3b>
```

### 6. Tiêu chí nghiệm thu (Pass Criteria)
- Hoàn thành **đầy đủ cả 3 bài tập (Bài 1, Bài 2 và Bài 3)**.
- Có đủ **4 ảnh chụp màn hình** đúng theo từng bước (`ex1`, `ex2`, `ex3a` fail có chủ đích, `ex3b` pass cuối cùng).
- Có đủ **2 tệp XML** (`reports/jest-unit.xml` và `reports/jest-api.xml`) tải từ GitHub Actions Artifacts.
- Có tệp `submission-info.txt` kèm đầy đủ link fork và 4 link Actions runs, đóng gói gọn gàng trong file `<MSSV>-CICD.zip`.

---

## 📞 Hỗ trợ trong buổi Seminar
Nếu gặp khó khăn trong quá trình thao tác, bạn hãy giơ tay hoặc liên hệ trực tiếp với thành viên phụ trách:
- **Người hỗ trợ:** Nguyễn Lê Hữu Điền (Person C)
- **Email:** gaolua217@gmail.com
