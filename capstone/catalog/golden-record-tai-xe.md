# Golden record · Tài xế

> Ví dụ hư cấu ở CaseCo. Ba hệ thống cùng giữ thông tin tài xế: `tai_xe_ung_dung`, `tai_xe_ho_so`, `tai_xe_thanh_toan`. File này ghi quy tắc chọn nguồn (survivorship) cho từng trường.

**Owner của dữ liệu tài xế:** Trưởng khối Vận hành
**Steward:** Steward dữ liệu tài xế

| Trường | Nguồn ưu tiên 1 | Nguồn ưu tiên 2 | Khi hai nguồn mâu thuẫn |
| --- | --- | --- | --- |
| Họ tên | Hồ sơ giấy tờ | Ứng dụng tài xế | Lấy thông tin từ hồ sơ giấy tờ trước vì thông tin đấy chắc chắn hơn. |
| Số điện thoại liên lạc | Hệ thống thanh toán | Hồ sơ giấy tờ | Số điện thoại lấy từ nguồn cập nhật mới nhất ưu tiên hệ thống thanh toán vì thông thường số điện thoại cần phải đúng để thực hiện thanh toán. |
| Biển số xe | Hồ sơ giấy tờ | Ứng dụng tài xế | Biển số xe nên lấy từ giấy tờ tài xế để chắc chắn độ chính xác |
| Tài khoản nhận tiền | Hệ thống thanh toán | Hồ sơ giấy tờ | Tài khoản nhận tiền nên ưu tiên hệ thống thanh toán vì hệ thống thanh toán phần lớn thời gian sẽ có chính xác thông tin tài khoản nhận tiền. |

## Bản ghi trùng

Ứng dụng tài xế có các mã kết thúc bằng `-B`: cùng một người đăng ký hai lần. Quy tắc gộp của nhóm:

- Gộp khi đã xác nhận hai hồ sơ có cùng số căn cước công dân hoặc số bằng lái, nếu thiếu giấy tờ hoặc thông tin định danh mâu thuẫn, xác minh thủ công trước khi gộp. Nếu tài khoản nhận tiền khác nhau, phải xác nhận tài khoản đúng với tài xế trước khi gộp. Giữ mã gốc đã xác minh. Gắn các chuyến cũ của mã -B với mã giữ lại, lưu mã -B để tra cứu và khóa mã này để tránh phát sinh chuyến mới. Trưởng bộ phận Vận hành tài xế, với vai trò Data Owner, phê duyệt từng trường hợp trước khi thực hiện.
