# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Đường giữ chân ngừng rơi sau D30 (đèn bật trước) | ≤ 5,6% rơi từ tuần 5 đến tuần 9 | 5,6–8,5% | > 8,5% | TỰ TÍNH: xem phép tính L1 | Tuần 5 tới tuần 9 cách nhau khoảng một tháng, nên nhóm đã "ngừng rơi" khi mức rơi trong tháng đó không vượt mức churn tháng tối đa mà mục tiêu LTV/CAC ≥ 3 cho phép. |
| L2 | Kích hoạt ngày đầu | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Deck không có số ngành cho chỉ số này và Khối 1 không có số nào suy ra được tỷ lệ kích hoạt, nên đo 2 tuần lấy mốc rồi đặt xanh là cao hơn mốc 30% như slide gợi ý. |
| L3 | Chi phí AI nhóm dùng nặng ÷ doanh thu mỗi người | ≤ 0,29 | 0,29–0,65 | > 0,65 | TỰ TÍNH: xem phép tính L3 | Xanh là mức mà ngay cả người dùng nặng vẫn hoàn vốn CAC trong 6 tháng như mục tiêu công ty; đỏ là mức mà người đó cần hơn 12 tháng mới hoàn vốn. |
| O1 | Chuyển đổi miễn phí sang trả tiền | > 8,5% | 5–8,5% | < 5% | NGÀNH: RevenueCat 03/2026 (slide "Bộ chỉ số B2C", deck Day 27) · kiểm tra 14/12/2026 | Benchmark đo trên hơn 115.000 app; dưới 5% là thuộc nhóm yếu của ngành, nên phải sửa phễu trước khi đổ thêm tiền quảng cáo. |
| O2 | Churn tháng của người trả tiền | ≤ 5,6% | 5,6–8,5% | > 8,5% | TỰ TÍNH: xem phép tính O2 | Đây là churn tối đa để LTV/CAC còn ≥ 3; vượt 8,5% thì LTV/CAC rơi dưới 2 và mỗi đồng quảng cáo thu về chưa tới 2 đồng lãi gộp. |
| O3 | Số biên bản mỗi người trả tiền mỗi tuần | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Không có số ngành về nhịp họp của người dùng cá nhân, và đặt "ít nhất 1 cuộc mỗi tuần" lúc này chỉ là đoán, nên đo 2 tuần lấy mốc trước. |
| G1 | Giữ chân người trả tiền sau 12 tháng | ≥ 50% | 21–50% | < 21% | TỰ TÍNH: xem phép tính G1 · NGÀNH: RevenueCat 03/2026 (deck Day 27) · kiểm tra 14/12/2026 | Xanh suy từ churn 5,6%/tháng mà mục tiêu LTV/CAC cần, cao hơn hẳn mốc 30% của ngành vì 30% là trung vị chứ không phải đích; đỏ giữ mức 21% của ngành. |
| G2 | LTV/CAC và thời gian hoàn vốn CAC | LTV/CAC ≥ 3 và hoàn vốn ≤ 6 tháng | LTV/CAC 2–3 hoặc hoàn vốn 6–12 tháng | LTV/CAC < 2 hoặc hoàn vốn > 12 tháng | TỰ TÍNH: xem phép tính G2 · NGÀNH: mốc hoàn vốn < 12 tháng trong slide "Bộ chỉ số B2C" (deck Day 27) · kiểm tra 14/12/2026 | Xanh là đúng mục tiêu công ty trong Khối 1; đỏ là khi vượt mốc hoàn vốn 12 tháng của ngành hoặc LTV/CAC dưới 2. |

## Phép tính TỰ TÍNH

Số gốc lấy từ Khối 1 của bài A (Keeply): giá 99.000đ/tháng, chi phí AI trung bình mỗi người trả tiền 28.000đ/tháng, chi phí AI của 10% người trả tiền dùng nặng nhất 85.000đ/tháng, CAC 420.000đ, mục tiêu LTV/CAC ≥ 3 và hoàn vốn CAC ≤ 6 tháng.

### O2

- Lãi gộp mỗi người trả tiền mỗi tháng = 99.000 − 28.000 = 71.000đ
- LTV tối thiểu để LTV/CAC ≥ 3 = 3 × 420.000 = 1.260.000đ
- Số tháng ở lại tối thiểu = 1.260.000 ÷ 71.000 ≈ 17,7 tháng
- Churn tháng tối đa (xanh) = 71.000 ÷ 1.260.000 ≈ 5,6%
- Ngưỡng đỏ, khi LTV/CAC = 2: LTV = 2 × 420.000 = 840.000đ, churn = 71.000 ÷ 840.000 ≈ 8,5%

### L1

- Dùng lại mức churn của O2: lãi gộp tháng = 99.000 − 28.000 = 71.000đ; churn tối đa = 71.000 ÷ 1.260.000 ≈ 5,6%
- Tuần 5 (ngày 29–35) tới tuần 9 (ngày 57–63) cách nhau 28 ngày ≈ 1 tháng
- Vậy xanh khi (% ở lại tuần 5 − % ở lại tuần 9) ÷ % ở lại tuần 5 ≤ 5,6%
- Đỏ khi mức rơi trong tháng đó > 71.000 ÷ 840.000 ≈ 8,5% (tương ứng LTV/CAC < 2)

### L3

- Muốn một người dùng nặng vẫn hoàn vốn CAC trong 6 tháng: lãi gộp tháng ≥ 420.000 ÷ 6 = 70.000đ
- Vậy chi phí AI tối đa = 99.000 − 70.000 = 29.000đ, tỷ lệ = 29.000 ÷ 99.000 ≈ 0,29 (ngưỡng xanh)
- Mức đỏ, khi người dùng nặng cần quá 12 tháng mới hoàn vốn: lãi gộp tháng ≥ 420.000 ÷ 12 = 35.000đ
- Chi phí AI tối đa = 99.000 − 35.000 = 64.000đ, tỷ lệ = 64.000 ÷ 99.000 ≈ 0,65 (ngưỡng đỏ)
- Đối chiếu Khối 1: 85.000 ÷ 99.000 ≈ 0,86, lãi gộp còn 99.000 − 85.000 = 14.000đ, hoàn vốn = 420.000 ÷ 14.000 = 30 tháng

### G1

- Churn tháng tối đa từ O2 ≈ 5,6%, tức mỗi tháng giữ lại 1 − 0,056 = 0,944
- Sau 12 tháng còn lại = 0,944^12 ≈ 0,50 = 50% (giả định churn đều các tháng)
- Vậy muốn đạt LTV/CAC ≥ 3 thì sau 12 tháng phải còn ≥ 50% người trả tiền (ngưỡng xanh)

### G2

- Lãi gộp tháng = 99.000 − 28.000 = 71.000đ
- Hoàn vốn CAC hiện tại = 420.000 ÷ 71.000 ≈ 5,9 tháng, vừa dưới mục tiêu 6 tháng
- LTV/CAC = (71.000 ÷ churn tháng) ÷ 420.000; với churn 5,6%: (71.000 ÷ 0,056) ÷ 420.000 ≈ 3,0
- Xanh = mục tiêu Khối 1 (LTV/CAC ≥ 3, hoàn vốn ≤ 6 tháng); đỏ hoàn vốn > 12 tháng theo mốc của deck, LTV/CAC < 2 theo phép tính O2
