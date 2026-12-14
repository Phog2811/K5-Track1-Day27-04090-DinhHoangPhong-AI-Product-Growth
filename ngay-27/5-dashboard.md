# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). Tô màu bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md), theo đúng ngưỡng đã commit ở `ee3f408` ("Tram 1-3: mo hinh, chi so, nguong"). Không sửa ngưỡng nào sau khi thấy số.

- Sản phẩm: Keeply · app AI ghi biên bản họp cho cá nhân
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L2 · Giữ chân W4 theo đợt · hiện 20% ở đợt 3, thấp hơn mốc 35,5% là 15,5 điểm % · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Kích hoạt ngày đầu | 4.080 ÷ 12.000 = 34% (gộp cả tháng, chưa tách theo đợt) | chưa có mốc | TỰ ĐO | L2 | XÁM |
| BÁO SỚM | L2 | Giữ chân W4 theo đợt | Đợt 3: W4 20%; mốc = (37 + 34) ÷ 2 = 35,5% → thấp hơn 15,5 điểm %. W5: 16% so với mốc (36 + 33) ÷ 2 = 34,5% → thấp hơn 18,5 điểm % | Xanh: thấp hơn mốc ≤ 2 điểm % · Vàng 2–4 · Đỏ > 4 | TỰ ĐO + TỰ TÍNH | G1 | ĐỎ |
| VẬN HÀNH | O1 | Chuyển đổi miễn phí → trả tiền trong 35 ngày | 5,1% (5,1% × 12.000 ≈ 612, khớp 610 người trả tiền) | Xanh ≥ 5,5% · Vàng 2,1–5,5% · Đỏ < 2,1% | NGÀNH | G2 | VÀNG |
| VẬN HÀNH | O2 | Chi phí AI mỗi người trả tiền | Khối 2 không có hoá đơn mô hình | Xanh ≤ 28.000đ · Vàng 28.001–29.000đ · Đỏ > 29.000đ | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | O3 | Chi phí AI của nhóm dùng nặng ÷ doanh thu mỗi người | Khối 2 không có chi phí theo người (kế hoạch Khối 1: 85.000 ÷ 99.000 ≈ 0,86) | Xanh < 0,3 · Vàng 0,3–0,6 · Đỏ > 0,6 | TỰ TÍNH (mức đèn deck) | O2 | XÁM |
| VẬN HÀNH | O4 | Người miễn phí trên mỗi người trả tiền | 9.000 ÷ 610 ≈ 14,8 | Xanh ≤ 0,4 · Vàng 0,4–4,4 · Đỏ > 4,4 | TỰ TÍNH | G2 | ĐỎ |
| KẾT QUẢ | G1 | Churn người trả tiền mỗi tháng | Khối 2 không có số huỷ gia hạn | Xanh ≤ 5,6% · Vàng 5,6–8,5% · Đỏ > 8,5% | TỰ TÍNH (NGÀNH tham chiếu) | | XÁM |
| KẾT QUẢ | G2 | Thời gian hoàn vốn CAC | 420.000 ÷ (99.000 − 28.000 − 2.500 × 14,754) = 420.000 ÷ 34.115 ≈ 12,3 tháng (O2 lấy theo kế hoạch Khối 1 vì chưa đo) | Xanh ≤ 6 · Vàng 6–7 · Đỏ > 7 tháng | TỰ TÍNH | | ĐỎ |

Đọc nhanh: đợt 3 là đợt vào sau chiến dịch quảng cáo lớn, và đường giữ chân của nó không có sàn (W1 49%, W6 13%, vẫn đang rơi). Trong khi đó đợt 1 và 2 đã phẳng quanh 32–35%. Gói miễn phí đang đè lên kinh tế đơn vị: mỗi người trả tiền gánh khoảng 14,8 người miễn phí, tức 36.885đ/tháng, nên hoàn vốn kéo dài gấp đôi mục tiêu.

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L2 của một đợt thấp hơn mốc hơn 4 điểm % TRONG 2 tuần đo liên tiếp (W4, W5) VÀ đợt ≥ 1.000 người THÌ dừng chiến dịch quảng cáo đã đưa đợt đó vào và gọi 15 người đã ngừng dùng KHÔNG THÌ không tăng ngân sách hay mở kênh quảng cáo mới để bù số đăng ký.
2. ⏹ NẾU O2 > 29.000đ/người trả tiền/tháng TRONG 2 tuần liên tiếp VÀ ≥ 300 tài khoản trả tiền THÌ tắt tạo lại biên bản không giới hạn (còn 2 lần) và chuyển họp dưới 15 phút sang mô hình rẻ hơn KHÔNG THÌ không đổi mô hình rẻ cho mọi cuộc họp và không tăng giá người đang trả tiền.
3. NẾU O3 > 0,6 (> 59.400đ/tháng) TRONG 2 tuần liên tiếp VÀ nhóm 10% ≥ 30 người THÌ giới hạn số phút ghi ở mức chi phí AI 59.400đ/người và tách phần vượt sang gói trên KHÔNG THÌ không khoá tài khoản hay cắt ngang cuộc họp đang ghi của người dùng nặng.
4. ⏹ NẾU O4 > 4,4 TRONG 2 tuần đo liên tiếp VÀ ≥ 300 tài khoản trả tiền THÌ cắt gói miễn phí người mới từ 3 xuống 1 cuộc họp/tháng và dừng nhóm quảng cáo có O1 < 2,1% KHÔNG THÌ không giảm giá 99.000đ hay tặng tháng miễn phí.
5. NẾU O1 < 2,1% TRONG 2 đợt liên tiếp VÀ mỗi đợt ≥ 1.000 người THÌ gọi 15 người dùng hết lượt miễn phí mà không trả tiền và dời màn hình nâng cấp ra sau biên bản thứ 3 KHÔNG THÌ không giảm giá và không mở thêm lượt miễn phí.

