# Phân tích và thiết kế: tiết kiệm tích lũy Techcombank

## 1. Input / Output

| Chức năng | Input | Output khi hợp lệ | Trường hợp lỗi / bẫy |
|---|---|---|---|
| 1. Nhập tiền gửi và lãi suất | Tiền gửi là chuỗi số nguyên từ 1.000.000 đến 10.000.000.000; lãi suất từ 0 đến 20 (%/năm), tối đa 2 chữ số thập phân | Lưu tiền gốc và lãi suất dạng điểm cơ bản; in thông báo đã lưu | Tiền sai: `Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000`; lãi suất sai: `Lỗi: Lãi suất phải từ 0 đến 20 (%/năm), tối đa 2 chữ số thập phân` |
| 2. Số dư sau n tháng | Số tháng nguyên từ 1 đến 600 | In số dư sau n tháng; mỗi tháng lãi được nhập vào gốc | Chưa nhập chức năng 1: `Chưa nhập tiền gửi và lãi suất (chức năng 1).`; số tháng sai: `Lỗi: Số tháng phải là số nguyên từ 1 đến 600` |
| 3. Số tháng đạt mục tiêu | Số tiền mục tiêu hợp lệ | In số tháng ít nhất để số dư lớn hơn hoặc bằng mục tiêu | Mục tiêu không lớn hơn tiền gửi: 0 tháng; lãi tháng bằng 0 khi chưa đạt: `Lỗi: Số dư không tăng, không bao giờ đạt mục tiêu`; cần hơn 600 tháng: `Lỗi: Cần hơn 600 tháng để đạt mục tiêu`; mục tiêu sai dùng thông báo lỗi tiền |
| 4. Bảng số dư cuối mỗi năm | Số năm nguyên từ 1 đến 50 | In lần lượt `Năm i: <tiền>` cho từng năm | Chưa nhập chức năng 1: thông báo yêu cầu nhập trước; số năm sai: `Lỗi: Số năm phải là số nguyên từ 1 đến 50` |
| 5. Thoát | Lựa chọn `5` | In lời cảm ơn và kết thúc chương trình | Lựa chọn menu khác `1` đến `5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

**Quy tắc tính:** `lãi tháng = số dư * rate_bp // 120000`; số dư mới bằng số dư cũ cộng lãi tháng. `rate_bp` là điểm cơ bản, ví dụ 6,5%/năm được lưu là 650.

## 2. Luồng chương trình

1. Khởi tạo `principal` và `rate_bp` bằng `None` để thể hiện chưa có dữ liệu.
2. Hiển thị menu và đọc lựa chọn.
3. Nếu chọn 1, đọc và kiểm tra tiền gửi, sau đó đọc và kiểm tra lãi suất. Chỉ lưu dữ liệu khi cả hai hợp lệ.
4. Nếu chọn 2, 3 hoặc 4, kiểm tra đã có dữ liệu từ chức năng 1 chưa. Nếu chưa, in thông báo yêu cầu nhập trước.
5. Nếu chọn 2, đọc số tháng trong khoảng 1–600, gọi `balance_after` và in kết quả.
6. Nếu chọn 3, đọc số tiền mục tiêu, gọi `months_to_reach` và in số tháng. Nếu hàm nghiệp vụ phát hiện không thể đạt mục tiêu hoặc cần hơn 600 tháng, bắt `ValueError` và in `Lỗi: ...`.
7. Nếu chọn 4, đọc số năm trong khoảng 1–50, gọi `yearly_table`, sau đó in từng phần tử theo số thứ tự năm.
8. Nếu chọn 5, in lời cảm ơn và kết thúc. Mọi lựa chọn menu không hợp lệ đều in thông báo lỗi rồi quay lại menu.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao chắc chắn dừng |
|---|---|---|---|
| `balance_after(principal, rate_bp, months)` | `months <= 0`: trả về số dư hiện tại | Tính lãi tháng, cộng vào gốc rồi gọi lại hàm với `months - 1` | Mỗi lần gọi, `months` giảm đúng 1; sau tối đa số tháng ban đầu sẽ bằng 0 |
| `months_to_reach(principal, rate_bp, target, months)` | Nếu `principal >= target`, trả về `months` | Tính lãi tháng; nếu lãi dương thì gọi lại với số dư mới và `months + 1` | Nếu lãi tháng bằng 0 khi chưa đạt mục tiêu thì báo lỗi ngay. Nếu không, biến `months` tăng và bị chặn ở 600; không thể gọi vô hạn |
| `yearly_table(principal, rate_bp, years)` | `years <= 0`: trả về danh sách rỗng | Tính số dư sau 12 tháng, ghép vào đầu danh sách kết quả rồi gọi lại với số dư cuối năm và `years - 1` | Mỗi lần gọi, `years` giảm đúng 1; sau tối đa số năm ban đầu sẽ bằng 0 |

### Xử lý riêng trường hợp lãi tháng bằng 0

Trong `months_to_reach`, thứ tự kiểm tra rất quan trọng:
1. Kiểm tra đã đạt mục tiêu chưa. Nếu đạt thì trả về số tháng hiện tại, kể cả khi lãi suất bằng 0.
2. Nếu chưa đạt, tính lãi tháng.
3. Nếu lãi tháng bằng 0, phát sinh `ValueError("Số dư không tăng, không bao giờ đạt mục tiêu")` ngay, không gọi đệ quy tiếp.
4. Nếu lãi dương, kiểm tra giới hạn 600 tháng rồi mới gọi đệ quy.

## 4. Độ sâu đệ quy và giới hạn 600 tháng

`months_to_reach` chỉ được phép xét tối đa 600 tháng. Lần gọi ban đầu có `months = 0`; sau mỗi tháng, biến này tăng 1. Hàm kiểm tra đã đạt mục tiêu trước, sau đó kiểm tra `months >= 600` trước khi gọi tiếp. Vì vậy:
- Nếu đạt mục tiêu trong tối đa 600 tháng, hàm trả về kết quả.
- Nếu sau 600 tháng vẫn chưa đạt, hàm báo `Cần hơn 600 tháng để đạt mục tiêu`.
- Không có lần gọi tiếp theo với `months = 601`.

Độ sâu tối đa khoảng 601 khung gọi (gồm lần gọi ban đầu và các lần gọi tương ứng đến mốc 600). Mức này thấp hơn nhiều so với giới hạn đệ quy mặc định thường gặp của Python (khoảng 1.000), nên tránh được `RecursionError` trong điều kiện chạy thông thường.

## 5. Kiểm thử

Chạy lệnh `python kiem_tra.py` trong thư mục chứa đủ bốn tệp. Bộ kiểm tra xác nhận kết quả tính toán, tính đệ quy không dùng vòng lặp ở ba hàm nghiệp vụ, các trường hợp lãi bằng 0, vượt 600 tháng, bảng 50 năm và luồng menu.
