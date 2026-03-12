## 1. User Flow – Add Habit Planet & Orbit Alignment 

Luồng này mô tả hành trình từ khi người dùng đăng nhập cho đến khi Gravity Engine của ORBIT căn chỉnh thành công quỹ đạo cho một Habit Planet mới dựa trên dữ liệu lịch trình thực tế.
<p align="center">
  <img width="522" height="812" alt="user_flow-Add-habit drawio" src="https://github.com/user-attachments/assets/4c888170-7892-4a48-9c65-34b9233d05b0" width="500" alt="User Flow – Add Habit and Auto Habit Planning">
</p>
 
### **Các bước thực hiện chi tiết:**

* **Tiếp cận:**
  * **Bắt đầu & Đăng nhập:** Người dùng khởi động ứng dụng ORBIT và đăng nhập vào tài khoản cá nhân.
  * **Thư viện thói quen:** Sau khi vào hệ thống, người dùng truy cập Thư viện Habit Planets để khám phá các thói quen có sẵn.
  * **Lựa chọn thói quen:** Người dùng chọn một thói quen cụ thể và xem chi tiết trước khi quyết định thêm nó vào danh sách cá nhân.


* **Giai đoạn thu thập dữ liệu & cá nhân hóa:**
  * **Kết nối Lịch:** Điểm mấu chốt để hệ thống tự động hóa lịch trình.
  * **Nếu có:** Hệ thống đồng bộ với lịch (Google/Outlook) để xác định khoảng thời gian trống.
  * **Nếu không:** Người dùng trả lời các câu hỏi về lối sống để hệ thống hiểu thói quen sinh hoạt thủ công.


* **Tạo lịch trình tự động:** Dựa trên dữ liệu lịch hoặc câu trả lời, hệ thống tự động tính toán và đề xuất một lịch trình tối ưu.


* **Xác nhận và hoàn tất:**
  * **Kiểm tra & điều chỉnh:** Người dùng xem xét lịch trình. Nếu chưa hài lòng, người dùng quay lại bước *Điều chỉnh* để thay đổi tiêu chí đầu vào.
  * **Xác nhận:** Khi người dùng đồng ý, hệ thống tự động *Tạo các sự kiện trên lịch* và người dùng thực hiện *Thiết lập thời gian nhắc nhở*.



---

## 2. User Flow – Orbit Sharing

Mô tả cách người dùng đóng góp nội dung, biến thói quen cá nhân thành các mẫu để cộng đồng cùng áp dụng.

<p align="center">
  <img width="317" height="403" alt="user_flow-Habit-Sharing drawio" src="https://github.com/user-attachments/assets/9ad11618-c82d-4b9f-83d1-e3b43f7a93be" width="500" alt="User Flow – Habit Sharing">
</p>

### **Các bước thực hiện chi tiết:**

  * **Chọn thói quen chia sẻ:** Sau khi đăng nhập, người dùng lựa chọn một thói quen cá nhân mà họ muốn đóng góp cho cộng đồng.
  * **Điền thông tin mẫu:** Người dùng cung cấp tên lộ trình, mô tả chi tiết các bước thực hiện và các mẹo thực tế.
  * **Công khai:** Sau khi hoàn tất, người dùng nhấn xuất bản để đưa thói quen này lên thư viện chung.

---

## 3. User Flow – Signal Reminder

Luồng tương tác hàng ngày giúp người dùng duy trì thói quen và giữ các Habit Planets trong quỹ đạo.

<p align="center">
  <img width="353" height="593" alt="user_flow-Reminder drawio" src="https://github.com/user-attachments/assets/81aa03b3-a1e7-412f-b207-c12383cef974" width="500" alt="User Flow – Smart Reminder">
</p>

### **Các bước thực hiện chi tiết:**

* **Tương tác thông báo:** Hệ thống tự động gửi nhắc nhở đến thiết bị người dùng theo khung giờ đã cài đặt.
* **Kiểm tra hoàn thành:**
  * **Nếu có:** Hệ thống chuyển đến bước *Ghi nhận trạng thái* để đánh dấu hoàn thành nhiệm vụ.
  * **Nếu không:** Hệ thống sẽ hỏi người dùng có muốn *Nhắc lại sau ?*.


* **Xử lý trì hoãn:**
  * **Nếu nhắc lại:** Hệ thống tự động đặt lại lịch nhắc nhở sau một khoảng thời gian ngắn.
  * **Nếu từ chối nhắc lại:** Hệ thống ghi nhận trạng thái để phục vụ việc thống kê và đánh giá.


---
