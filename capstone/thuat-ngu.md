# Thuật ngữ nghiệp vụ

> Ví dụ hư cấu ở CaseCo. Owner của file này: steward dữ liệu. Bắt đầu dùng từ Ngày 3.

Một định nghĩa dùng được phải nói rõ **sự kiện**, **khoảng thời gian** và **hệ thống nguồn**. Thuật ngữ dùng chung cho nhiều khối do hội đồng dữ liệu duyệt: ghi chức danh người ký, không ghi “hội đồng”.

Kiểm tra tự động báo lỗi khi một dòng đã có định nghĩa mà thiếu sự kiện, khoảng thời gian, hệ thống nguồn, steward hoặc người duyệt.

| Thuật ngữ | Định nghĩa | Sự kiện | Khoảng thời gian | Hệ thống nguồn | Không tính | Steward | Người duyệt | Phiên bản | Ngày hiệu lực |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Chuyến hoàn thành | Chuyến đi mà tài xế bấm kết thúc, được đếm vào lúc tài xế bấm kết thúc. | chuyến có trang_thai = hoan_thanh | Theo ket_thuc_luc, 00:00 đến 23:59 mỗi ngày | chuyen_di | chuyến hủy, chuyến có ket_thuc_luc rỗng | Steward dữ liệu chuyến đi | Chủ tịch hội đồng dữ liệu | 1.0 | 2027/12/2 |
| Doanh thu theo kênh | Doanh thu theo kênh là tổng số tiền thanh toán thành công (VND) của các chuyến đã hoàn thành, tính theo kênh và tuần kết thúc chuyến từ thứ Hai đến hết Chủ nhật, dựa trên dữ liệu chuyến đi và dữ liệu thanh toán của CaseCo. | Một khoản thanh toán thành công gắn với một chuyến đã hoàn thành. | Theo thời điểm kết thúc chuyến, từ 00:00 thứ Hai đến trước 00:00 thứ Hai kế tiếp. | thanh_toan | Chuyến chưa hoàn thành, giao dịch chưa thành công và giao dịch không gắn với chuyến đã hoàn thành. | Steward dữ liệu doanh thu | Trưởng khối Tài chính | 1.0 | 2027-12-02 |
