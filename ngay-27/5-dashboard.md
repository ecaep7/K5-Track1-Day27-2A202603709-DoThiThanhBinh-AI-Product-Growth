# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply · app AI ghi biên bản họp cho cá nhân
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Đường giữ chân ngừng rơi sau D30 · XÁM (chưa đợt nào đủ tuần 9; dữ liệu dở dang cho thấy Đợt 1, 2 đã phẳng nhưng Đợt 3 vẫn rơi mạnh, từ 20% ở W4 xuống 13% ở W6)

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Đường giữ chân ngừng rơi sau D30 (đèn bật trước) | Chưa tính được: cần W8, Khối 2 mới tới W7. Dở dang: Đợt 1 W4→W7 = (37 − 35) ÷ 37 ≈ 5,4%; Đợt 2 = (34 − 32) ÷ 34 ≈ 5,9%; Đợt 3 W4→W6 = (20 − 13) ÷ 20 = 35% | ≤ 5,6% / 5,6–8,5% / > 8,5% | TỰ TÍNH | O2 | XÁM |
| BÁO SỚM | L2 | Kích hoạt ngày đầu | 4.080 ÷ 12.000 = 34% ghi xong biên bản ngày đầu (Khối 2 chưa có số "mở đọc"; ngưỡng chưa có mốc) | chưa có mốc | TỰ ĐO | L1, O1 | XÁM |
| BÁO SỚM | L3 | Chi phí AI nhóm dùng nặng ÷ doanh thu mỗi người | 85.000 ÷ 99.000 ≈ 0,86 (Khối 1); top 10% của 610 người trả tiền = 61 người | ≤ 0,29 / 0,29–0,65 / > 0,65 | TỰ TÍNH | G2 | ĐỎ |
| VẬN HÀNH | O1 | Chuyển đổi miễn phí sang trả tiền | 5,1% (Khối 2) | > 8,5% / 5–8,5% / < 5% | NGÀNH | G2 | VÀNG |
| VẬN HÀNH | O2 | Churn tháng của người trả tiền | Chưa tính được: Khối 2 chưa có kỳ gia hạn nào | ≤ 5,6% / 5,6–8,5% / > 8,5% | TỰ TÍNH | G1, G2 | XÁM |
| VẬN HÀNH | O3 | Số biên bản mỗi người trả tiền mỗi tuần | Chưa tính được: Khối 2 không có số biên bản theo người | chưa có mốc | TỰ ĐO | O2 | XÁM |
| KẾT QUẢ | G1 | Giữ chân người trả tiền sau 12 tháng | Chưa tính được: chưa nhóm nào đủ 12 tháng | ≥ 50% / 21–50% / < 21% | TỰ TÍNH · NGÀNH | | XÁM |
| KẾT QUẢ | G2 | LTV/CAC và thời gian hoàn vốn CAC | Hoàn vốn = 420.000 ÷ (99.000 − 28.000) ≈ 5,9 tháng (đạt); LTV/CAC chưa tính được vì chưa có churn | LTV/CAC ≥ 3 và hoàn vốn ≤ 6 tháng / LTV/CAC 2–3 hoặc hoàn vốn 6–12 tháng / LTV/CAC < 2 hoặc hoàn vốn > 12 tháng | TỰ TÍNH · NGÀNH | | XÁM |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 > 8,5% TRONG 2 nhóm tuần liên tiếp VÀ mỗi nhóm ≥ 200 người còn ở lại tuần 5 THÌ đóng băng ngân sách quảng cáo ở mức tuần trước và phỏng vấn 10 người đã rơi KHÔNG THÌ đổ thêm quảng cáo để bù người rơi.
2. ⏹ NẾU L3 > 0,65 TRONG 2 lần đo tuần liên tiếp VÀ top 10% có ≥ 30 người THÌ giới hạn lượng xử lý gói 99.000đ ở mức 64.000đ chi phí AI/tháng, tách gói dùng nặng và dừng tính năng tốn AI mới KHÔNG THÌ tăng giá cho toàn bộ người dùng hay lặng lẽ đổi sang mô hình rẻ hơn.
3. NẾU O1 < 5% TRONG 1 tháng VÀ ≥ 1.000 đăng ký THÌ gọi 10 người hết lượt miễn phí mà không trả tiền và thử 2 màn hình hết lượt trong 2 tuần KHÔNG THÌ tăng lượt miễn phí hay giảm giá.
4. ⏹ NẾU O2 > 8,5% TRONG 2 tháng liên tiếp VÀ ≥ 300 thuê bao đầu tháng THÌ ngừng quảng cáo thu hút người trả tiền mới và gọi 15 người vừa huỷ KHÔNG THÌ gửi mã giảm giá giữ chân hàng loạt.
5. ⏹ NẾU G2 hoàn vốn > 12 tháng hoặc LTV/CAC < 2 TRONG 2 kỳ chốt tháng liên tiếp THÌ cắt 50% ngân sách kênh có CAC cao nhất và dừng mở kênh mới KHÔNG THÌ mở kênh mới để kéo CAC trung bình xuống.

