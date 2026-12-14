# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

Công cụ: Claude Code (Claude Opus 5.5), chạy trong repo này. Bài này dùng AI nhiều hơn mức "AI chỉ soi" mà đề gợi ý: Claude viết nháp cả 6 file theo yêu cầu của tôi. Bảng dưới ghi rõ ranh giới đó.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Đọc đề, RUBRIC, script `kiem_nop_bai.py`, lập kế hoạch 7 bước | AI đọc và lập kế hoạch; tôi duyệt kế hoạch, chọn bài A · Keeply và quyết định làm không có deck | Đối chiếu kế hoạch với bảng 100 điểm trong RUBRIC: mỗi mã 1a … 6b đều có bước tương ứng |
| **Khai báo:** AI đã đọc Khối 2 (docs/08) trước khi đặt ngưỡng, vì đọc hết thư mục docs ngay từ đầu | AI tự khai ngay lúc lập kế hoạch | Để không đặt đích sau khi bắn: mọi ngưỡng chỉ suy từ Khối 1, cỡ mẫu, hoặc benchmark công khai; ngưỡng L2 so tương đối với mốc 2 đợt đầu, và biên nhiễu tính với p = 50% chứ không dùng số giữ chân nào. Ngưỡng commit ở `ee3f408`, trước commit tô màu |
| Câu chốt B2C, bảng 14 chỉ số đo được / chưa đo được (Trạm 1) | AI viết nháp; tôi giữ | Không có deck nên bảng không phải bản chép slide "Bộ chỉ số B2C": ghi rõ điều này trong `1-model.md` |
| Chọn 8 chỉ số, thẻ đèn, `predicts` (Trạm 2) | AI viết nháp | Script: 2 báo sớm, 4 vận hành, 2 kết quả, có chỉ số chi phí AI (O2, O3). Từ chối đưa **LTV/CAC** thành chỉ số riêng vì cần ≥ 3 kỳ gia hạn mới có số, và không viết được `predicts`; từ chối thêm **NPS** vì không chỉ ra được nó báo trước cho id nào |
| Phép tính TỰ TÍNH cho L2, O2, O3, O4, G1, G2 (Trạm 3) | AI suy và viết | Bấm lại cả 6 phép tính bằng Python: 71.000đ; 17,7 tháng → 5,6%; 8,5%; 29.000đ; 21.667đ → 95.000đ; R ≤ 0,4 và ≤ 4,4; sai số chuẩn 1,94 điểm %; churn ngành 18,5% → LTV ≈ 384.000đ; G2 ≈ 12,3 tháng. Tất cả khớp |
| Benchmark NGÀNH cho O1, G1 | AI tìm trên web, kiểm tra ngày 14/12/2026 | Mở trang blog RevenueCat 2026 để xác nhận trung vị freemium ngày 35 là 2,1%. Từ chối dùng con số "P90 freemium 7,9%" vì chỉ thấy trong kết quả tìm kiếm, không thấy trên trang nguồn. Ghi rõ 5,5% (P75 Bắc Mỹ) và 8,6% (giữ chân năm đầu gói tháng) là số của RevenueCat 2025 qua bản tóm tắt thứ cấp RocketShip HQ, chưa đối chiếu với PDF gốc |
| 5 luật, guardrail, cột `red_action` (Trạm 4) | AI viết nháp | Script: 5 luật đủ vế, 3 luật ⏹, không có "xem xét lại". Tự soát vế KHÔNG THÌ: chặn đúng phản xạ B2C "đổ thêm quảng cáo" (luật 1), "giảm giá" (luật 4, 5) và "hạ chất lượng cho mọi người" (luật 2) |
| Tô màu bằng Khối 2, chọn luật chạy đầu tiên, 3 cổng, kill criteria (Trạm 5) | AI tính và viết | Màu tô theo đúng ngưỡng ở `ee3f408`, không sửa ngưỡng nào sau khi thấy số. Luật 4 cũng đỏ nhưng ghi "chưa chạy" vì Khối 2 mới có 1 lần đo, chưa đủ khung 2 tuần. Cỡ đợt ≥ 1.000 của luật 1 là giả định (12.000 ÷ 3), ghi rõ trên dashboard |
| Tự kiểm hình thức | AI chạy `scripts/kiem_nop_bai.py` sau mỗi trạm | Sửa tới khi không còn dòng ✗; thứ tự commit in ✓ |
