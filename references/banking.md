# Ngân hàng và ví điện tử

Người dùng app tài chính đọc mỗi câu chữ với một câu hỏi trong đầu: **tiền của mình có an toàn không?** Nhiều người dùng mới làm quen với ngân hàng số, vì vậy viết cho người chưa biết thuật ngữ.

## Tiền

- Khi có sự cố, luôn nói tiền đang ở đâu: `Tiền chưa bị trừ`, `Tiền sẽ được hoàn về tài khoản trong 1 đến 3 ngày làm việc`, hoặc `Đang chờ ngân hàng nhận tiền xác nhận`. Một lỗi chuyển tiền không nói điều này sẽ làm người dùng gọi tổng đài.
- Hiển thị số tiền theo đúng quy ước của sản phẩm (dấu chấm hay dấu phẩy ngăn cách hàng nghìn, `đ`, `₫` hay `VND`) và giữ nhất quán trong toàn luồng. Thấy hai cách viết lẫn nhau thì chỉ ra, không tự chọn một.
- Phí phải hiện trước khi người dùng xác nhận, không phải sau: `Phí: 3.300 đ (đã gồm VAT)` hoặc `Miễn phí`.
- Giá có chữ `từ`, `chỉ từ`, `lên đến` phải nói rõ điều gì làm giá thay đổi (hạng ghế, kỳ hạn, hạng thành viên), hoặc hiện giá thật. Nếu không, người dùng không so sánh được.
- Hạn mức: nói còn lại bao nhiêu, không chỉ nói đã vượt.

## Thuật ngữ

Nói bằng từ người dùng dùng. Lần đầu dùng chữ viết tắt trên một màn hình thì viết đầy đủ, trừ những chữ ai cũng biết (QR, OTP, ATM, PIN, VND).

| Tránh | Dùng |
|---|---|
| STK | Số tài khoản |
| CK / CT | Chuyển khoản / Chuyển tiền |
| ĐVTH | Đơn vị thụ hưởng |
| Người thụ hưởng (với người dùng phổ thông) | Người nhận |
| Giao dịch thất bại | Giao dịch chưa thành công |
| Số dư khả dụng (khi không cần phân biệt) | Số dư |
| TXN_PENDING, null, mã lỗi trần | Câu mô tả bằng lời |

Nếu sản phẩm đã quen dùng một thuật ngữ chuyên ngành và người dùng của nó hiểu, giữ nguyên và chỉ góp ý. Đừng thay cả bộ từ vựng của một sản phẩm khi chưa được yêu cầu.

## OTP và bảo mật

- Nói OTP được gửi đến đâu, có hiệu lực bao lâu, và sau bao lâu thì gửi lại được: `Nhập mã gồm 6 chữ số đã gửi đến số điện thoại ***789. Mã có hiệu lực trong 2 phút.`
- Lặp lại lời nhắc an toàn ở nơi người dùng sắp làm việc rủi ro: `Không cung cấp mã này cho bất kỳ ai, kể cả nhân viên ngân hàng.`
- Thời hạn OTP, số lần nhập sai và thời gian khóa phải khớp đúng với cài đặt thật và với quy định hiện hành. Không tự điền con số; để `[thời hạn]` và hỏi.
- Khi tài khoản bị khóa tạm thời, nói đến khi nào và cách mở: `Tài khoản tạm khóa sau 5 lần nhập sai. Thử lại sau 30 phút hoặc gọi 1900 xxxx.`
- Không viết câu nào gợi ý người dùng lưu mã PIN, mật khẩu hay OTP.

## Kết quả giao dịch

- Ba trạng thái phải khác nhau rõ ràng cả ở chữ lẫn hình: thành công, chưa thành công, đang xử lý. `Đang xử lý` là trạng thái dễ gây lo nhất; nói người dùng cần chờ bao lâu và có cần làm gì không.
- Màn hình thành công có nút về trang chủ, không chỉ nút quay lại, để người dùng không vô tình quay về màn hình xác nhận.
- Đặt thông tin người dùng có thể cần sao chép (số tài khoản, mã giao dịch) kèm nút sao chép.

## Hành động không thể hoàn tác

Chuyển tiền, xóa người nhận, hủy thẻ, đăng xuất trên thiết bị lạ: nút phải có chữ hiển thị (không chỉ biểu tượng), và có bước xác nhận nói rõ hậu quả. Nếu thiết kế thiếu bước này, báo vấn đề thiết kế; chữ không vá được.
