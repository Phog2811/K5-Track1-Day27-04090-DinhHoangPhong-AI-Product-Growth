# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Một cá nhân tự bấm thanh toán gói 99.000đ/tháng ngay trong app Keeply (Khối 1). Không có công ty nào ký hợp đồng, không có đối tác chia doanh thu; kho ứng dụng chỉ thu hộ, không quyết định ai mua.
- Ai dùng: Chính người trả tiền: họ tự cài app, tự bật ghi cho cuộc họp của mình và tự đọc biên bản. Người dùng miễn phí (3 cuộc họp/tháng) cũng là cá nhân tự cài. Người trả tiền và người dùng là một.
- Chạm người dùng cuối: Không có trung gian. Keeply chạm người dùng trực tiếp qua app mang tên Keeply: mọi sự kiện (đăng ký, ghi họp, tạo biên bản, nâng cấp, huỷ) về thẳng hệ thống của Keeply. Người dự họp nhận biên bản được chia sẻ không phải người dùng, cũng không phải bên trung gian.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì tiền đến từ chính cá nhân tự bấm trả 99.000đ/tháng trong app, người dùng hằng ngày cũng là người đó, và Keeply chạm họ trực tiếp qua app mang thương hiệu Keeply mà không qua doanh nghiệp hay đối tác nào.

## Bộ chỉ số của mô hình: đo được hay chưa

Sáu dòng đầu chép đúng slide **"Bộ chỉ số B2C"** (deck Day 27, trang 31). Lúc làm Trạm 1 chưa có deck, nên bảng ban đầu dựng từ thuật ngữ trong [docs/01](../docs/01-overview.md). Ngày 14/12/2026 lấy được deck, bổ sung đủ 6 chỉ số của slide và giữ các dòng cũ ở dưới. Bảng viết theo góc nhìn **chưa mở Khối 2**: cột 3 trả lời "số này nằm ở hệ thống nào của Keeply".

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Deck ★ · Sau 30 ngày, tỷ lệ người ở lại đã ngừng rơi chưa | Đo được hôm nay | Bảng sự kiện của app, nhóm tài khoản theo tuần đăng ký, vẽ đường giữ chân tới D30–D60 (bài dùng bản theo tuần: L2) |
| Deck · % người mới làm được một việc có ích ngay ngày đầu | Đo được hôm nay | Bảng sự kiện của app: `dang_ky` nối với `bien_ban_tao_xong` trong 24 giờ (bài dùng: L1) |
| Deck · Tiền AI của nhóm dùng nặng ÷ doanh thu mỗi người | Chưa đo được, làm được trong 2 tuần | Cần gắn id người dùng vào mỗi lệnh gọi mô hình rồi đối soát với hoá đơn nhà cung cấp mô hình. Hôm nay chỉ có số kế hoạch Khối 1: 85.000 ÷ 99.000 ≈ 0,86, đã vượt mức đỏ 0,6 của deck (bài dùng: O3) |
| Deck · % người dùng thử chuyển sang trả tiền | Đo được hôm nay | Báo cáo của cổng thanh toán trong app nối với id tài khoản và ngày đăng ký (bài dùng: O1) |
| Deck · Sau 12 tháng còn bao nhiêu người trả tiền | Chưa biết cách đo | Keeply mới ra mắt, phải chờ đủ 12 tháng mới có số thật; trước đó chỉ suy được từ churn tháng (G1), mà suy như vậy là giả định đường churn không đổi |
| Deck · LTV/CAC | Chưa biết cách đo | LTV cần đường churn của ít nhất 3 kỳ gia hạn. Trước đó LTV chỉ là giả định từ Khối 1, không phải số đo |
| Deck · Thời gian hoàn vốn CAC | Đo được hôm nay | Tính từ CAC và lãi gộp mỗi người trả tiền trong Khối 1 (giá 99.000đ, chi phí AI 28.000đ) (bài dùng: G2) |
| Nhịp dùng tự nhiên (% cuộc họp thật của người dùng được Keeply ghi) | Chưa biết cách đo | Keeply chỉ thấy cuộc họp được ghi, không thấy cuộc họp bị bỏ qua. Muốn có mẫu số phải đọc lịch của người dùng, mà quyền đó chưa có và chưa biết người dùng có chịu cấp không |
| Số biên bản mỗi người mỗi tuần | Đo được hôm nay | Bảng sự kiện của app, đếm `bien_ban_tao_xong` theo người theo tuần |
| Churn người trả tiền mỗi tháng | Chưa đo được, làm được trong 2 tuần | Cần chờ đợt người trả tiền đầu tiên qua kỳ gia hạn, rồi xuất báo cáo huỷ gia hạn từ cổng thanh toán |
| CAC mỗi người trả tiền | Đo được hôm nay | Khối 1: 420.000đ; chi quảng cáo lấy từ báo cáo tài khoản quảng cáo, chia cho người trả tiền mới cùng kỳ |
| Chi phí AI mỗi người trả tiền | Chưa đo được, làm được trong 2 tuần | Hôm nay chỉ có trung bình 28.000đ của Khối 1. Cần gắn id người dùng vào mỗi lệnh gọi mô hình rồi đối soát với hoá đơn nhà cung cấp mô hình |
| Số người miễn phí trên mỗi người trả tiền | Đo được hôm nay | Bảng tài khoản: đếm tài khoản miễn phí còn hoạt động và tài khoản trả tiền còn hiệu lực |
| Lan truyền qua biên bản chia sẻ (người cài app vì nhận được biên bản) | Chưa biết cách đo | Link chia sẻ biên bản chưa gắn mã giới thiệu, nên không biết ai cài app vì thấy biên bản của người khác |
| Doanh thu định kỳ hằng tháng (MRR) | Đo được hôm nay | Báo cáo doanh thu của cổng thanh toán trong app |

