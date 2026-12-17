# Viết cho từng thành phần

Mỗi mục: việc của thành phần, cách viết, và ví dụ. Ví dụ để minh họa cách nghĩ, không phải mẫu để chép.

## Nút và lời kêu gọi hành động

**Việc:** cho biết bấm vào thì điều gì xảy ra.

- Bắt đầu bằng động từ, nêu đúng đối tượng: `Chuyển tiền`, `Thêm thẻ`, `Tải sao kê`.
- Đọc nút một mình, che hết phần còn lại: vẫn phải hiểu được. `OK`, `Tiếp`, `Xem`, `Đồng ý`, `Xác nhận` đứng một mình thường không qua được bài thử này.
- Nút chính nói kết quả, không nói thao tác: `Thanh toán 250.000 đ` rõ hơn `Xác nhận`.
- Trong một nhóm chỉ có một nút chính.
- Hai đến bốn chữ là vừa. Dài hơn thì chuyển phần giải thích lên mô tả.
- Viết hoa chữ cái đầu, phần còn lại viết thường: `Lưu người nhận`, không `LƯU NGƯỜI NHẬN` hay `Lưu Người Nhận`, trừ khi sản phẩm đã quy định khác.

| Hiện tại | Đề xuất |
|---|---|
| Tiếp | Tiếp tục chuyển tiền |
| OK | Đã hiểu |
| Xác nhận | Xác nhận thanh toán |
| Click vào đây | Xem biểu phí |

## Thông báo lỗi

**Việc:** nói điều gì sai và cách sửa, ngay tại chỗ sai.

Một thông báo lỗi tốt có ba phần, theo thứ tự này: **điều gì xảy ra → vì sao (nếu người dùng cần biết) → làm gì tiếp.** Phần cuối là phần hay bị thiếu nhất.

- Nói bằng lời người dùng, gọi đúng tên ô hoặc việc: `Số tài khoản cần có 9 đến 14 chữ số`, không `Dữ liệu không hợp lệ`.
- Không đổ lỗi: `Mật khẩu chưa đúng`, không `Bạn đã nhập sai mật khẩu`.
- Không dùng câu chung chung có thể nằm ở bất cứ đâu: `Đã có lỗi xảy ra`, `Vui lòng thử lại`, `Trường này là bắt buộc`.
- Không để mã lỗi trần. Nếu bộ phận hỗ trợ cần mã, đặt nó sau cùng, nhỏ: `Mã lỗi: 5102`.
- Với lỗi hệ thống, nói rõ tiền đã đi hay chưa. Đây là điều người dùng lo nhất.
- Khi không có cách sửa, nói người dùng có thể làm gì: chờ, gọi tổng đài, thử cách khác.

| Hiện tại | Đề xuất |
|---|---|
| Đã có lỗi xảy ra. Vui lòng thử lại. | Chưa kết nối được tới ngân hàng. Tiền của bạn chưa bị trừ. Thử lại sau ít phút. |
| Dữ liệu không hợp lệ | Số điện thoại cần có 10 chữ số |
| Vượt hạn mức | Số tiền vượt hạn mức trong ngày (còn lại 5.000.000 đ). Nhập số nhỏ hơn hoặc chuyển vào ngày mai. |
| ERR_TIMEOUT | Phiên làm việc đã hết hạn để bảo vệ tài khoản. Đăng nhập lại để tiếp tục. |

## Trạng thái trống

**Việc:** giải thích vì sao chưa có gì, và cho một việc để làm.

- Nói rõ đây là chưa có dữ liệu, không phải lỗi hay đang tải.
- Phân biệt ba trường hợp, vì mỗi trường hợp viết khác nhau: lần đầu dùng (`Bạn chưa lưu người nhận nào`), không có kết quả tìm kiếm (`Không tìm thấy "Nguyễn Văn B"`), và đã xử lý hết (`Bạn đã xem hết thông báo`).
- Kèm một hành động khi có thể: `Thêm người nhận`, `Xóa bộ lọc`.
- Tránh câu chỉ có `Không có dữ liệu`.

