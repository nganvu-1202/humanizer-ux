# Bộ nhớ của humanizer-ux-vi

Những gì người dùng skill đã sửa trên các bản viết trước, rút thành quy tắc để dùng lại. Đọc file này **trước mọi việc khác**. Mục nào ở đây đi ngược hướng dẫn chung trong `references/` thì theo mục ở đây; chỉ năm quy tắc bắt buộc trong `SKILL.md` đứng trên nó.

Cách ghi: xem phần "Học từ chỉnh sửa" trong `SKILL.md`. Mỗi mục một dòng, mới nhất ở trên cùng của từng phần. Giữ cả file dưới 150 dòng.

## Từ ngữ ưa dùng

Từ hoặc cách dịch người dùng skill đã chọn. Luôn dùng đúng như ghi.

| Thay vì | Dùng | Ngữ cảnh | Ngày |
|---|---|---|---|
| nội dung chữ (dịch "copy") | nội dung | mọi văn bản | 17/12/2026 |
| để ít ai bỏ dở giữa chừng hơn (dịch "to reduce drop-off") | để giảm thiểu số lượng khách hàng bỏ luồng giữa chừng | mọi văn bản | 17/12/2026 |
| onboarding (khi bản gốc là `onboarding flow`) | luồng onboarding (hướng dẫn ban đầu) | mọi văn bản | 17/12/2026 |

## Quy tắc học được

Cách viết người dùng skill muốn, rút ra từ những lần sửa.

- [17/12/2026] Con số luôn kèm đơn vị và nói rõ đếm cái gì, kể cả trong phép cộng và số trong ngoặc. Ví dụ: "chuẩn bị 13 + 1 luồng ngắn 11,5" → "13 ngày công chuẩn bị, 11,5 ngày công đánh giá 1 luồng ngắn". Áp dụng: mọi văn bản. Đã thành một phần của quy tắc bắt buộc 5.
- [17/12/2026] Câu nào không hiểu được từ chính nó và câu liền trước thì luôn phải sửa: nói rõ chức năng, mô tả rõ đối tượng, hoặc chỉ chỗ xem trong ngoặc. Danh từ chỉ loại (`tài liệu`, `danh sách`, `kết quả`) luôn cần phần bổ nghĩa, và phải soát lại cả cách sửa. Ví dụ: "chốt danh sách" → "chốt danh sách luồng"; "kiểm tra kết quả đếm" vẫn chưa đạt. Áp dụng: mọi văn bản. Đã thành quy tắc bắt buộc 5.
- [17/12/2026] Tiêu đề và nhãn phải nêu đối tượng, không dùng động từ trơ trọi. Ví dụ: "Giai đoạn 1: chuẩn bị" → "Giai đoạn 1: chuẩn bị dữ liệu và mẫu báo cáo". Soát cả chữ có sẵn trong bản gốc, và soát toàn bộ văn bản chứ không chỉ chỗ đã sửa. Áp dụng: mọi văn bản. Đã thành một phần của quy tắc bắt buộc 4 và 5.
- [17/12/2026] Không kết câu bằng từ mơ hồ. Ví dụ: "cập nhật sau đó" → "cập nhật sau mỗi đợt kiểm thử". Áp dụng: mọi văn bản. Đã thành quy tắc bắt buộc 5.
- [17/12/2026] Danh từ nhắc lại phải nói rõ là thứ nào và đi tự nhiên với động từ. Ví dụ: "như các ảnh chụp cho thấy" → "như ảnh chụp màn hình ở hình 5 cho thấy". Áp dụng: mọi văn bản. Đã thành một phần của quy tắc bắt buộc 4.
- [17/12/2026] Giữ mọi tham chiếu và quan hệ giữa các phần. Ví dụ: "Figure 4 uses the error rates from Table 2" → không viết "dùng cùng số liệu"; viết "dùng tỷ lệ lỗi trong bảng 2". Dữ kiện đứng trên quy tắc không lặp từ. Áp dụng: mọi văn bản. Đã thành quy tắc bắt buộc 4.
- [17/12/2026] Văn phong mặc định: trang trọng nhưng dễ hiểu và xúc tích. Nêu rõ đối tượng và đại lượng thay vì cấu trúc khẩu ngữ. Ví dụ: "để ít ai bỏ dở giữa chừng hơn" → "để giảm thiểu số lượng khách hàng bỏ luồng giữa chừng". Áp dụng: dịch, tài liệu, slide, email công việc.
- [17/12/2026] Không làm rơi chữ của bản gốc khi dịch, nhất là thuật ngữ nhiều chữ. Ví dụ: "We redesigned the onboarding flow" → "thiết kế lại onboarding" là thiếu; đúng: "thiết kế lại luồng onboarding (hướng dẫn ban đầu)". Áp dụng: mọi bản dịch. Đã thành quy tắc bắt buộc 4.

<!-- Mẫu: - [17/12/2026] Quy tắc ngắn. Ví dụ: "bản cũ" → "bản đã sửa". Áp dụng: mọi văn bản / slide / giao diện. -->

## Tránh

Những gì người dùng skill đã gạch bỏ hoặc nói không muốn thấy.

- [17/12/2026] Không dùng từ thừa nghĩa, như `nội dung chữ`. Lý do: nội dung vốn là chữ; từ thêm vào không mang thông tin.
- [17/12/2026] Không thay tham chiếu cụ thể bằng cụm mơ hồ: `cùng chủ đề`, `kể trên`, `cả hai` khi người đọc có thể hiểu sang thứ khác. Lý do: làm mất dữ kiện.
- [17/12/2026] Không dùng cấu trúc khẩu ngữ trong văn bản công việc: `ít ai… hơn`, `nhé`, `cứ`. Lý do: nghe suồng sã, thiếu trang trọng.

<!-- Mẫu: - [17/12/2026] Không dùng "…". Lý do: … -->

## Đã đổi thành quy tắc bắt buộc

Mục đã được người dùng skill đồng ý chuyển vào `SKILL.md`. Chỉ ghi tên để không ghi trùng.

- [17/12/2026] Từ tiếng Anh luôn có từ tiếng Việt trong ngoặc, ở mọi lần xuất hiện.
- [17/12/2026] Không lặp từ trong cùng câu hoặc ở câu liền kề.
- [17/12/2026] Không lặp từ: ngoại lệ cho danh từ chịu tác động của hành động, lặp tối đa một lần, chỉ một câu trong mỗi đoạn văn.
- [17/12/2026] Nhấn nhá: ngắt câu bằng dấu câu, tránh hai từ đứng cạnh ghép thành nghĩa khác.
- [17/12/2026] Soát chữ lần cuối trước khi trả kết quả: đối chiếu từng cụm với bản gốc, không để rơi chữ.
