# Lineage · Doanh thu theo kênh

> Ví dụ hư cấu ở CaseCo. Owner của lineage này là owner của bảng doanh thu theo kênh (ghi trong `README.md`). Vẽ tay ở Lab 3, rồi so với `lineage-tu-dong.md` do `scripts/lineage.py --ghi` sinh ra.

Mọi tên trong sơ đồ phải có một dòng trong catalog (`README.md`).

```mermaid
flowchart LR
    su_kien_ung_dung --> chuyen_di
    chuyen_di --> stg_chuyen_di
    thanh_toan --> stg_thanh_toan
    stg_chuyen_di --> doanh_thu_theo_kenh
    stg_thanh_toan --> doanh_thu_theo_kenh
    doanh_thu_theo_kenh --> dashboard_doanh_thu
    dashboard_doanh_thu --> phan_bo_ngan_sach
```

| Bước | Bộ dữ liệu | Phép biến đổi | Có thể làm đổi con số? | Đổi thì ai phải được báo |
| --- | --- | --- | --- | --- |
| 1 | su_kien_ung_dung | Chuyển tiếp, không làm đổi con số | Không | Không áp dụng |
| 2 | chuyen_di | Chuyển tiếp, không làm đổi con số | Không | Không áp dụng |
| 3 | thanh_toan | Chuyển tiếp, không làm đổi con số | Không | Không áp dụng |
| 4 | stg_chuyen_di | Chuyển tiếp, không làm đổi con số | Không | Không áp dụng |
| 5 | stg_thanh_toan | Chuyển tiếp, không làm đổi con số | Không | Không áp dụng |
| 6 | doanh_thu_theo_kenh | doanh_thu_theo_kenh nối 2 bảng stg_chuyen_di và stg_thanh_toan làm thay đổi đơn vị | Có | Trưởng khối Tài chính; Trưởng Marketing |
| 7 | dashboard_doanh_thu | Chuyển tiếp, không làm đổi con số | Không | Không áp dụng |
| 8 | phan_bo_ngan_sach | Chuyển tiếp, không làm đổi con số | Không | Không áp dụng |

## Phân tích tác động

Nếu `thanh_toan` đổi, theo lineage của nhóm, các bộ dữ liệu bị ảnh hưởng: `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu`, `phan_bo_ngan_sach`.

Người phải được báo trước: Trưởng khối Tài chính; Trưởng Marketing.

## Kết quả của mảng kỹ thuật

- doanh_nghiep giảm thật do dao động thị trường ít chuyến xe đi doi_tac giảm giả, do lỗi dữ liệu, do don_vi = "nghin_VND" dẫn đến doanh thu ít đi 1000 lần.

## So với lineage tự động

> Sau khi chạy `python3 scripts/lineage.py --ghi`, ghi ít nhất một điểm khác giữa sơ đồ vẽ tay ở trên
> và `lineage-tu-dong.md`, và vì sao công cụ không thấy (hoặc vì sao nhóm vẽ sai).

-
