# Lab 3 · Catalog và lineage cho CaseCo

> Ví dụ hư cấu ở CaseCo. Ghi chép của nhóm trong giờ lab, xuất từ trang lab-ngay-3.html.

**Nhóm:** 666666
**Ngày:** 2026-12-02

## Phân công

| Mảng | Người làm |
| --- | --- |
| Nghiệp vụ: thuật ngữ, catalog, golden record | @chesschillchill, @anhphongtrng |
| Kỹ thuật: chạy pipeline, lineage tự động, tìm lỗi | @tqhungdl |

## Câu hỏi kỹ thuật

1. Kênh nào có một tuần giảm khoảng 18%? Có mấy kênh như vậy?
   - doanh_nghiep, doi_tac
2. Nếu `thanh_toan` đổi, những bảng nào phía sau bị ảnh hưởng?
   - - stg_thanh_toan - doanh_thu_theo_kenh - dashboard_doanh_thu - phan_bo_ngan_sach
3. Mức giảm nào là lỗi dữ liệu, mức nào là dao động thật? Bằng chứng:
   - doanh_nghiep giảm thật do dao động thị trường ít chuyến xe đi doi_tac giảm giả, do lỗi dữ liệu, do don_vi = "nghin_VND" dẫn đến doanh thu ít đi 1000 lần.
4. Ba định nghĩa “chuyến hoàn thành” cho ba con số nào?
   - Định nghĩa A cho 5.083 chuyến Định nghĩa B cho 4.894 chuyến Định nghĩa C cho 5.247 chuyến

## Phiếu chấm của quan sát viên

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Thuật ngữ đủ ba thành phần | 20 |  |
| Người duyệt đúng tầng | 20 |  |
| Catalog có owner nghiệp vụ | 20 |  |
| Lineage và lỗi | 20 |  |
| Hợp đồng kiểm tra được | 20 |  |
| Tổng | 100/100 | |
