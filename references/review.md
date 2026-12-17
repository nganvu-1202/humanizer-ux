# Review chữ trên màn hình

Dùng khi được nhờ "review", "soát", "audit" chữ của một màn hình hay một luồng. Mỗi phát hiện gắn với một nguyên tắc để người đọc biết vì sao nó quan trọng, và để khớp với cách chấm của heuristic evaluator.

## Danh sách kiểm tra

| Mã | Kiểm tra | Nguyên tắc |
|---|---|---|
| UX-01 | Nút đọc một mình vẫn biết bấm vào sẽ ra sao | Nielsen 8 |
| UX-02 | Mỗi nhóm chỉ có một nút chính | Nielsen 6 |
| UX-03 | Lỗi nêu tên ô hoặc việc bị sai, bằng lời người dùng | Nielsen 9, WCAG 3.3.1 |
| UX-04 | Lỗi nói cách sửa hoặc việc làm tiếp | Nielsen 9, WCAG 3.3.3 |
| UX-05 | Không có câu lỗi chung chung (`Đã có lỗi xảy ra`) | Nielsen 9 |
| UX-06 | Không có mã hệ thống, tên biến hay chữ viết tắt chưa giải thích | Nielsen 2, WCAG 3.1.4 |
| UX-07 | Ô có giới hạn độ dài thì nói giới hạn | Nielsen 1, WCAG 3.3.2 |
| UX-08 | Ô có nhãn hiển thị, không chỉ có placeholder | Nielsen 6, WCAG 3.3.2 |
| UX-09 | Ô bắt buộc hoặc không bắt buộc được đánh dấu từ đầu | Nielsen 5, WCAG 3.3.2 |
| UX-10 | Danh sách có câu cho trạng thái trống, kèm việc để làm | Nielsen 1 |
| UX-11 | Hành động xóa hay không hoàn tác được có xác nhận nói rõ hậu quả | Nielsen 5, WCAG 3.3.4 |
| UX-12 | Nút trong hộp thoại gọi đúng tên lựa chọn, không `Có`/`Không` | Nielsen 4 |
| UX-13 | Nút hủy bỏ đứng trước nút xác nhận, cùng một thứ tự trên toàn sản phẩm | Nielsen 4 |
| UX-14 | Giá có chữ `từ`, `lên đến` nói rõ điều gì làm giá thay đổi | Nielsen 1 |
| UX-15 | Lỗi liên quan đến tiền nói rõ tiền đã bị trừ hay chưa | Nielsen 1 |
| UX-16 | Một việc, một từ; một cách xưng hô; một cách viết số tiền và dấu | Nielsen 4 |
| UX-17 | Hành động quan trọng có chữ hiển thị, không chỉ biểu tượng | Nielsen 3 |
| UX-18 | Ý nghĩa không chỉ nằm ở màu (đỏ là lỗi, xanh là thành công) mà còn có chữ | WCAG 1.4.1 |

## Mức độ

Theo thang của Nielsen, để cùng đơn vị với các bản đánh giá khác:

- **4 – Nghiêm trọng:** người dùng có thể mất tiền, làm sai việc không hoàn tác được, hoặc kẹt lại không đi tiếp được.
- **3 – Lớn:** người dùng thường phải đoán, bấm nhầm, hoặc gọi tổng đài.
- **2 – Nhỏ:** làm chậm hoặc gây phân vân, nhưng người dùng tự gỡ được.
- **1 – Thẩm mỹ:** không nhất quán hoặc chưa gọn, không ảnh hưởng đến việc hoàn thành.

## Cách trình bày

```
| # | Vị trí | Hiện tại | Vấn đề | Mã | Mức | Đề xuất |
```

Sau bảng:

1. **Tóm tắt:** số phát hiện theo mức, và hai đến ba việc nên sửa trước.
2. **Câu hỏi còn mở:** những chỗ cần thông tin để viết đúng (hạn mức, thời hạn, điều gì xảy ra sau khi bấm).
3. **Vấn đề thiết kế:** những gì chữ không sửa được.

Không chấm điểm tổng hay tỷ lệ phần trăm. Không đưa ra phát hiện khi không thấy được chữ thật hoặc vị trí thật; nói rõ là thiếu căn cứ.

## Nguồn

Danh sách kiểm tra dựa trên các hướng dẫn công khai:

- Nielsen Norman Group, 10 nguyên tắc khả dụng (10 Usability Heuristics).
- WCAG 2.2 (Web Content Accessibility Guidelines), các tiêu chí 1.4.1, 3.1.4, 3.3.1 đến 3.3.4.
- GOV.UK Design System: thông báo lỗi, ô nhập liệu, trang câu hỏi.
- Material Design 3: hộp thoại.
