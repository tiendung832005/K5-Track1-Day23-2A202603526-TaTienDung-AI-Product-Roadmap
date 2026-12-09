# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.
Mọi mốc ngày tính từ ngày khởi động dự án (ngày 0); pilot học viên M1 chỉ bắt đầu sau cổng tại ngày 60, rồi được đánh giá vào ngày 90.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Đồng thuận rubric ≥ 90% giữa 2 người chấm trên 200 câu; quyền dùng được ghi cho 100% tài liệu trong chỉ mục | Nếu đồng thuận < 90% thì sửa rubric và chưa thử với học viên; nếu đạt thì chuẩn bị M0 | Người phụ trách nội dung môn học |
| Ngày 60 | ≥ 90% đúng/có nguồn trên 200 câu benchmark; p95 ≤ 10 giây; 0 lỗi nghiêm trọng không căn cứ trên 1.000 ca | Pilot M1 chỉ bắt đầu sau cổng tại ngày 60 nếu đủ cả 3 ngưỡng; nếu không thì sửa hoặc giữ M0 | Chủ sản phẩm và người phụ trách nội dung |
| Ngày 90 | ≥ 85% đúng/có nguồn trên ≥ 300 câu của ≥ 30 học viên; p95 ≤ 10 giây; 0 lỗi nghiêm trọng trong 1.000 ca | Đi tiếp có duyệt nếu đạt; nếu tỷ lệ dưới 85% hoặc có lỗi nghiêm trọng thì dừng trả lời tự động, lùi M0 | Chủ sản phẩm và người phụ trách nội dung |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại ≥ 500 câu giữ kín; đo tỷ lệ đúng/có nguồn và lỗi nghiêm trọng trên ≥ 1.000 ca | Chỉ đổi mô hình nếu đạt ≥ 95% và 0 lỗi nghiêm trọng; nếu không thì giữ mô hình cũ hoặc M0 | Kỹ sư phụ trách đánh giá và chủ sản phẩm |
| Giá mô hình thay đổi | Giá mỗi câu tăng/giảm ≥ 20%; tính lại chi phí và biên M0–M3 theo hóa đơn thử | Nếu biên M2 < 60% thì hoãn mở rộng và điều chỉnh cách dùng/giá | Chủ sản phẩm và người phụ trách tài chính |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | So sánh câu trả lời có nguồn trên ≥ 20 câu mẫu; nếu ≥ 60% học viên thử mù chọn phương án thay thế thì đánh giá lại rủi ro bị nuốt | Chuyển phần chung sang Mua hoặc bỏ; giữ phần nguồn/quyền dùng riêng nếu còn lợi thế | Chủ sản phẩm và đại diện học viên |
| Quy định mới hoặc hạn tuân thủ | Có yêu cầu áp dụng mới hoặc hạn thực thi còn ≤ 90 ngày; rà soát 100% luồng dữ liệu bị ảnh hưởng | Tạm dừng luồng liên quan đến khi người có chuyên môn xác nhận kiểm soát; cập nhật điều kiện cần | Người phụ trách tuân thủ và chủ sản phẩm |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Tài liệu cũ hoặc không được phép dùng khiến câu trả lời sai/vi phạm quyền sử dụng | Việc tầng Bây giờ | Dòng 1 và 6, tầng Bây giờ: kiểm kê quyền dùng trước khi lập chỉ mục |
| 2 | Trợ lý bịa nguồn hoặc trả lời sai làm học viên hiểu nhầm nội dung môn học | Điều kiện dừng | Dòng 5 và 8, tầng Bây giờ: cổng có mẫu kiểm tra; lùi M0 nếu dưới 85% hoặc có lỗi nghiêm trọng |
| 3 | Mô hình nền ra tính năng tương tự hoặc chi phí tăng làm mất lợi thế kinh tế | Rủi ro theo dõi | Lịch rà soát theo sự kiện: đối thủ/tính năng tương tự và giá mô hình thay đổi |
