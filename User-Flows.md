## 5.1 User Flow – Add Habit and Auto Habit Planning

Luồng này mô tả hành trình từ khi người dùng đăng nhập cho đến khi hệ thống AI cá nhân hóa và thiết lập thành công lịch trình thói quen mới dựa trên dữ liệu thực tế.

<img width="522" height="812" alt="user_flow-Add-habit drawio" src="https://github.com/user-attachments/assets/4c888170-7892-4a48-9c65-34b9233d05b0" />

### **Các bước thực hiện chi tiết:**

* **Tiếp cận và Khám phá:**
* **Bắt đầu & Đăng nhập:** Người dùng khởi động ứng dụng và thực hiện đăng nhập vào tài khoản cá nhân.
* **Thư viện thói quen:** Sau khi vào hệ thống, người dùng truy cập vào "Thư viện thói quen" để tìm kiếm các hoạt động phù hợp.
* **Lựa chọn thói quen:** Người dùng chọn một thói quen cụ thể và xem chi tiết trước khi quyết định thêm nó vào danh sách cá nhân.


* **Giai đoạn thu thập dữ liệu & cá nhân hóa:**
* **Kết nối Lịch:** Điểm mấu chốt để hệ thống tự động hóa lịch trình.
* **Nếu Có:** Hệ thống đồng bộ với lịch (Google/Outlook) để xác định khoảng thời gian trống.
* **Nếu Không:** Người dùng trả lời các câu hỏi về lối sống để hệ thống hiểu thói quen sinh hoạt thủ công.


* **Tạo lịch trình tự động:** Dựa trên dữ liệu lịch hoặc câu trả lời, hệ thống tự động tính toán và đề xuất một lịch trình tối ưu.


* **Xác nhận và Hoàn tất:**
* **Kiểm tra & Điều chỉnh:** Người dùng xem xét lịch trình. Nếu chưa hài lòng, người dùng quay lại bước **Điều chỉnh sở thích** (Adjust Preferences) để thay đổi tiêu chí đầu vào.
* **Xác nhận:** Khi người dùng đồng ý, hệ thống tự động **Tạo các sự kiện trên lịch** và người dùng thực hiện **Thiết lập thời gian nhắc nhở**.



---

## 5.2 User Flow – Smart Reminder

Mô tả cách người dùng đóng góp nội dung, biến thói quen cá nhân thành các mẫu để cộng đồng cùng áp dụng.

<img width="353" height="593" alt="user_flow-Reminder drawio" src="https://github.com/user-attachments/assets/81aa03b3-a1e7-412f-b207-c12383cef974" />

### **Các bước thực hiện chi tiết:**

* **Chọn thói quen chia sẻ:** Sau khi đăng nhập, người dùng lựa chọn một thói quen cá nhân mà họ muốn đóng góp cho cộng đồng.
* **Điền thông tin mẫu:** Người dùng cung cấp tên lộ trình, mô tả chi tiết các bước thực hiện và các mẹo thực tế.
* **Công khai:** Sau khi hoàn tất, người dùng nhấn xuất bản để đưa thói quen này lên thư viện chung.

---

## 5.3 User Flow – Habit Sharing

Luồng tương tác hàng ngày giúp người dùng duy trì kỷ luật và ghi nhận kết quả thực hiện.

<img width="317" height="403" alt="user_flow-Habit-Sharing drawio" src="https://github.com/user-attachments/assets/9ad11618-c82d-4b9f-83d1-e3b43f7a93be" />

### **Các bước thực hiện chi tiết:**

* **Tương tác thông báo:** Hệ thống tự động gửi nhắc nhở đến thiết bị người dùng theo khung giờ đã cài đặt.
* **Kiểm tra hoàn thành:**
* **Nếu Có:** Hệ thống chuyển đến bước **Ghi nhận trạng thái** để đánh dấu hoàn thành nhiệm vụ.
* **Nếu Không:** Hệ thống sẽ hỏi người dùng có muốn "Nhắc lại sau ?".


* **Xử lý trì hoãn:**
* **Nếu nhắc lại:** Hệ thống tự động đặt lại lịch nhắc nhở (Reschedules Reminder) sau một khoảng thời gian ngắn.
* **Nếu từ chối nhắc lại:** Hệ thống ghi nhận trạng thái để phục vụ việc thống kê và đánh giá.


---
