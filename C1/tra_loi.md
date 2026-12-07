# Trả lời bài C1: Việc đến hạn hôm nay

| Dòng sai trong diff | Lỗi | Hậu quả |
|---|---|---|
| const today = now.toISOString().slice(0, 10); | Dùng toISOString() để lấy ngày theo múi giờ UTC thay vì dùng hàm todayLocal(now) lấy ngày theo giờ máy. | Ở múi giờ lệch UTC như giờ Việt Nam (UTC+7), vào sáng sớm (ví dụ 06:30 ngày 08/12 giờ máy vẫn là 23:30 ngày 07/12 UTC), biến today bị lệch sang ngày hôm trước nên lọc sai việc đến hạn. |
| return tasks.filter(t => t.due === today); | Thiếu điều kiện kiểm tra việc chưa hoàn thành (!t.done) theo đúng định nghĩa. | Các việc đã làm xong (done: true) nhưng có hạn trùng hôm nay (như T5 ngày 07/12 hay T3 ngày 06/12) vẫn bị hiển thị nhầm trong mục "Hôm nay cần xong". |
