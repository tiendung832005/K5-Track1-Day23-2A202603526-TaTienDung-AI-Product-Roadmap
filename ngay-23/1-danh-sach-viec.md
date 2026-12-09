# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Mọi mốc ngày tính từ ngày khởi động dự án (ngày 0). Pilot học viên M1 chỉ bắt đầu sau khi qua cổng ngày 60. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Kiểm kê tài liệu môn học và quyền sử dụng cho nhóm phụ trách nội dung | Chỉ đưa nguồn được phép dùng vào kho kiến thức | Ta tin rằng ghi nhận chủ sở hữu và quyền sử dụng của từng tài liệu sẽ ngăn trợ lý dùng nguồn chưa được phép | 100% tài liệu đưa vào chỉ mục có chủ sở hữu và căn cứ sử dụng trước ngày 15 |
| 2 | Xây bộ đề 200 câu hỏi có đáp án cho người học Track 1 | Đo được chất lượng trước khi thử với học viên | Ta tin rằng bộ câu hỏi chuẩn có hai người chấm sẽ giúp phát hiện câu trả lời sai trước khi mở thử nghiệm | Hai người chấm đồng thuận ≥ 90% trên 200 câu trước ngày 30 |
| 3 | Phân loại rủi ro và luồng dữ liệu cho học viên, người phụ trách môn | Không đưa dữ liệu cá nhân vào thử nghiệm và biết ai chịu trách nhiệm | Ta tin rằng lập bản đồ luồng dữ liệu và rủi ro sẽ giúp giới hạn thử nghiệm ở nội dung học tập an toàn | Phân loại 100% luồng dữ liệu và 0 trường dữ liệu cá nhân trong thử nghiệm trước ngày 20 |
| 4 | Trả lời câu hỏi học tập có dẫn nguồn cho học viên Track 1 | Giảm thời gian tìm câu trả lời mà vẫn kiểm tra được căn cứ | Ta tin rằng truy xuất từ tài liệu môn học được phép dùng sẽ giúp học viên nhận câu trả lời đúng và kiểm chứng được | ≥ 90% câu trả lời đúng và có nguồn trên 200 câu hỏi có thể trả lời trước ngày 60 |
| 5 | Từ chối hoặc chuyển người khi học viên hỏi ngoài tài liệu | Tránh bịa câu trả lời khi thiếu căn cứ | Ta tin rằng quy tắc từ chối và chuyển người sẽ giảm câu trả lời không có căn cứ | Từ chối/chuyển đúng ≥ 95% trên 100 câu không thể trả lời trước ngày 60 |
| 6 | Ghi nhật ký phiên bản và nguồn cho nhóm vận hành | Có thể truy vết lỗi mà không lưu nội dung cá nhân thô | Ta tin rằng nhật ký tối thiểu về nguồn và phiên bản sẽ giúp nhóm điều tra lỗi mà vẫn hạn chế dữ liệu nhạy cảm | 100% câu trả lời thử nghiệm có mã nguồn và phiên bản mô hình, 0 nội dung cá nhân thô, trước ngày 60 |
| 7 | Thử trợ lý với học viên Track 1 có người giám sát | Xác nhận giá trị học tập trước khi mở rộng | Ta tin rằng thử nghiệm nhỏ có người duyệt sẽ cho biết câu trả lời có hữu ích trong việc học hay không | ≥ 85% câu trả lời đúng và có nguồn trên ≥ 300 câu hỏi của ≥ 30 học viên trước ngày 90 |
| 8 | Gợi ý kế hoạch ôn tập cá nhân hóa cho học viên tự nguyện tham gia | Tăng tỷ lệ hoàn thành buổi ôn tập mà vẫn tôn trọng quyền riêng tư | Ta tin rằng kế hoạch dựa trên tiến độ học tập có đồng ý sẽ tăng ≥ 10% số buổi ôn hoàn thành so với nhóm đối chiếu | Chỉ thử khi 100% lịch sử có ghi nhận đồng ý và quy tắc lưu giữ được duyệt; mục tiêu tăng ≥ 10% trên ≥ 20 học viên tự nguyện trước ngày 90 |
| 9 | | | | |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 4 | 4 | 0,5 | 2 | 0,2 | 0,2 | 0,1 | 2,28 | 3 | Tự làm | Cần xác minh quyền nguồn trước khi lập chỉ mục; rủi ro bị nuốt thấp vì đây là kiểm soát theo tài liệu được phép dùng |
| 2 | 4 | 5 | 0,5 | 1 | 0,2 | 0,2 | 0,2 | 5,40 | 1 | Tự làm | Là điều kiện để đo các việc AI; công sức thấp và tác động cao, nhưng độ sẵn sàng còn thấp vì chưa có bộ đề |
| 3 | 4 | 4 | 0,5 | 2 | 0,1 | 0,1 | 0,1 | 2,09 | 5 | Tự làm | Phải phân loại dữ liệu trước pilot; điểm sẵn sàng thấp phản ánh chưa có bản đồ luồng hay đánh giá |
| 4 | 5 | 5 | 0,5 | 4 | 0,2 | 0,2 | 0,8 | 1,13 | 7 | Tự làm | Rủi ro bị mô hình nền làm thay cao với RAG chung; tự làm phần nguồn môn học, quyền sử dụng và kiểm chứng riêng |
| 5 | 5 | 5 | 0,5 | 2 | 0,2 | 0,2 | 0,5 | 2,81 | 2 | Tự làm | Từ chối đúng là hàng rào chất lượng cần kiểm soát; chưa có bộ câu hỏi không thể trả lời để xác nhận |
| 6 | 4 | 4 | 0,5 | 2 | 0,2 | 0,2 | 0,2 | 2,16 | 4 | Tự làm | Nhật ký nguồn và phiên bản cần khớp quy trình vận hành riêng; chỉ ghi metadata tối thiểu để giảm rủi ro dữ liệu |
| 7 | 3 | 4 | 0,5 | 3 | 0,2 | 0,2 | 0,4 | 0,96 | 8 | Tự làm | Pilot nhỏ kiểm tra giá trị với người học; giới hạn quy mô đến khi qua cổng chất lượng và an toàn |
| 8 | 4 | 4 | 0,5 | 2 | 0,1 | 0,1 | 0,8 | 1,32 | 6 | Chờ | Chưa có cơ chế đồng ý hay dữ liệu được phép; xem lại ngày 90, chỉ thử nếu có đồng ý và quy tắc lưu giữ |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: Việc #2 xây bộ đề xếp hạng 1 (Điểm 5,40) vì tác động 5, công sức 1 và rủi ro bị nuốt 0,2; bộ đề là điều kiện để xác nhận các câu trả lời khác. Tự tin chỉ 0,5 và sẵn sàng dữ liệu/đánh giá đều 0,2 nên đây là ưu tiên tạo bằng chứng, không phải khẳng định chất lượng đã đạt.
