# Project Overview

## 1. Problem Statement

Người dùng hiện đại gặp khó khăn trong việc duy trì thói quen không phải vì thiếu động lực, mà vì:
- Lịch trình dày đặc và thường xuyên biến động.
- Không biết cách phân bổ và sắp xếp thời gian hợp lý.
- Các ứng dụng theo dõi thói quen hiện tại thường yêu cầu người dùng tự đặt khung giờ cố định một cách cứng nhắc.

Dựa trên nghiên cứu thị trường, các giải pháp hiện tại vẫn chưa giải quyết triệt để bài toán này:
- **Nhóm Habit Trackers truyền thống (như Habitica, Fabulous, Habix):** Chủ yếu tập trung vào theo dõi (tracking), nhắc nhở (reminders) và game hóa (gamification), hoàn toàn thiếu khả năng phân tích lịch cá nhân.
- **Nhóm AI Planners & Task Managers (như ChronoPlan, Tiimo, TickTick):** Có khả năng lên kế hoạch trực quan nhưng chưa đồng bộ sâu với lịch thực tế (Google/Apple Calendar) để tự động hóa việc chèn thói quen vào các khoảng thời gian trống.
- **Nhóm Smart Schedulers (như Reclaim, Any.do):** Có khả năng tự động xếp lịch nhưng lại thiên về quản lý công việc, sự kiện tổng thể, thiếu đi trải nghiệm chuyên biệt (Mobile-first) cho việc xây dựng và duy trì thói quen cá nhân.

Tựu trung lại, thị trường vẫn thiếu một công cụ **tự động phân tích lịch cá nhân để tối ưu hóa thời gian xây dựng thói quen thực thụ**.

## 2. Proposed Solution

**SmartHabit** giải quyết bài toán trên bằng cách:
- Phân tích dữ liệu Calendar thực tế của người dùng.
- Tự động tìm kiếm các khung giờ trống phù hợp với tính chất của từng thói quen.
- Tạo và đồng bộ thói quen dưới dạng các sự kiện (events) linh hoạt.
- Sử dụng AI để lập kế hoạch bằng ngôn ngữ tự nhiên và tự động dời lịch (dynamic reschedule) khi có thay đổi đột xuất.

## 3. Target Users

- Sinh viên bận rộn cần cân bằng giữa việc học và phát triển bản thân.
- Người đi làm có lịch trình dày đặc, khó duy trì các thói quen cố định.
- Những cá nhân đam mê phát triển bản thân (Self-improvement enthusiasts).
- Người dùng yêu thích áp dụng công nghệ/AI để tối ưu hóa năng suất và quản lý thời gian.