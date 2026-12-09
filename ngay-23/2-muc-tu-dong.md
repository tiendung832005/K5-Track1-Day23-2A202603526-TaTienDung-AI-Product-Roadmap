# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Tạo bản nháp có trích nguồn từ kho câu hỏi/tài liệu đã được cho phép; không gửi trực tiếp cho học viên | Người phụ trách môn đọc từng bản nháp, sửa và quyết định có dùng hay không | Không cần: điểm xuất phát | Dữ liệu: chỉ tài liệu được phép dùng. Hạ tầng: phân quyền và nhật ký thử. Tuân thủ: không nạp dữ liệu cá nhân; cần rà soát quy định trước pilot. Con người: người phụ trách môn có quyền dừng | 100% | Người phụ trách nội dung môn học |
| Mức 1 · Hỗ trợ có duyệt | Soạn câu trả lời có dẫn nguồn cho nhóm câu hỏi đã xác định; chuyển người khi không tìm thấy căn cứ | Người phụ trách môn duyệt mọi câu trước khi gửi, ghi nhận sửa sai | ≥ 90% câu trả lời đúng và có nguồn trên ≥ 200 ca câu hỏi có đáp án; 0 lỗi nghiêm trọng không có căn cứ trên ≥ 1.000 ca (tỷ lệ thật có thể đến khoảng 0,3% ở mức tin cậy 95%); xác nhận: người phụ trách nội dung môn học | Dữ liệu: tài liệu có quyền dùng và bộ đề 200 câu. Hạ tầng: lưu nguồn/phiên bản và hàng chờ duyệt. Tuân thủ: thông báo có AI, chưa đưa dữ liệu cá nhân. Con người: người duyệt được hướng dẫn và có quyền lùi M0 | 100% | Người phụ trách nội dung môn học |
| Mức 2 · Tự động một phần | Tự trả lời nhóm câu hỏi phổ biến đã qua cổng; câu mơ hồ/ngoài phạm vi chuyển cho người; lấy mẫu kiểm tra tổng 20% | Trực xử lý ca chuyển lên, kiểm tra mẫu, tạm dừng khi có lỗi nghiêm trọng | ≥ 95% câu trả lời đúng và có nguồn trên ≥ 500 ca câu hỏi giữ kín; 0 lỗi nghiêm trọng không có căn cứ trên ≥ 1.000 ca (tỷ lệ thật có thể đến khoảng 0,3% ở mức tin cậy 95%); xác nhận: chủ sản phẩm và người phụ trách nội dung môn học | Dữ liệu: bộ đề giữ kín và nguồn được kiểm kê. Hạ tầng: log truy vết, hàng chờ chuyển người, cảnh báo. Tuân thủ: luồng dữ liệu/consent được rà soát trước khi dùng; không mở dữ liệu cá nhân. Con người: người trực và người có quyền rollback | 20% | Người trực vận hành và người phụ trách nội dung môn học |
| Mức 3 · Tự động có giám sát | Tự trả lời trong phạm vi môn học đã duyệt, lưu nguồn/phiên bản, chuyển ngoại lệ; lấy mẫu ngẫu nhiên 5% | Theo dõi bảng số liệu, xử lý khiếu nại/ngoại lệ và lùi về M2 nếu không đạt | ≥ 98% câu trả lời đúng và có nguồn trên ≥ 500 ca câu hỏi giữ kín; 0 lỗi nghiêm trọng không có căn cứ trên ≥ 3.000 ca (tỷ lệ thật có thể đến khoảng 0,1% ở mức tin cậy 95%); xác nhận: chủ sản phẩm và đại diện học thuật | Dữ liệu: tài liệu có chủ sở hữu/quyền dùng và quy trình cập nhật. Hạ tầng: log phiên bản, giám sát lỗi, rollback đã thử. Tuân thủ: giới hạn mục đích, thông báo và rà soát quyền riêng tư trước mở rộng. Con người: trực vận hành, đại diện học thuật và người có quyền dừng | 5% | Chủ sản phẩm và đại diện học thuật |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 150
- Chi phí hạ tầng, công cụ khác mỗi việc: 50
- Số phút mỗi lần duyệt: 1,5
- Chi phí một giờ của người duyệt: 60.000
- Doanh thu hoặc giá trị mỗi việc: 3.333
- Nguồn các số trên: Ước lượng minh họa, không có CS9: mô hình 150 đ và hạ tầng 50 đ/câu; duyệt 1,5 phút với 60.000 đ/giờ; giá trị thời gian 4 phút × 50.000 đ/giờ ÷ 60 = 3.333 đ/câu. Đây là giá trị quy đổi giả định, không phải doanh thu hay kết quả đo.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 1.700 | 49% |
| Mức 1 | 100% | 1.700 | 49% |
| Mức 2 | 20% | 500 | 85% |
| Mức 3 | 5% | 275 | 92% |

- Kết luận từ bảng C: Với toàn bộ đầu vào là ước lượng, biên mục tiêu ≥ 60% chỉ đạt từ Mức 2 (khoảng 85%); Mức 0–1 (khoảng 49%) chỉ nên dùng ngắn hạn để kiểm chứng có người duyệt. Mức 3 ước lượng khoảng 92%, nhưng chỉ mở nếu qua cổng và quy trình lùi mức hoạt động.