## Đối chiếu với mức đèn trong deck (thêm 14/12/2026, sau commit ngưỡng)

Ngưỡng đã commit ở `ee3f408` **giữ nguyên**: đổi ngưỡng sau khi thấy số tháng đầu là đặt lại đích sau khi bắn. Đối chiếu dưới đây chỉ để coach thấy chỗ bài lệch deck và vì sao.

- **Chuyển đổi trả tiền (O1):** deck đặt > 8,5% / 5–8,5% / < 5% cho "dùng thử → trả tiền" (RevenueCat 03/2026, app có AI). Bài đặt ≥ 5,5% / 2,1–5,5% / < 2,1% theo số "tải app → trả tiền" của app freemium, một định nghĩa khác. Số Khối 2 là 5,1%, tô theo cả hai thang đều ra VÀNG.
- **Kích hoạt ngày đầu (L1):** deck đặt xanh khi cao hơn mốc 30%. Bài để TỰ ĐO, chưa có mốc. Theo mức của deck, 34% của Khối 2 sẽ là XANH; dashboard vẫn để XÁM theo ngưỡng đã commit.
- **Nhóm dùng nặng (O3):** deck đo tỷ lệ tiền AI ÷ doanh thu, đỏ khi > 0,6 (tức > 59.400đ với giá 99.000đ). Bài đo bằng đồng, đỏ khi > 95.000đ, suy từ trần hoàn vốn. Thang của deck chặt hơn: ngay số kế hoạch 85.000đ của Khối 1 đã là đỏ theo deck. Đây là chỗ ngưỡng của bài lỏng nhất, nên sửa ở chu kỳ đặt ngưỡng sau.
- **Đèn bật trước:** deck chọn hình dạng đường giữ chân sau D30 (ngừng rơi hay chưa); bài chọn L2 (giữ chân W4 so với mốc), cùng một đèn. Đợt 3 trong Khối 2 tới W6 vẫn rơi (W4 20%, W5 16%, W6 13%), nên theo deck cũng là đèn xấu.
