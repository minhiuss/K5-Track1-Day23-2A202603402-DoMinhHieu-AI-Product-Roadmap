# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng. Một "ca" ở đây là một bộ chứng từ được đối soát.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Đọc bộ chứng từ, soạn bảng đối soát nháp và liệt kê chỗ lệch kèm căn cứ | Kế toán đọc, sửa và tự quyết mọi bộ chứng từ | Không cần: điểm xuất phát | Dữ liệu: chứng từ của khách đã được phép dùng. Hạ tầng: nhật ký từng lượt AI. Tuân thủ: báo trên màn hình là AI đang hỗ trợ (Luật Trí tuệ nhân tạo, Điều 11). Con người: một kế toán làm người duyệt thử | 100% | Kế toán viên của khách |
| Mức 1 · Hỗ trợ có duyệt | Tự chốt "khớp" cho bộ chứng từ không có lệch; bộ có lệch thì chỉ báo lệch, không tự xử lý | Duyệt mẫu 30% số bộ AI đã tự chốt, duyệt mọi bộ có cảnh báo lệch | Tỷ lệ kế toán phải sửa < 10% trên ≥ 300 ca; 0 ca bỏ sót lệch giá trên 1.000 ca (lỗi thật < 0,3%); kế toán trưởng của 3 khách thử và trưởng nhóm sản phẩm xác nhận, ghi ngày và bộ đề đã dùng | Dữ liệu: bộ đề 300 ca có đáp án (việc 2). Hạ tầng: hàng chờ duyệt và nhật ký từng lượt. Con người: một kế toán trực duyệt mỗi ngày | 30% | Kế toán viên của khách duyệt mẫu; trưởng nhóm sản phẩm ký cổng |
| Mức 2 · Tự động một phần | Tự chốt cả bộ có lệch nhỏ trong hạn mức, tự gửi thư nhắc nhà cung cấp khi thiếu chứng từ, tự chuyển người khi không chắc | Chỉ xử lý ca chuyển lên; kiểm tra ngẫu nhiên 8% số bộ đã tự chốt | Đúng ≥ 97% trên ≥ 500 ca của bộ đề độc lập; khiếu nại của khách < 1% trên 500 ca; trưởng nhóm sản phẩm và người phụ trách tuân thủ xác nhận | Dữ liệu: 500 ca đã gán nhãn, dữ liệu tự cập nhật. Hạ tầng: bảng giám sát, lưu vết, hàng chờ ca chuyển lên. Tuân thủ: phân loại rủi ro xong (Điều 9); mẫu đồng ý xử lý dữ liệu cá nhân đã ký. Con người: người trực ca chuyển lên và người có quyền dừng hệ thống | 8% | Kế toán viên kiểm mẫu; trưởng nhóm sản phẩm ký cổng |
| Mức 3 · Tự động có giám sát | Làm trọn việc đối soát và tạo bút toán nháp trong phạm vi đã duyệt; chỉ chuyển người ca bất thường | Theo dõi bảng số liệu hằng ngày, xử lý ngoại lệ, kiểm tra ngẫu nhiên 3% | 0 ca lỗi nghiêm trọng (bỏ sót lệch giá, chi trùng) trên 3.000 ca (lỗi thật < 0,1%); tỷ lệ bút toán phải sửa < 3% trên 1.000 ca; so với nhóm khách không dùng, thời gian chốt giảm ≥ 50%; trưởng nhóm sản phẩm, kế toán trưởng của khách và người phụ trách tuân thủ xác nhận | Dữ liệu: 3.000 ca có nhãn và tập giữ kín. Hạ tầng: giám sát theo lô, cảnh báo tự động, sao lưu. Tuân thủ: bằng chứng kiểm soát theo Điều 9 và hồ sơ dữ liệu cá nhân. Con người: người có quyền dừng và kế hoạch giữ kỹ năng cho người duyệt | 3% | Kế toán trưởng của khách kiểm mẫu; trưởng nhóm sản phẩm ký cổng |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 120 đồng
- Chi phí hạ tầng, công cụ khác mỗi việc: 260 đồng
- Số phút mỗi lần duyệt: 2 phút
- Chi phí một giờ của người duyệt: 90.000 đồng
- Doanh thu hoặc giá trị mỗi việc: 2.500 đồng
- Nguồn các số trên: Ước lượng của nhóm vì chưa có CS9: 120 đ là mô hình đọc một bộ 3 trang chứng từ, 260 đ là OCR và hạ tầng lưu trữ; 2 phút và 90.000 đ một giờ theo mức lương kế toán 15 triệu một tháng; 2.500 đ là giá dự kiến mỗi bộ, tương đương gói 2 triệu một tháng cho 800 bộ

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 3.380 | -35% |
| Mức 1 | 30% | 1.280 | 49% |
| Mức 2 | 8% | 620 | 75% |
| Mức 3 | 3% | 470 | 81% |

- Kết luận từ bảng C: Biên ≥ 60% chỉ có từ Mức 2 (75%); Mức 0 âm 35% và Mức 1 mới 49%, nên Mức 0–1 phải ngắn và chỉ chạy trên 20 khách thử, đích của lộ trình là đưa phần lớn khách lên Mức 2 trong 6 tháng.
