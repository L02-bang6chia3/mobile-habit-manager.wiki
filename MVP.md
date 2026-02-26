# Smart Habit Scheduler - MVP

> Hướng tới mục tiêu tối giản hóa thao tác người dùng, MVP của Smart Habit Scheduler cho phép lựa chọn và tự động đồng bộ thói quen vào lịch cá nhân dựa trên AI. Đây là giải pháp cốt lõi giúp người dùng bận rộn duy trì kỷ luật mà không tốn công sức quản trị lịch trình thủ công.
---

## 1. Vấn đề cốt lõi cần giải quyết

Người dùng muốn xây dựng thói quen nhưng **không biết sắp xếp vào lịch trình bận rộn như thế nào**.

MVP tập trung vào:
- Cho phép người dùng lựa chọn thói quen mới
- Tự động hóa việc chèn thói quen vào lịch cá nhân
- Giảm tối đa thao tác thủ công

---

## 2. Danh sách tính năng MVP

### 2.1 Habit Selection - Lựa chọn thói quen

Người dùng có thể chọn từ danh sách thói quen mẫu (Habit Library) và xem thông tin chi tiết gồm thời lượng, tần suất, và mức độ ưu tiên.

**Lý do chọn vào MVP:**
- Đây là điểm bắt đầu của toàn bộ hệ thống - không có thói quen đầu vào thì không thể lập kế hoạch tự động
- Dễ triển khai, ít phụ thuộc hệ thống phức tạp

---

### 2.2 Habit Library - Thư viện thói quen

Cung cấp sẵn các kế hoạch thói quen phổ biến, mỗi kế hoạch kèm theo thời lượng đề xuất, tần suất, và mức độ ưu tiên.

| Thói quen | Ví dụ nội dung |
|---|---|
| Học tiếng Anh | 20-30 phút/ngày |
| Tập thể dục | 30-45 phút, 3-5 lần/tuần |
| Đọc sách | 15-20 phút/ngày |
| Ngủ sớm - dậy sớm | Cố định khung giờ ngủ/thức |
| Thiền | 10-15 phút/ngày |

**Lý do chọn vào MVP:**
- Đơn giản hóa bước tiếp cận ban đầu - người dùng mới không phải suy nghĩ quá nhiều
- Tạo giá trị ngay cả khi chưa dùng AI

---

### 2.3 Auto Habit Planning - Lập kế hoạch tự động

Ứng dụng tự động xác định khung giờ phù hợp và đồng bộ vào lịch cá nhân.

**Luồng chính - Có Google Calendar:**

```
Kết nối Google Calendar
    → Đọc dữ liệu bận/rảnh
    → Xác định khung giờ trống phù hợp
    → Tạo sự kiện thói quen
    → Đồng bộ ngược lại vào Calendar
```

**Luồng thay thế - Không có Google Calendar:**
```
Người dùng thực hiện quiz/trả lời câu hỏi về:
- Lịch sinh hoạt hàng ngày
- Thời gian rảnh thường có
- Mức năng lượng theo khung giờ
- Sở thích cá nhân
```
Hệ thống từ đó xác định khung giờ phù hợp để lên kế hoạch.

**Lý do chọn vào MVP:**
- Đây là **giá trị cốt lõi** khác biệt so với habit tracker truyền thống
- Giải quyết trực tiếp pain point: *"Tôi không biết đặt thói quen vào lúc nào"*

---

### 2.4 Smart Reminder - Nhắc nhở thông minh

- Thông báo trước 5 / 10 / 30 phút (tùy chỉnh)
- Ghi nhận trạng thái: ✅ Hoàn thành / ❌ Bỏ lỡ

**Lý do chọn vào MVP:**
- Không có reminder → kế hoạch không được thực thi
- Là cầu nối giữa *kế hoạch* và *hành vi thực tế*
- Cần thiết để đo lường tỉ lệ hoàn thành về sau

---

### 2.5 Habit Sharing - Chia sẻ kế hoạch

Người dùng có thể công khai kế hoạch của mình, chia sẻ cho người khác, và người khác có thể sao chép kế hoạch đó vào Calendar cá nhân.

**Lý do chọn vào MVP:**
- Tạo yếu tố cộng đồng, tăng khả năng giữ chân người dùng
- Không quá phức tạp ở phiên bản đầu (chỉ cần copy template)

---

## 3. Impact-Effort Matrix

<img width="959" height="910" alt="Impact-Effort-Matrix drawio" src="https://github.com/user-attachments/assets/f2172b46-ad73-4890-852e-e850d99d4e89" />

###  Quick Wins - Habit Selection + Habit Library
Dễ triển khai (database + UI), tạo giá trị ngay lập tức, và là nền tảng cho các tính năng nâng cao sau. **Ưu tiên triển khai đầu tiên.**

###  Strategic Core - Auto Habit Planning
Điểm khác biệt lớn nhất của sản phẩm. Nếu bỏ tính năng này, ứng dụng chỉ là habit tracker thông thường. Đây là **cốt lõi của MVP**. Tính năng này có giá trị cao, nhưng đòi hỏi effect cũng cao vì triển khai phức tạp.

###  Must Have - Smart Reminder
Gắn trực tiếp với retention và behavioral loop. **Bắt buộc phải có trong phiên bản đầu.**. Dễ triển khai

###  Growth Feature - Habit Sharing
Không cần thiết trong giá trị cốt lõi của sản phẩm, nhưng giúp tăng khả năng lan truyền. **Triển khai nếu nguồn lực cho phép.**

---

## 4. Thứ tự triển khai đề xuất

```
1. Habit Selection
2. Habit Library
3. Auto Habit Planning
4. Smart Reminder
5. Habit Sharing
```

---

## 5. Những tính năng KHÔNG đưa vào MVP

Các tính năng sau bị loại khỏi phạm vi MVP do effort cao, cần dữ liệu hành vi người dùng, và không cần thiết để kiểm chứng giá trị cốt lõi ban đầu:

- AI Chat-based Habit Planner
- Cá nhân hóa động dựa trên hành vi
- Adaptive re-planning
- Phân tích tiến độ nâng cao

---

## 6. Tóm tắt chiến lược

MVP phiên bản đầu tiên sẽ thực hiện đúng một luồng hoàn chỉnh:

> **Chọn thói quen → Tìm khung giờ phù hợp → Đồng bộ Calendar → Nhắc nhở thực hiện → Chia sẻ kế hoạch**

Mục tiêu là:
1. Kiểm chứng nhu cầu thực sự với auto-planning dựa trên lịch
2. Đo lường tỉ lệ hoàn thành thói quen
3. Thu thập feedback để phát triển AI Planner trong giai đoạn tiếp theo