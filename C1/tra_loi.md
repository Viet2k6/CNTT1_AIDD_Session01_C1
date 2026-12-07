# Trả lời bài C1: Việc đến hạn hôm nay

Phân tích từng dòng sai trong diff của agent:

1. **`const today = now.toISOString().slice(0, 10);`**
   - **Lỗi:** Dùng `toISOString()` để lấy ngày theo múi giờ UTC thay vì dùng hàm `todayLocal(now)` lấy ngày theo giờ máy.
   - **Hậu quả:** Ở múi giờ lệch UTC (như giờ Việt Nam UTC+7), vào khung giờ sáng sớm (ví dụ 06:30 ngày 08/12 giờ máy vẫn là 23:30 ngày 07/12 theo UTC), `today` bị lệch sang ngày hôm trước nên lọc sai danh sách việc đến hạn.

2. **`return tasks.filter(t => t.due === today);`**
   - **Lỗi:** Thiếu điều kiện kiểm tra việc chưa hoàn thành (`!t.done`) theo đúng định nghĩa.
   - **Hậu quả:** Các việc đã làm xong (`done: true`) nhưng có hạn trùng hôm nay (như `T5` vào ngày 07/12 hay `T3` vào ngày 06/12) vẫn bị hiển thị nhầm trong mục "Hôm nay cần xong".
