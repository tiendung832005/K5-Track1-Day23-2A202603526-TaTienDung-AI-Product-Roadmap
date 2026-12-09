# Thiết kế bài Lab 23 — Trợ lý học tập AI Track 1

## Mục đích

Hoàn thiện repo bài Lab 23 cá nhân cho Tạ Tiến Dũng (2A202603526, Track 1), tự làm cả phần vốn làm theo nhóm. Sản phẩm được chọn là trợ lý học tập AI cho học viên Track 1, chỉ trả lời dựa trên tài liệu môn học được phép sử dụng. Repo hiện không có CS9, báo cáo đánh giá, bộ đề, kế hoạch tuân thủ, tài liệu sản phẩm hay bảng theo dõi chỉ số từ các buổi trước; vì vậy không được trình bày ước lượng như số liệu thật.

## Mục tiêu

- Hoàn thiện README mục thông tin người nộp và các tệp NV0–NV5, AI log.
- Điền tối thiểu 5 giả thuyết, đủ 7 hệ số ưu tiên, bốn mức tự động, các cổng định lượng, lộ trình ba tầng, 7 lượt rà soát, 3 lý do khám nghiệm trước, năm ô slide và hai câu hỏi lãnh đạo.
- Tuân thủ đúng cấu trúc bảng/nhãn để các script của repo xử lý được.
- Đánh dấu rõ số kinh tế và hiệu quả là ước lượng minh họa; không nhận điểm thưởng dữ liệu thật.
- Nêu rằng đây là bài làm một mình; nhóm và thành viên nhóm đều phản ánh đúng việc làm cá nhân.

## Không làm

- Không tạo hoặc bịa nguồn CS9, kết quả phỏng vấn, số liệu kiểm thử, chính sách hay link repo nhóm.
- Không đưa thông tin cá nhân ngoài thông tin người nộp đã cung cấp.
- Không hứa triển khai sản phẩm thật hoặc khẳng định đã có người học/đối tác/bộ dữ liệu.
- Không tự tạo tài khoản, đẩy repo lên GitHub hay nộp LMS thay người học.

## Các hướng đã cân nhắc

1. **Trợ lý học tập AI cho Track 1 — chọn.** Bối cảnh gần với người học; có thể xác định đầu vào là tài liệu môn học được phép dùng, đo tính đúng/có dẫn nguồn, và đặt hàng rào không trả lời khi thiếu căn cứ. Cần ghi rõ mọi con số chưa có dữ liệu hỗ trợ là ước lượng.
2. **Trợ lý hỗ trợ khách hàng cho cửa hàng nhỏ.** Dễ dựng bài toán chi phí nhưng gần sản phẩm trong bản mẫu của repo, không có CS9 của người học để làm căn cứ và có nguy cơ tạo nội dung quá giống mẫu.
3. **Chờ người học cung cấp sản phẩm cũ.** Chính xác nhất nếu có tài liệu, nhưng người học cho biết hiện không có dữ liệu trước đó; tiếp tục chờ sẽ không hoàn thành yêu cầu. Vì vậy dùng sản phẩm mới, theo hướng mà người học đã chọn.

## Cách triển khai nội dung

- **NV0:** đánh dấu cả sáu nguồn trước đây là `Chưa`; với các nguồn thiếu cần làm bộ bằng chứng, bộ đề chuẩn, phân loại rủi ro thành các việc cụ thể. Chỉ số Sao Bắc Đẩu là số câu hỏi học tập được trả lời đúng, có căn cứ trong tài liệu mỗi tuần; ba chỉ số đầu vào tập trung vào đúng nguồn, thời gian phản hồi và tỷ lệ chuyển người khi không đủ căn cứ.
- **NV1–NV2:** lập 8 việc nối từ kiểm kê quyền dùng tài liệu, xây bộ đề, phân loại rủi ro, đến thử nghiệm có người duyệt. Chấm bảo thủ, độ tự tin tối đa 0,8 khi chưa có số đo; sẵn sàng dữ liệu/đánh giá thấp; ghi lựa chọn và lý do. Điểm/Hạng chỉ do `scripts/tinh_diem.py --ghi` tạo.
- **NV3:** thiết kế mức 0–3 theo trách nhiệm người duyệt và đường lùi. Các cổng ghi chỉ số, ngưỡng, cỡ mẫu và vai trò xác nhận; điều kiện bao phủ dữ liệu, hạ tầng, tuân thủ và con người. Mục B là ước lượng minh họa tính theo một câu hỏi, chi phí giờ và thời gian duyệt đều ghi rõ giả định; bảng C do script tính.
- **NV4:** Bây giờ có đủ 8 dòng và ngày giao theo mốc tương đối; Tiếp theo có giả thuyết/chỉ số/ngày quyết định; Sau này không hứa ngày. Điều kiện dừng, lịch 30/60/90, rà soát theo sự kiện và khám nghiệm trước phải trỏ nhất quán về cùng các cổng/rủi ro.
- **NV5:** viết 5 ô ngắn theo kết luận trước và câu trả lời lãnh đạo nhất quán với NV3–NV4; kèm một slide một trang trong định dạng mở được. Không tuyên bố đã có số liệu thật.
- **AI log:** ghi đúng AI đã hỗ trợ soạn nội dung/tính toán và việc người học cần tự rà soát; xác nhận các phép tính bằng script, còn sản phẩm, giả định và nguồn bên ngoài chưa được xác minh vì không có tài liệu gốc.

## Ràng buộc và điểm kiểm tra

- Giữ nguyên tiêu đề, nhãn đầu vào và số cột mà script tự kiểm yêu cầu.
- Không dùng dấu `|` trong nội dung ô bảng; giữ mỗi hàng trên một dòng.
- Ngày 0 là ngày khởi động dự án; mọi mốc ngày 15/20/30/60/90/120 tính từ đó, không phải ngày lịch đã cam kết. Pilot học viên M1 chỉ bắt đầu sau cổng ngày 60 và được đánh giá ngày 90.
- Cổng 0 lỗi dùng cỡ mẫu phù hợp với mức lỗi muốn giới hạn; không diễn đạt 0 lỗi như bằng chứng tuyệt đối.
- Chạy `py scripts/tinh_diem.py --ghi` và `py scripts/kiem_nop_bai.py`; xử lý mọi lỗi, đọc lại cảnh báo và kiểm tra chéo các phép tính/lời hứa.
- Không thể xác minh độ phù hợp pháp lý hoặc chất lượng của tài liệu học tập chưa được cung cấp; giới hạn này phải được nêu trong bài.

## Chưa quyết định bởi người học

- Không cần chọn thêm sản phẩm; người học đã chọn hướng trợ lý học tập Track 1.
- Giả định còn lại do người thực hiện quyết định: kịch bản dùng cho học viên, đơn vị đo là một câu hỏi, quy mô thử nghiệm và các ngưỡng/cost minh họa. Những giả định này phải được gắn nhãn, không mô tả như dữ kiện thực.
