# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

Phản xạ sai hay gặp của B2C là **đổ thêm quảng cáo** để bù số. Năm luật dưới đây chặn phản xạ đó, cùng hai phản xạ thứ hai của một app trả phí theo tháng: **giảm giá** và **hạ chất lượng cho mọi người**. Ngưỡng lấy từ [`3-thresholds.md`](3-thresholds.md).

## Luật 1 · L2 ⏹
- NẾU: L2 (giữ chân W4) của một đợt thấp hơn mốc hơn 4 điểm %
- TRONG: 2 tuần đo liên tiếp của cùng đợt đó (W4 và W5, mỗi tuần so với mốc của đúng tuần đó)
- VÀ: đợt có ≥ 1.000 người đăng ký (dưới mức này sai số chuẩn lớn hơn 2 điểm %)
- THÌ: Dừng ngay chiến dịch quảng cáo đã đưa đợt đó vào, đưa ngân sách tuần tới của chiến dịch về 0; gọi 15 người của đợt đó đã ngừng ghi họp để hỏi họ cài app vì đâu và vì sao ngừng; chỉ chạy lại quảng cáo khi một đợt mới về lại vùng xanh.
- KHÔNG THÌ: Không tăng ngân sách quảng cáo, không mở kênh quảng cáo mới để bù số đăng ký: thêm người vào một cái xô thủng chỉ làm đường giữ chân tụt thêm.

## Luật 2 · O2 ⏹
- NẾU: O2 (chi phí AI mỗi người trả tiền, quy ra tháng) > 29.000đ
- TRONG: 2 tuần liên tiếp
- VÀ: ≥ 300 tài khoản trả tiền còn hiệu lực (ít hơn thì vài người nặng làm lệch trung bình)
- THÌ: Tắt tính năng "tạo lại biên bản" không giới hạn (mỗi lần tạo lại là gọi lại mô hình), giới hạn còn 2 lần mỗi cuộc họp; chuyển cuộc họp dưới 15 phút sang mô hình tóm tắt rẻ hơn; xuất bảng chi phí theo người để soi O3 trong tuần đó.
- KHÔNG THÌ: Không đổi mô hình rẻ hơn cho mọi cuộc họp của mọi người trước khi biết chi phí dồn vào nhóm nào; không tăng giá gói 99.000đ của người đang trả tiền để bù.

## Luật 3 · O3
- NẾU: O3 (chi phí AI của 10% người trả tiền dùng nặng nhất ÷ doanh thu mỗi người) > 0,6, tức > 59.400đ/tháng
- TRONG: 2 tuần liên tiếp
- VÀ: nhóm 10% có ≥ 30 người
- THÌ: Giới hạn số phút ghi của gói 99.000đ ở mức để chi phí AI của một người không quá 59.400đ/tháng (0,6 × 99.000đ); tách phần vượt sang gói trên trả thêm; gửi email báo trước 7 ngày cho đúng nhóm này kèm số phút họ đã dùng.
- KHÔNG THÌ: Không khoá tài khoản hay cắt ngang cuộc họp đang ghi của người dùng nặng: đây là nhóm dùng thật nhất, mất họ là mất người giới thiệu tốt nhất.

## Luật 4 · O4 ⏹
- NẾU: O4 (người miễn phí còn hoạt động trên mỗi người trả tiền) > 4,4
- TRONG: 2 tuần đo liên tiếp (đo cuối tuần)
- VÀ: ≥ 300 tài khoản trả tiền còn hiệu lực
- THÌ: Cắt gói miễn phí của tài khoản đăng ký mới từ 3 xuống 1 cuộc họp mỗi tháng; dừng các nhóm quảng cáo có O1 của đợt thấp hơn 2,1%; giữ nguyên gói miễn phí của người cũ để đo tác động tách bạch.
- KHÔNG THÌ: Không giảm giá gói 99.000đ hay tặng tháng miễn phí để kéo người miễn phí lên trả tiền: làm thế giảm lãi gộp đúng chỗ đang thiếu.

## Luật 5 · O1
- NẾU: O1 (chuyển đổi miễn phí → trả tiền trong 35 ngày) < 2,1%
- TRONG: 2 đợt liên tiếp đủ 35 ngày
- VÀ: mỗi đợt ≥ 1.000 người đăng ký
- THÌ: Gọi 15 người miễn phí đã dùng hết 3 cuộc họp mà không trả tiền để hỏi họ thiếu gì; đặt màn hình nâng cấp ngay sau biên bản thứ 3 (lúc người dùng vừa thấy giá trị) thay cho màn hình ở trang cài đặt; đo lại O1 ở 2 đợt kế tiếp.
- KHÔNG THÌ: Không giảm giá 99.000đ và không mở thêm lượt miễn phí để "cho dùng thử nhiều hơn": cả hai đẩy O4 lên và kéo G2 dài thêm.

## Guardrail

- Khi đẩy số đăng ký mới bằng quảng cáo, L2 của đợt mới không được thấp hơn mốc quá 4 điểm %; thấp hơn thì số đăng ký tăng thêm không tính là thắng.
- Khi đẩy O1 (chuyển đổi trả tiền) lên, O4 không được vượt 4,4 và O2 không được vượt 29.000đ; vượt một trong hai thì thay đổi đó không tính là thắng.
