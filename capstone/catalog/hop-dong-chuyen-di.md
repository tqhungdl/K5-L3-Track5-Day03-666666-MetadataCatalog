# Data contract · Bảng dữ liệu chuyến đi (`chuyen_di`)

> Ví dụ hư cấu ở CaseCo. Hợp đồng giữa bên tạo dữ liệu và các bên dùng. Thay đổi hợp đồng là một quyết định: ghi vào `capstone/quyet-dinh/`.

**Bên tạo (owner):** Trưởng khối Vận hành
**Custodian:** Data Engineering
**Phiên bản:** 1.0
**Ngày hiệu lực:** 2027-12-02

## Schema và ý nghĩa

| Trường | Kiểu | Bắt buộc | Ý nghĩa |
| --- | --- | --- | --- |
| chuyen_id | văn bản | Có | Mã chuyến, duy nhất |
| hanh_khach_id | văn bản | Có | Mã hành khách |
| tai_xe_id | văn bản | | Mã tài xế; trống nếu hủy trước khi có tài xế nhận |
| kenh | văn bản | Có | ung_dung, doi_tac hoặc doanh_nghiep |
| doi_tac_id | văn bản | | Mã đối tác khi kenh là doi_tac |
| trang_thai | văn bản | Có | hoan_thanh hoặc huy |
| dat_luc | thời điểm | Có | Lúc khách đặt, giờ Việt Nam |
| ket_thuc_luc | thời điểm | | Lúc tài xế bấm kết thúc chuyến |
| gia_cuoc_vnd | số nguyên | | Số tiền khách phải trả cho chuyến đi, tính bằng đồng Việt Nam (VND), lưu dưới dạng số nguyên, 1 tương ứng 1 đồng. Gồm cước chuyến đi và phụ phí thu qua ứng dụng, sau khi trừ khuyến mãi. Chưa gồm tiền boa và phí khách trả trực tiếp ngoài ứng dụng. |

## Chất lượng

| Quy tắc | Ngưỡng | Đo bằng |
| --- | --- | --- |
| gia_cuoc_vnd không âm | 100% | Hằng ngày, tính tỷ lệ giá trị gia_cuoc_vnd đã điền có giá trị ≥ 0. |
| Chuyến hoàn thành có gia_cuoc_vnd | 99.5% | Hằng ngày, lấy số chuyến hoàn thành có gia_cuoc_vnd chia cho tổng số chuyến hoàn thành. |
| kenh thuộc danh sách cho phép | 100% | Hằng ngày, đối chiếu kenh với danh sách mã kênh được duyệt và tính tỷ lệ hợp lệ trên tổng số chuyến. |

## Thay đổi

**Báo trước (ngày):** 14
**Báo qua:** Tạo issue có nhãn hop-dong và gửi email cho đầu mối của cả bốn bên dùng. Nêu thay đổi, ngày áp dụng và việc mỗi bên cần làm.
**Ai duyệt thay đổi:** Trưởng khối Vận hành

## Bên dùng

| Bên dùng | Dùng vào việc gì | Người nhận thông báo |
| --- | --- | --- |
| Khối Tài chính | Đối soát tiền cước và lập báo cáo doanh thu | Trưởng khối Tài chính |
| Khối Vận hành | Theo dõi chuyến hoàn thành, chuyến hủy và tra soát sự cố | Trưởng khối Vận hành |
| Marketing | Đo số chuyến theo kênh và hiệu quả khuyến mãi | Trưởng Marketing |
| Nhóm Phân tích kinh doanh | Xây dashboard và theo dõi KPI chuyến đi theo thời gian | Trưởng nhóm Phân tích kinh doanh |
