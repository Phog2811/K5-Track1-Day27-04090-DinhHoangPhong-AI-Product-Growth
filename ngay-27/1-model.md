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

Repo không có deck Day 27, nên bảng dưới đây **không chép từ slide "Bộ chỉ số B2C"**. Bảng dựng từ thuật ngữ trong [docs/01](../docs/01-overview.md) (kích hoạt, giữ chân theo đợt, nhịp dùng tự nhiên, nhóm dùng nặng, chi phí AI) cộng với các chỉ số B2C chuẩn mà Khối 1 dùng tới (CAC, hoàn vốn, LTV/CAC). Có deck thì đối chiếu lại và thêm dòng còn thiếu. Bảng viết khi **chưa mở Khối 2**: cột 3 trả lời "số này nằm ở hệ thống nào của Keeply".

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Kích hoạt ngày đầu (ghi xong biên bản đầu tiên trong 24 giờ) | Đo được hôm nay | Bảng sự kiện của app: sự kiện `dang_ky` và `bien_ban_tao_xong`, nối theo id tài khoản |
| Giữ chân theo đợt tuần (W1 … W8) | Đo được hôm nay | Bảng sự kiện của app, nhóm tài khoản theo tuần đăng ký, đếm người còn tạo biên bản ở mỗi tuần |
| Nhịp dùng tự nhiên (% cuộc họp thật của người dùng được Keeply ghi) | Chưa biết cách đo | Keeply chỉ thấy cuộc họp được ghi, không thấy cuộc họp bị bỏ qua. Muốn có mẫu số phải đọc lịch của người dùng, mà quyền đó chưa có và chưa biết người dùng có chịu cấp không |
| Số biên bản mỗi người mỗi tuần | Đo được hôm nay | Bảng sự kiện của app, đếm `bien_ban_tao_xong` theo người theo tuần |
| Chuyển đổi miễn phí → trả tiền | Đo được hôm nay | Báo cáo của cổng thanh toán trong app (App Store / Google Play) nối với id tài khoản và ngày đăng ký |
| Churn người trả tiền mỗi tháng | Chưa đo được, làm được trong 2 tuần | Cần chờ đợt người trả tiền đầu tiên qua kỳ gia hạn, rồi xuất báo cáo huỷ gia hạn từ cổng thanh toán |
| LTV/CAC | Chưa biết cách đo | LTV cần đường churn của ít nhất 3 kỳ gia hạn. Trước đó LTV chỉ là giả định từ Khối 1, không phải số đo |
| CAC mỗi người trả tiền | Đo được hôm nay | Khối 1: 420.000đ; chi quảng cáo lấy từ báo cáo tài khoản quảng cáo, chia cho người trả tiền mới cùng kỳ |
| Thời gian hoàn vốn CAC | Đo được hôm nay | Tính từ CAC và lãi gộp mỗi người trả tiền trong Khối 1 (giá 99.000đ, chi phí AI 28.000đ) |
| Chi phí AI mỗi người trả tiền | Chưa đo được, làm được trong 2 tuần | Hôm nay chỉ có trung bình 28.000đ của Khối 1. Cần gắn id người dùng vào mỗi lệnh gọi mô hình rồi đối soát với hoá đơn nhà cung cấp mô hình |
| Chi phí AI của 10% người trả tiền dùng nặng nhất | Chưa đo được, làm được trong 2 tuần | Cùng việc gắn id như dòng trên, rồi xếp người trả tiền theo chi phí và lấy 10% trên cùng |
| Số người miễn phí trên mỗi người trả tiền | Đo được hôm nay | Bảng tài khoản: đếm tài khoản miễn phí còn hoạt động và tài khoản trả tiền còn hiệu lực |
| Lan truyền qua biên bản chia sẻ (người cài app vì nhận được biên bản) | Chưa biết cách đo | Link chia sẻ biên bản chưa gắn mã giới thiệu, nên không biết ai cài app vì thấy biên bản của người khác |
| Doanh thu định kỳ hằng tháng (MRR) | Đo được hôm nay | Báo cáo doanh thu của cổng thanh toán trong app |