- GUARDRAIL: Khi đẩy số đăng ký bằng quảng cáo, L2 của đợt mới không được thấp hơn mốc quá 4 điểm %; khi đẩy O1, O4 không được vượt 4,4 và O2 không được vượt 29.000đ. Vượt thì không tính là thắng.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 ⏹, vì L2 của đợt 3 thấp hơn mốc ở cả W4 (20% so với 35,5%, lệch 15,5 điểm %) lẫn W5 (16% so với 34,5%, lệch 18,5 điểm %), tức là 2 tuần đo liên tiếp, đều quá mức đỏ 4 điểm %. Cỡ đợt: Khối 2 không cho số; 12.000 đăng ký chia 3 đợt ≈ 4.000 người/đợt, nên điều kiện ≥ 1.000 coi là đạt (giả định, kiểm lại bằng bảng đợt). Luật 4 ⏹ cũng đỏ (O4 ≈ 14,8 > 4,4) nhưng Khối 2 mới có 1 lần đo cuối tháng, chưa đủ 2 tuần, nên **chưa** chạy; nếu tuần sau O4 vẫn > 4,4 thì Luật 4 chạy tiếp.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề. Tính từ 14/12/2026.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 (13/01/2027) | O2 · Chi phí AI mỗi người trả tiền | Có số thật của ít nhất 2 tuần, đối soát theo id người dùng, và ≤ 29.000đ/tháng. Câu hỏi cần học: chi phí AI 28.000đ trong kế hoạch có đúng không, khi G2 và O4 hôm nay đều đang tính bằng số giả định | File đối soát hoá đơn nhà cung cấp mô hình với bảng tài khoản trả tiền, 2 tuần | FIX: gắn id người dùng vào mọi lệnh gọi mô hình trong 1 tuần; đã có số mà > 29.000đ thì chạy Luật 2 ⏹ |
| Ngày 60 (12/02/2027) | L2 · Giữ chân W4 theo đợt | 2 đợt liên tiếp đăng ký sau khi dừng chiến dịch (Luật 1) có W4 thấp hơn mốc ≤ 2 điểm %, tức ≥ 33,5% | Bảng đợt xuất từ sự kiện `bien_ban_tao_xong`, lưu một file mỗi tuần | PIVOT: đổi nhóm khách mục tiêu sang người họp ≥ 5 cuộc/tuần (quản lý, tư vấn) và đổi thông điệp quảng cáo theo nhóm đó |
| Ngày 90 (14/03/2027) | G2 · Thời gian hoàn vốn CAC | ≤ 7 tháng, tính bằng chi phí AI thật và số người miễn phí thật của tháng 2/2027 | Bảng tính hoàn vốn từ báo cáo chi quảng cáo, báo cáo cổng thanh toán và hoá đơn mô hình tháng 2/2027 | KILL: dừng toàn bộ quảng cáo trả phí, chỉ phục vụ người đang trả tiền |

- KILL CRITERIA: Nếu đến 14/03/2027 thời gian hoàn vốn G2 vẫn > 7 tháng khi tính bằng chi phí AI thật, dừng hẳn quảng cáo trả phí và mô hình gói miễn phí 3 cuộc họp + gói 99.000đ hiện tại.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · Kích hoạt ngày đầu | Khối 2 chỉ cho 34% gộp cả tháng, chưa có mốc để so; cần tách L1 theo đợt cho 2 đợt kế tiếp rồi lấy làm mốc | 11/01/2027 |
| O2 · Chi phí AI mỗi người trả tiền | Gắn id người dùng vào mỗi lệnh gọi mô hình, đối soát với hoá đơn nhà cung cấp mô hình trong 2 tuần | 28/12/2026 |
| O3 · Chi phí AI của nhóm dùng nặng ÷ doanh thu mỗi người | Cùng dữ liệu của O2, xếp tài khoản trả tiền theo chi phí và lấy 10% trên cùng | 28/12/2026 |
| G1 · Churn người trả tiền mỗi tháng | Khối 2 không có số huỷ gia hạn; xuất báo cáo huỷ gia hạn và gia hạn thất bại của tháng 12/2026 từ cổng thanh toán | 05/01/2027 |
