# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · L1 ⏹
- NẾU: L1 (mức rơi từ tuần 5 đến tuần 9) > 8,5%
- TRONG: 2 nhóm đăng ký theo tuần liên tiếp
- VÀ: mỗi nhóm có ≥ 200 người còn ở lại ở tuần 5
- THÌ: Đóng băng ngân sách quảng cáo ở mức của tuần trước (dừng mọi khoản tăng ngân sách đã lên kế hoạch), và trong tuần đó gọi phỏng vấn 10 người đã rơi giữa tuần 5 và tuần 9 để tìm lý do họ thôi dùng.
- KHÔNG THÌ: Không đổ thêm quảng cáo để lấy người mới bù cho người rơi, vì đổ thêm người vào một cái xô thủng chỉ làm CAC cháy nhanh hơn.

## Luật 2 · L3 ⏹
- NẾU: L3 (chi phí AI của top 10% ÷ doanh thu của chính nhóm đó) > 0,65
- TRONG: 2 lần đo hằng tuần liên tiếp (mỗi lần cộng dồn 4 tuần gần nhất)
- VÀ: nhóm top 10% có ≥ 30 người trả tiền
- THÌ: Giới hạn lượng xử lý của gói 99.000đ ở mức tương ứng 64.000đ chi phí AI mỗi tháng, tách phần dùng vượt mức sang một gói dùng nặng riêng, và dừng phát hành tính năng tốn AI mới cho gói thường cho tới khi L3 về dưới 0,65.
- KHÔNG THÌ: Không tăng giá gói 99.000đ cho toàn bộ người dùng, và không lặng lẽ đổi sang mô hình rẻ hơn cho mọi người, vì 90% người dùng còn lại đang có lãi và sẽ bị phạt thay cho nhóm dùng nặng.

## Luật 3 · O1
- NẾU: O1 (chuyển đổi miễn phí sang trả tiền trong 30 ngày) < 5%
- TRONG: 1 tháng đo
- VÀ: tháng đó có ≥ 1.000 tài khoản đăng ký
- THÌ: Gọi cho 10 người đã dùng hết 3 cuộc họp miễn phí nhưng không trả tiền, và chạy thử 2 phiên bản màn hình hết lượt miễn phí (hiện ngay sau cuộc họp thứ 3) trong 2 tuần.
- KHÔNG THÌ: Không tăng số cuộc họp miễn phí và không giảm giá gói 99.000đ để kéo tỷ lệ lên, vì cả hai làm đẹp con số mà không cho biết vì sao người dùng chưa thấy đáng trả tiền.

## Luật 4 · O2 ⏹
- NẾU: O2 (churn tháng của người trả tiền) > 8,5%
- TRONG: 2 tháng liên tiếp
- VÀ: mỗi tháng có ≥ 300 thuê bao trả tiền đầu tháng
- THÌ: Ngừng các chiến dịch quảng cáo thu hút người trả tiền mới, chuyển ngân sách đó sang gửi khảo sát lý do huỷ và gọi cho 15 người vừa huỷ trong tháng.
- KHÔNG THÌ: Không gửi mã giảm giá giữ chân hàng loạt cho mọi người định huỷ, vì nó chỉ hoãn ngày huỷ và kéo lãi gộp mỗi người xuống dưới 71.000đ.

## Luật 5 · G2 ⏹
- NẾU: G2 cho thấy hoàn vốn CAC > 12 tháng hoặc LTV/CAC < 2
- TRONG: 2 kỳ chốt số liệu tháng liên tiếp
- THÌ: Cắt 50% ngân sách ở kênh quảng cáo có CAC cao nhất, và dừng mở kênh quảng cáo mới cho tới khi hoàn vốn về dưới 12 tháng.
- KHÔNG THÌ: Không mở thêm kênh quảng cáo mới để kéo CAC trung bình xuống khi chưa biết người dùng từ kênh đó ở lại bao lâu.

## Guardrail

- Khi đẩy O1 (chuyển đổi miễn phí sang trả tiền) lên, churn tháng của chính nhóm người vừa chuyển đổi không được vượt 5,6% (mức xanh của O2); vượt thì mức tăng chuyển đổi đó không tính là thắng, vì có thể ta chỉ đang kéo vào người sẽ huỷ sớm.
- Khi giới hạn lượng dùng của nhóm dùng nặng để kéo L3 xuống (Luật 2), churn tháng của nhóm top 10% không được vượt 8,5% (mức đỏ của O2); vượt thì nới giới hạn lại, vì nhóm này thường là người dùng trung thành nhất.