- GUARDRAIL: Khi đẩy O1 lên, churn tháng của nhóm vừa chuyển đổi không được vượt 5,6%; khi giới hạn lượng dùng để kéo L3 xuống (Luật 2), churn tháng của nhóm top 10% không được vượt 8,5%.
- LUẬT CHẠY ĐẦU TIÊN: Luật 2 ⏹, vì L3 = 85.000 ÷ 99.000 ≈ 0,86 vượt ngưỡng đỏ 0,65, và với 610 người trả tiền trong Khối 2 thì nhóm top 10% có 61 người, đủ mẫu ≥ 30; con số 85.000đ là chi phí trung bình cả tháng nên đã phủ hơn 2 lần đo tuần. Các luật khác chưa đủ điều kiện: O1 = 5,1% vẫn trên mức 5% của Luật 3, còn L1, O2, G2 chưa có số đủ khung thời gian.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 · Đường giữ chân ngừng rơi sau D30 | Đợt 1 và Đợt 2 có L1 ≤ 8,5% khi đủ tuần 9 (câu cần trả lời: người dùng thật sự có giữ thói quen ghi biên bản sau tháng đầu không) | File cohort theo tuần W0–W8 của Đợt 1–3, xuất từ log biên bản trong app | FIX: sửa trải nghiệm tuần 2–4 (nhắc trước cuộc họp theo lịch), đo lại với 2 đợt mới |
| Ngày 60 | L3 · Chi phí AI nhóm dùng nặng ÷ doanh thu mỗi người | ≤ 0,65 sau khi áp giới hạn của Luật 2 | Báo cáo chi phí AI theo từng người, ghép hoá đơn nhà cung cấp mô hình với log xử lý 4 tuần gần nhất | PIVOT: đổi cách tính giá từ gói phẳng 99.000đ sang gói theo số cuộc họp hoặc số phút xử lý |
| Ngày 90 | O2 · Churn tháng của người trả tiền | ≤ 8,5% trong 2 kỳ gia hạn liên tiếp | Báo cáo gia hạn và huỷ từ cổng thanh toán của 2 kỳ | KILL: dừng bản B2C trả tiền theo kill criteria bên dưới |

- KILL CRITERIA: Nếu đến ngày 14/03/2027 churn tháng của người trả tiền vẫn trên 8,5% trong 2 kỳ gia hạn liên tiếp, Keeply dừng chi quảng cáo và dừng bán gói 99.000đ cho cá nhân.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · Đường giữ chân ngừng rơi sau D30 | Chờ các đợt đủ tuần 9 (W8) trong log biên bản; Đợt 1 đang ở W7 | 21/12/2026 (Đợt 1), 28/12/2026 (Đợt 3) |
| L2 · Kích hoạt ngày đầu | Gắn sự kiện "mở đọc biên bản" vào app và đo 2 tuần để lấy mốc | 28/12/2026 |
| O2 · Churn tháng của người trả tiền | Một kỳ gia hạn đầy đủ trên cổng thanh toán | 14/01/2027 |
| O3 · Số biên bản mỗi người trả tiền mỗi tuần | Xuất số biên bản tạo xong theo từng người trả tiền và đo 2 tuần để lấy mốc | 28/12/2026 |
| G1 · Giữ chân người trả tiền sau 12 tháng | Chờ nhóm trả tiền đầu tiên đủ 12 tháng; trong lúc chờ, ước từ O2 | 14/12/2027 |
| G2 · LTV/CAC và thời gian hoàn vốn CAC | Phần LTV/CAC cần churn tháng thật từ O2 | 14/01/2027 |
