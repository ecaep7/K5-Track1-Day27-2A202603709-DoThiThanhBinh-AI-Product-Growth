# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

Công cụ: Claude (claude.ai). Tôi chọn bài A sau khi hỏi Claude bài A hay B dễ làm hơn, rồi nhờ Claude viết nháp các trạm. Tôi đọc lại từng phần, tự bấm lại các phép tính và chạy `scripts/kiem_nop_bai.py` sau mỗi trạm.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài A · Keeply | Tôi quyết, AI so sánh A với B | AI nói A ít biến số hơn và ngưỡng TỰ TÍNH suy thẳng từ LTV/CAC; tôi chọn A |
| Trạm 1: ba câu hỏi, câu chốt B2C | AI viết nháp, tôi đọc lại | Đối chiếu đề bài A: khách cá nhân tự cài, tự trả, không trung gian; script Trạm 1 ✓ |
| Trạm 1: bảng bộ chỉ số | AI viết nháp | Bản nháp đầu của AI có 10 chỉ số tự nghĩ ra, không lấy từ deck; tôi từ chối, gửi ảnh slide "Bộ chỉ số B2C" để AI làm lại đúng 6 chỉ số của slide (tách dòng cuối thành hoàn vốn và LTV/CAC) |
| Trạm 2: chọn 8 chỉ số và thẻ đèn | AI viết nháp, tôi quyết | Giữ việc chuyển "sau 12 tháng còn bao nhiêu người trả tiền" từ tầng vận hành (như slide) xuống tầng kết quả, vì phải chờ 12 tháng mới có số; script Trạm 2 ✓ |
| Trạm 3: ngưỡng TỰ TÍNH (O2, L1, L3, G1, G2) | Tôi tự tính | Tự tính: 99.000 − 28.000 = 71.000; 71.000 ÷ 1.260.000 ≈ 5,6%; 71.000 ÷ 840.000 ≈ 8,5%; (99.000 − 70.000) ÷ 99.000 ≈ 0,29; 64.000 ÷ 99.000 ≈ 0,65; 0,944^12 ≈ 0,50. Khớp với bài |
| Trạm 3: định nghĩa L1 | AI đề xuất sửa, tôi đồng ý | Đổi L1 từ chênh lệch điểm % sang % rơi so với tuần 5, để so được với churn tháng và có ngưỡng TỰ TÍNH |
| Trạm 3: ngưỡng xanh của G1 | AI đề xuất, tôi quyết | Không lấy mốc 30% của RevenueCat làm xanh vì đó là trung vị ngành chứ không phải đích; dùng 50% suy từ churn 5,6%, giữ 21% của ngành làm mức đỏ |
| Trạm 4: 5 luật và guardrail | AI viết nháp, tôi đọc lại | Kiểm mỗi vế THÌ bắt đầu bằng động từ và không dùng "xem xét"; mức 64.000đ ở Luật 2 khớp ngưỡng đỏ 0,65 × 99.000 của L3; script Trạm 4 ✓ |
| Trạm 5: tô màu bằng Khối 2 | AI tô màu, tôi kiểm theo ngưỡng đã commit | Không tô L1 bằng số dở dang (Khối 2 chỉ tới W7, định nghĩa cần W8) nên để XÁM; tự tính lại O1 = 5,1% → VÀNG, L3 = 85.000 ÷ 99.000 ≈ 0,86 → ĐỎ |
| Trạm 5: luật chạy đầu tiên, cổng, kill criteria | AI viết nháp, tôi quyết | Kiểm Luật 2 đủ cả mẫu (61 người ≥ 30) lẫn ngưỡng; Luật 3 chưa chạy vì 5,1% > 5%; cổng ngày 30 là cổng học, không có mục tiêu doanh thu |