## Hộp thoại xác nhận

**Việc:** cho người dùng một khoảnh khắc dừng lại trước việc khó hoặc không thể hoàn tác.

- Tiêu đề là câu hỏi về đúng việc đó: `Xóa người nhận "Mẹ"?`, không `Bạn có chắc chắn?`.
- Mô tả nói hậu quả, nhất là khi không hoàn tác được: `Bạn sẽ cần nhập lại số tài khoản khi chuyển tiền lần sau.`
- Hai nút gọi đúng tên hai lựa chọn: `Xóa` và `Giữ lại`, không `Có` và `Không`, không `Đồng ý` và `Hủy`. Khi nút đứng một mình mà vẫn hiểu, người dùng ít bấm nhầm hơn.
- Nút hủy bỏ đặt trước nút xác nhận theo chiều đọc (trái hoặc trên), giữ một thứ tự trên toàn sản phẩm. Khi thứ tự lúc thế này lúc thế kia, nút nằm cạnh nút xác nhận dễ bị bấm nhầm.
- Không hỏi xác nhận cho việc vô hại hoặc hoàn tác được; hỏi nhiều quá, người dùng sẽ bấm cho qua.

## Nhãn, gợi ý và ô nhập

**Việc:** cho biết cần nhập gì và nhập thế nào, trước khi người dùng nhập sai.

- Mỗi ô có nhãn hiển thị cố định. Placeholder không thay được nhãn vì nó biến mất khi bắt đầu gõ.
- Gợi ý (hint) đặt dưới nhãn, nói định dạng hoặc giới hạn: `Tối đa 50 ký tự`, `Gồm 6 chữ số`. Ô nào có giới hạn độ dài thì phải nói giới hạn; nếu không, người dùng gõ mà không hiểu vì sao chữ không hiện thêm.
- Ghi rõ ô bắt buộc hoặc ô không bắt buộc ngay từ đầu, không đợi đến lúc báo lỗi. Thường chỉ đánh dấu loại ít hơn: `(không bắt buộc)`.
- Nhãn là danh từ ngắn: `Nội dung chuyển tiền`, không `Vui lòng nhập nội dung chuyển tiền của bạn`.
- Những cặp có thứ tự tự nhiên thì giữ thứ tự đó: ngày đi trước ngày về, điểm đi trước điểm đến, họ trước tên.

## Thông báo thành công và toast

**Việc:** xác nhận việc đã xong, kèm thông tin người dùng sẽ cần nhớ.

- Nói việc gì đã xong, không chỉ `Thành công`: `Đã chuyển 500.000 đ đến Nguyễn Văn A`.
- Với giao dịch, đưa ra điều người dùng cần lưu: mã giao dịch, thời gian, số dư nếu sản phẩm có hiển thị.
- Toast tự biến mất nên chỉ để những thông tin không cần đọc lại. Thông tin quan trọng đặt trên màn hình.

## Màn hình chờ và đang xử lý

- Nói đang làm gì: `Đang kiểm tra thông tin người nhận…`
- Khi việc lâu hơn vài giây, nói người dùng có thể làm gì hoặc không nên làm gì: `Đừng tắt ứng dụng cho đến khi có kết quả.`

## Onboarding và gợi ý tính năng

- Mỗi màn hình một lợi ích, nói bằng việc người dùng làm được: `Chuyển tiền bằng mã QR, không cần nhập số tài khoản`.
- Luôn có cách bỏ qua.
- Không giới thiệu tính năng bằng tên nội bộ hay tên tiếng Anh mà người dùng chưa biết.

## Push notification

- Câu đầu tự đủ nghĩa, vì có thể chỉ hiện một dòng trên màn hình khóa.
- Không đưa số dư, số tài khoản đầy đủ hay mã OTP vào nội dung push nếu sản phẩm chưa quyết định rõ việc này.
- Thông báo biến động số dư theo một khuôn nhất định để người dùng nhận ra ngay: dấu `+`/`-`, số tiền, nội dung, thời gian.
