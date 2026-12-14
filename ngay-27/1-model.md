# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Người dùng cá nhân tự đăng ký gói tháng 99.000đ và tự thanh toán bằng thẻ hoặc ví của chính mình. Người dùng gói miễn phí (3 cuộc họp/tháng) hiện chưa trả đồng nào.
- Ai dùng: Chính người trả tiền: họ tự mở app để ghi và đọc biên bản các cuộc họp của mình. Ngoài ra có nhóm dùng gói miễn phí. Người trả tiền và người dùng là cùng một người.
- Chạm người dùng cuối: Không có trung gian. Người dùng tự cài app Keeply, tự tạo tài khoản, tự trả tiền, nên Keeply thấy trực tiếp dữ liệu dùng và dữ liệu thanh toán, và tên Keeply hiện ngay trước mặt họ.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì hôm nay người trả tiền là cá nhân tự mua gói 99.000đ/tháng, cũng chính họ là người dùng app để ghi biên bản họp, và Keeply chạm họ trực tiếp qua app của mình, không qua bên trung gian nào.

## Bộ chỉ số của mô hình: đo được hay chưa

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Sau 30 ngày, tỷ lệ người ở lại đã ngừng rơi chưa (đèn bật trước) | Chưa đo được, làm được trong 2 tuần | App đã đếm số cuộc họp của từng người (để giới hạn gói miễn phí 3 cuộc/tháng), nên dữ liệu có sẵn. Cần dựng bảng cohort theo tuần đăng ký từ log này; muốn kết luận "ngừng rơi" thì nhóm đầu phải đủ 60 ngày |
| % người mới làm được một việc có ích ngay ngày đầu | Chưa đo được, làm được trong 2 tuần | Cần chốt định nghĩa "việc có ích" (biên bản đầu tiên được tạo xong và người dùng mở ra đọc), rồi gắn sự kiện "mở biên bản" vào bảng sự kiện của app |
| Tiền AI của nhóm dùng nặng ÷ doanh thu mỗi người | Đo được hôm nay | Khối 1: 85.000đ / 99.000đ. Theo dõi hằng tháng bằng hoá đơn nhà cung cấp mô hình, chia theo log xử lý của từng người dùng |
| % người dùng thử chuyển sang trả tiền | Đo được hôm nay | Ghép bảng tài khoản của app (người dùng miễn phí) với giao dịch trên cổng thanh toán |
| Sau 12 tháng còn bao nhiêu người trả tiền | Chưa biết cách đo | Chưa có nhóm người trả tiền nào đủ 12 tháng. Trong lúc chờ chỉ ước được từ churn tháng trên cổng thanh toán, nhưng đó là ước tính chứ chưa phải số đo thật |
| Thời gian hoàn vốn CAC | Đo được hôm nay | Tính từ Khối 1: CAC 420.000đ chia lãi gộp tháng mỗi người trả tiền (giá 99.000đ trừ chi phí AI 28.000đ) |
| LTV / CAC | Chưa biết cách đo | CAC có trong Khối 1 (420.000đ), nhưng LTV cần biết người trả tiền ở lại bao lâu, mà chưa có đủ dữ liệu giữ chân thật |

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| <!-- TODO: tên chỉ số trong deck --> | <!-- TODO --> | <!-- TODO --> |
| | | |
| | | |
| | | |
| | | |
| | | |
