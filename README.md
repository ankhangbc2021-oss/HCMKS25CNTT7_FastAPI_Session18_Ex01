## 📝 PHÂN TÍCH HỆ THỐNG VÀ LOGIC NGHIỆP VỤ (DEBUGGING ANALYSIS)

Dưới đây là báo cáo phân tích chi tiết về các lỗi logic (Logic Bugs) được phát hiện trong mã nguồn cũ, nguyên nhân gây ra và giải pháp đã được áp dụng để khắc phục triệt để.

---

### 1. Lỗi 500 Internal Server Error khi `department_id` không tồn tại

* **Hiện tượng:** Khi gọi API `POST /employees` với một `department_id` không có trong cơ sở dữ liệu, hệ thống bị crash và trả về lỗi `500 Internal Server Error`.
* **Nguyên nhân:** Trong mã nguồn cũ, câu lệnh truy vấn phòng ban trả về giá trị `None` nếu không tìm thấy:
    ```python
    department = db.query(Department).filter(Department.id == data.department_id).first()
    ```
    Tuy nhiên ngay sau đó, hệ thống lại trực tiếp truy cập vào thuộc tính `.status` của đối tượng này mà không kiểm tra tính hợp lệ:
    ```python
    if department.status == "INACTIVE": # Gây ra lỗi AttributeError: 'NoneType' object has no attribute 'status'
    ```
* **Giải pháp:** Đẩy logic kiểm tra `if department is None` lên trên cùng và trả về `404 Not Found` ngay lập tức để chặn request lỗi từ client trước khi xử lý sâu hơn.

---

### 2. Lỗi vượt quá số lượng nhân viên tối đa (`max_employees`)

* **Hiện tượng:** Phòng ban đã đạt tới giới hạn số lượng nhân viên tối đa nhưng hệ thống vẫn cho phép thêm nhân viên mới vào.
* **Nguyên nhân:**
    Mã nguồn cũ sử dụng toán tử so sánh lớn hơn hẳn (`>`) để kiểm tra điều kiện:
    ```python
    if current_count > department.max_employees:
    ```
    *Ví dụ thực tế:* Nếu `max_employees` là **5** và `current_count` đang là **5** (đã đủ người). Khi có nhân viên thứ 6 xin vào, biểu thức `5 > 5` trả về `False`, khiến câu lệnh `if` bị bỏ qua và hệ thống vẫn tiến hành thêm nhân viên thứ 6 vào phòng ban.
* **Giải pháp:** Thay đổi toán tử so sánh từ `>` thành `>=` (`if current_count >= department.max_employees:`) để chặn ngay khi số lượng hiện tại đã chạm mốc tối đa.

---

### 3. Lỗi trùng mã nhân viên (`employee_code`) ở các phòng ban khác nhau

* **Hiện tượng:** Hệ thống cho phép hai nhân viên ở hai phòng ban khác nhau sử dụng chung một mã nhân viên (`employee_code`), vi phạm quy tắc duy nhất trên toàn hệ thống.
* **Nguyên nhân:**
    Câu lệnh kiểm tra trùng lặp cũ lọc theo cả mã nhân viên **VÀ** mã phòng ban:
    ```python
    duplicate_employee = db.query(Employee).filter(
        Employee.employee_code == data.employee_code,
        Employee.department_id == data.department_id # SAI LẦM: Chỉ quét trong nội bộ phòng ban đó
    ).first()
    ```
    Điều này vô tình làm cho mã nhân viên chỉ mang tính duy nhất *trong phạm vi phòng ban*, chứ không phải *trong phạm vi toàn bộ công ty*.
* **Giải pháp:** * Loại bỏ hoàn toàn điều kiện lọc `Employee.department_id` trong hàm kiểm tra trùng lặp để thực hiện quét trên phạm vi toàn bộ bảng `employees`.
    * Bổ sung thuộc tính `unique=True` vào định nghĩa cột `employee_code` ở tầng Model Database để bảo vệ dữ liệu ở mức tối đa.

---

### 📊 BẢNG TỔNG HỢP MÃ LỖI HTTP TRẢ VỀ (HTTP STATUS CODES)

Sau khi sửa đổi, API `POST /employees` cam kết tuân thủ nghiêm ngặt các mã phản hồi chuẩn RESTful API như sau:

| Trường hợp kiểm tra (Test Case) | Trạng thái (Status) | Mã HTTP | Chi tiết thông điệp (Detail Message) |
| :--- | :--- | :--- | :--- |
| `department_id` không tồn tại | **Not Found** | `404` | `"Phòng ban không tồn tại"` |
| Phòng ban có trạng thái `INACTIVE` | **Bad Request** | `400` | `"Phòng ban đã ngừng hoạt động"` |
| `current_count >= max_employees` | **Bad Request** | `400` | `"Phòng ban đã đủ số lượng nhân viên"` |
| `employee_code` đã có trên hệ thống | **Bad Request** | `400` | `"Mã nhân viên đã tồn tại trên hệ thống"` |
| Vượt qua tất cả kiểm tra | **Created** | `201` | Trả về thông tin Nhân viên vừa tạo |