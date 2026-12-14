# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

**Khối 1 dùng trong bài (Bài A · Keeply, [docs/02](../docs/02-bon-de.md#bài-a--keeply-b2c)):** giá 99.000đ/tháng · chi phí AI trung bình mỗi người trả tiền 28.000đ/tháng · chi phí AI của 10% người trả tiền dùng nặng nhất 85.000đ/tháng · chi phí AI mỗi người miễn phí 2.500đ/tháng · CAC 420.000đ mỗi người trả tiền · mục tiêu LTV/CAC ≥ 3, hoàn vốn CAC ≤ 6 tháng.

**Lịch giả định để ghi ngày:** Keeply ra mắt 19/10/2026; mỗi đợt là những người đăng ký trong cùng một tuần (đợt 1 tuần 19/10, đợt 2 tuần 26/10, đợt 3 tuần 02/11). Không có deck Day 27, nên nguồn NGÀNH lấy từ báo cáo công khai của RevenueCat, chính là nguồn deck trích.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Kích hoạt ngày đầu | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026 (tách theo đợt), dự kiến có mốc ngày 11/01/2027 | Không có benchmark kích hoạt ngày đầu cho app ghi biên bản, và Khối 1 không có số nào suy ra được mức này; đặt một con số bây giờ là đoán. |
| L2 | Giữ chân W4 theo đợt | thấp hơn mốc ≤ 2 điểm % (hoặc cao hơn mốc) | thấp hơn mốc 2–4 điểm % | thấp hơn mốc > 4 điểm % | TỰ ĐO: mốc = trung bình W4 của đợt 1 và đợt 2, đo 2 chu kỳ từ 19/10/2026, dự kiến có mốc ngày 30/11/2026 · TỰ TÍNH: biên nhiễu, xem phép tính L2 | Chưa có số tuyệt đối nào đứng được, nên so mỗi đợt mới với hai đợt đầu; 2 và 4 điểm % là 1 và 2 sai số chuẩn, để lệch nằm trong nhiễu thì không bật đỏ. |
| O1 | Chuyển đổi miễn phí → trả tiền trong 35 ngày | ≥ 5,5% | 2,1–5,5% | < 2,1% | NGÀNH: RevenueCat State of Subscription Apps 2026, trung vị download → trả tiền ngày 35 của app freemium 2,1%; RevenueCat 2025 qua bản tóm tắt của RocketShip HQ, phân vị 75 Bắc Mỹ 5,5% · kiểm tra 14/12/2026 | Thấp hơn trung vị freemium là kém hơn nửa số app cùng mô hình; xanh đặt ở phân vị 75 vì O4 cho thấy mỗi người trả tiền gánh được rất ít người miễn phí, nên mức trung vị chưa đủ. |
| O2 | Chi phí AI mỗi người trả tiền | ≤ 28.000đ/tháng | 28.001–29.000đ/tháng | > 29.000đ/tháng | TỰ TÍNH: xem phép tính O2 | 29.000đ là mức trần để hoàn vốn CAC ≤ 6 tháng; vàng chỉ rộng 1.000đ vì kế hoạch chỉ chừa đúng 1.000đ biên an toàn. |
| O3 | Chi phí AI của nhóm dùng nặng ÷ doanh thu mỗi người | < 0,3 | 0,3–0,6 | > 0,6 | TỰ TÍNH: mức đèn của bộ chỉ số B2C (deck Day 27, trang 31; deck ghi dòng này không có chuẩn ngành), quy về giá Keeply, xem phép tính O3 · đổi ngày 14/12/2026, xem AI log | Ở 0,3 người dùng nặng vẫn hoàn vốn CAC trong khoảng 6 tháng như mục tiêu; quá 0,6 thì một người nặng cần hơn 10 tháng mới trả xong CAC. |
| O4 | Người miễn phí trên mỗi người trả tiền | ≤ 0,4 | 0,4–4,4 | > 4,4 | TỰ TÍNH: xem phép tính O4 | Mỗi người miễn phí tốn 2.500đ/tháng do người trả tiền gánh; trên 4,4 người thì hoàn vốn trễ quá 7 tháng. |
| G1 | Churn người trả tiền mỗi tháng | ≤ 5,6% | 5,6–8,5% | > 8,5% | TỰ TÍNH: xem phép tính G1 · NGÀNH (tham chiếu, không làm đích): RevenueCat 2025 qua bản tóm tắt của RocketShip HQ, giữ chân năm đầu của gói tháng trung vị 8,6% · kiểm tra 14/12/2026 | 5,6% là churn cao nhất còn giữ được LTV/CAC ≥ 3; quá 8,5% thì LTV/CAC < 2, nghĩa là thêm quảng cáo là đốt tiền. |
| G2 | Thời gian hoàn vốn CAC | ≤ 6 tháng | 6–7 tháng | > 7 tháng | TỰ TÍNH: xem phép tính G2 | 6 tháng là mục tiêu của công ty; quá 7 tháng thì mỗi đợt quảng cáo giam vốn lâu hơn kế hoạch khoảng 17%. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`, suy ngược từ Khối 1 của Bài A. Mọi phép tính đã bấm lại bằng máy (Python).

### L2

Biên nhiễu khi so một đợt với mốc (chỉ dùng cỡ mẫu, chưa dùng số giữ chân nào):
- Lấy p = 50%, mức làm sai số chuẩn lớn nhất, để không phải đoán mốc trước khi có số.
- Một đợt n = 1.000 người: phương sai = 0,5 × 0,5 ÷ 1.000 = 0,00025
- Mốc là trung bình hai đợt, khoảng 2.000 người: phương sai = 0,5 × 0,5 ÷ 2.000 = 0,000125
- Sai số chuẩn của chênh lệch = √(0,00025 + 0,000125) = √0,000375 ≈ 0,0194 ≈ 1,9 điểm %
- 1 sai số chuẩn ≈ 1,9 ≈ 2 điểm % → ranh giới Xanh / Vàng
- 2 sai số chuẩn ≈ 2 × 1,94 ≈ 3,9 ≈ 4 điểm % → ranh giới Đỏ: lệch hơn mức này thì gần như chắc (khoảng 95%) không phải nhiễu
- Đợt nhỏ hơn 1.000 người thì sai số chuẩn lớn hơn, nên luật 1 yêu cầu đợt ≥ 1.000 người.

### O2

- Hoàn vốn = CAC ÷ lãi gộp mỗi tháng ≤ 6 tháng → lãi gộp ≥ 420.000 ÷ 6 = 70.000đ/tháng
- Chi phí AI tối đa = 99.000 − 70.000 = 29.000đ/tháng → trên mức này là Đỏ
- Kế hoạch Khối 1: 28.000đ → biên an toàn = 29.000 − 28.000 = 1.000đ ≈ 3,6% của 28.000đ
- Xanh ≤ 28.000đ (đúng kế hoạch), Vàng 28.001–29.000đ (đã ăn vào biên an toàn), Đỏ > 29.000đ (trễ mục tiêu hoàn vốn)
- Phép tính này chưa trừ chi phí người miễn phí; phần đó do O4 bắt.

### O3

Ngưỡng đổi ngày 14/12/2026 theo mức đèn của deck Day 27 (trang 31). Bản cũ (đỏ > 95.000đ) đã commit ở `ee3f408`; lý do đổi ghi trong AI log. O3 đang XÁM nên việc đổi không làm đổi màu nào.
- Doanh thu mỗi người trả tiền = 99.000đ/tháng
- Xanh < 0,3 → chi phí AI nhóm nặng < 0,3 × 99.000 = 29.700đ → lãi gộp > 99.000 − 29.700 = 69.300đ → hoàn vốn < 420.000 ÷ 69.300 ≈ 6,1 tháng (sát mục tiêu 6 tháng)
- Đỏ > 0,6 → chi phí AI nhóm nặng > 0,6 × 99.000 = 59.400đ → lãi gộp < 99.000 − 59.400 = 39.600đ → hoàn vốn > 420.000 ÷ 39.600 ≈ 10,6 tháng
- Số kế hoạch Khối 1: 85.000 ÷ 99.000 ≈ 0,86 → đã Đỏ ngay từ kế hoạch: người dùng nặng của Keeply chỉ để lại 14.000đ lãi gộp mỗi tháng, cần 420.000 ÷ 14.000 = 30 tháng mới hoàn vốn.

### O4

Gọi R là số người miễn phí trên mỗi người trả tiền; mỗi người miễn phí tốn 2.500đ/tháng.
- Lãi gộp mỗi người trả tiền sau khi gánh người miễn phí = 99.000 − 28.000 − 2.500 × R = 71.000 − 2.500 × R
- Hoàn vốn ≤ 6 tháng → 71.000 − 2.500 × R ≥ 70.000 → R ≤ 1.000 ÷ 2.500 = 0,4 → Xanh
- Hoàn vốn ≤ 7 tháng → 71.000 − 2.500 × R ≥ 420.000 ÷ 7 = 60.000 → R ≤ 11.000 ÷ 2.500 = 4,4 → Vàng tới 4,4; trên 4,4 là Đỏ
- Hệ quả: với gói miễn phí 3 cuộc họp, mục tiêu hoàn vốn 6 tháng gần như không đạt nếu mỗi người trả tiền kéo theo hơn 0,4 người miễn phí còn hoạt động.

### G1

- Lãi gộp mỗi người trả tiền mỗi tháng = 99.000 − 28.000 = 71.000đ
- LTV/CAC ≥ 3 → LTV ≥ 3 × 420.000 = 1.260.000đ
- Thời gian ở lại tối thiểu = 1.260.000 ÷ 71.000 ≈ 17,7 tháng
- Churn tối đa = 1 ÷ 17,7 ≈ 0,056 = 5,6%/tháng → Xanh
- LTV/CAC = 2 → LTV = 2 × 420.000 = 840.000đ → ở lại 840.000 ÷ 71.000 ≈ 11,8 tháng → churn ≈ 1 ÷ 11,8 ≈ 8,5%/tháng → trên mức này là Đỏ
- Đối chiếu NGÀNH: giữ chân năm đầu của gói tháng trung vị 8,6% → churn bình quân = 1 − 0,086^(1/12) ≈ 1 − 0,815 = 18,5%/tháng → LTV ≈ 71.000 ÷ 0,185 ≈ 384.000đ < CAC 420.000đ. Một app ở mức trung vị ngành sẽ đỏ đậm: benchmark là tham chiếu, không phải đích.
- Phép tính lạc quan vì chưa trừ chi phí người miễn phí (O4).

### G2

- G2 = CAC ÷ (99.000 − O2 − 2.500 × O4)
- Theo kế hoạch Khối 1, chưa tính người miễn phí: 420.000 ÷ (99.000 − 28.000) = 420.000 ÷ 71.000 ≈ 5,9 tháng → vừa dưới mục tiêu 6 tháng
- Xanh ≤ 6 tháng (mục tiêu công ty)
- Đỏ > 7 tháng ↔ lãi gộp < 420.000 ÷ 7 = 60.000đ, tức O2 + 2.500 × O4 > 99.000 − 60.000 = 39.000đ
- Trễ 1 tháng so với 6 tháng = 1 ÷ 6 ≈ 17% thời gian giam vốn thêm cho mỗi đợt quảng cáo: chịu được trong một chu kỳ, quá mức đó thì không.
