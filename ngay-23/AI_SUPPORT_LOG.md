# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn hoặc nhóm làm, và đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-va-nop-bai.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Rủi ro bị nuốt (NV1) | Cho rằng việc 7 (chatbot hỏi đáp thuế) và việc 9 (báo cáo tài chính tháng) là việc chung nên mô hình nền làm thay được; đề xuất chấm 0,8 và 0,9 | Chốt giữ đề xuất: việc 7 chọn Mua, việc 9 chọn Không làm, ghi lý do ở cột Lý do | Đối chiếu với bảng hệ số ở docs/05: 0,8–1 là "việc chung mà mô hình nền đã làm khá tốt", khớp mô tả hai việc; không sửa |
| Chấm điểm ưu tiên (NV2) | Điền 7 hệ số cho 9 việc và tự nhân điểm | Chốt thứ hạng; giữ việc 1 ở hạng 1 và viết dòng "Vì sao việc hạng 1 đứng đầu" | Chạy `py scripts/tinh_diem.py --ghi`: script ra 3,75 · 3,17 · 3,04 · 2,55 · 2,40 · 1,87 · 1,50 · 0,69 · 0,28, khớp phép tính tay 5×5×0,8÷3×0,625×0,9 = 3,75; cột Điểm và Hạng do script điền, không gõ tay |
| Cổng đánh giá (NV3) | Viết 3 cổng cho Mức 1–3 kèm ngưỡng và cỡ mẫu | Chốt ngưỡng: sửa < 10%, đúng ≥ 97%, 0 ca bỏ sót lệch giá | Đối chiếu bảng quy tắc ba ở docs/06: 300 ca cho lỗi thường, 1.000 ca cho lỗi < 0,3%, 500 ca để chắc trên 95% với tỷ lệ 97%; đủ 4 phần ở cả 3 cổng |
| Chi phí mỗi việc (NV3) | Ước lượng 5 số đầu vào vì nhóm chưa có CS9 | Chốt ghi rõ "ước lượng" ở dòng Nguồn thay vì gán cho CS9 | Chạy `py scripts/tinh_diem.py --ghi`: bảng C ra 3.380 · 1.280 · 620 · 470 đ và biên −35% · 49% · 75% · 81%; tính tay lại Mức 2: 2.500 − 620 = 1.880, chia 2.500 = 75,2%, khớp ô 75% của script |
| Điều kiện dừng (NV4) | Đề xuất "tỷ lệ rời bỏ dưới 5% sau 3 tháng" | Bác vì 20 khách thử thì tỷ lệ rời bỏ không có ý nghĩa; đổi sang chỉ số đo được | Đổi thành "AI tự chốt dưới 30% hoặc kế toán sửa từ 15% trên 300 ca, hết tháng thứ 3"; `kiem_nop_bai.py` xác nhận có thời điểm và ngưỡng bằng số |
| Slide lãnh đạo (NV5) | Rút 5 ô từ bảng ba tầng, mỗi ô ≤ 60 chữ, và dựng ảnh slide | Chốt câu kết luận và mức lỗ tối đa 270 triệu | Đếm chữ từng ô (40 · 45 · 30 · 33 · 33) và so số trên slide với bảng ba tầng; sửa 2 lần khoảng trống thừa của thẻ trước khi chốt file `slide-lanh-dao.pdf` |
| Rà soát trước khi nộp | Soạn bản nháp NV0–NV5, slide và log này | Đọc lại, thay số của nhóm mình nếu đã có CS9, rồi commit | Chạy `py scripts/kiem_nop_bai.py` đến khi in `Sẵn sàng nộp`; chạy lại `tinh_diem.py --ghi` lần cuối để Điểm và bảng C không lệch |
