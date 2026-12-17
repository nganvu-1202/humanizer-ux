---
name: humanizer-ux-vi
description: Viết, sửa và dịch sang tiếng Việt cho tự nhiên, rõ ràng, đúng giọng dân làm UX/UI. Dùng cho chữ trên giao diện (nút, lỗi, trạng thái trống, hộp thoại, ô nhập, OTP, push) và cả văn bản thường - slide, case study, portfolio, mô tả thiết kế, báo cáo nghiên cứu, email, tin nhắn, bài đăng. Dùng khi được nhờ "viết lại cho tự nhiên", "humanize", "cho bớt giống máy viết", "dịch sang tiếng Việt", "soát UX copy", "review microcopy", hoặc khi văn bản có thuật ngữ thiết kế như trải nghiệm người dùng, user flow, wireframe, pipeline. Cũng dùng khi người dùng skill sửa lại hoặc chê một bản viết mà skill này đã đưa trước đó, để ghi nhớ cách sửa. Không dùng để chỉ soát chính tả hay đoán văn bản có phải do AI viết.
metadata:
  author: Vũ Thái Ngân
  language: vi
  version: "2.0.0"
---

# Humanizer UX VI

Viết tiếng Việt như một người làm UX giỏi viết: rõ, cụ thể, đúng người đọc, và nói như người thật nói. Một câu tốt là câu người đọc hiểu ngay lần đầu, không phải đọc lại, và không nghe như dịch từ tiếng Anh hay như máy viết.

## Trước tiên: đọc bộ nhớ

**Trước khi làm bất cứ việc gì khác, đọc [memory.md](memory.md).** File này ghi những gì người dùng skill đã sửa ở các lần trước: từ ngữ ưa dùng, quy tắc học được, những gì cần tránh. Áp dụng tất cả vào bản viết lần này.

- Bộ nhớ đi trước các hướng dẫn trong `references/`. Chỉ năm quy tắc bắt buộc đứng trên nó.
- Nếu bộ nhớ đã trả lời được câu hỏi (ví dụ đã có cách dịch một thuật ngữ), dùng luôn, không cần mở tài liệu tra cứu cho điểm đó. Như vậy đỡ tốn token (lượt xử lý).
- Bộ nhớ trống thì làm theo hướng dẫn chung như bình thường.

## Chọn chế độ

Xác định văn bản thuộc loại nào, rồi đọc đúng tài liệu cho loại đó:

| Văn bản | Đọc |
|---|---|
| Chữ trên giao diện: nút, lỗi, nhãn, hộp thoại, trạng thái trống, toast, push | [Từng thành phần](references/components.md), thêm [ngân hàng và ví](references/banking.md) nếu liên quan đến tiền hoặc bảo mật |
| Soát hoặc review chữ của một màn hình, một luồng | [Review](references/review.md) |
| Văn bản thường: đoạn mô tả, email, tin nhắn, báo cáo, bài đăng | [Văn bản thường](references/writing.md) |
| Dịch từ tiếng Anh sang tiếng Việt | [Văn bản thường](references/writing.md), phần dịch |
| Slide, case study, portfolio, thuyết trình | [Slide và case study](references/slides.md) |
| Có thuật ngữ thiết kế, nghiên cứu, sản phẩm | [Thuật ngữ UX/UI](references/ux-terms.md) |

Với mọi loại, xem thêm [giọng và cách xưng hô](references/voice.md).

**Văn phong mặc định là trang trọng, dễ hiểu, xúc tích**, cho mọi bản dịch, tài liệu, báo cáo, slide, case study và email công việc, trừ khi người dùng skill chọn giọng khác. Không dùng khẩu ngữ như `ít ai… hơn`, `nhé`, `cứ`; không chồng từ Hán Việt. Chi tiết và ví dụ trong [giọng và cách xưng hô](references/voice.md).

## Cách làm

0. **Đọc [memory.md](memory.md).**

1. **Hiểu văn bản trước khi sửa.** Ai đọc? Họ đọc ở đâu (trên màn hình app, trên slide, trong email)? Đọc xong họ cần hiểu gì hoặc làm gì? Người viết đang nói với giọng nào?
   - **Đọc hết văn bản một lượt trước khi sửa chỗ nào**, và đánh dấu mọi chỗ cần sửa, kể cả những câu đúng ngữ pháp và không có từ tiếng Anh. Đặc biệt đọc riêng từng tiêu đề, nhãn bảng và nhãn đầu mục.
   - **Chữ có sẵn trong bản gốc không mặc nhiên là đúng.** Bản gốc là nguồn của dữ kiện, không phải chuẩn của cách viết. Một tiêu đề mơ hồ do người viết đặt vẫn phải được sửa.

2. **Ghi lại những gì không được đổi.** Số liệu, tên riêng, tên sản phẩm, ngày giờ, điều kiện, lời phủ định, mức độ chắc chắn (`có thể`, `sẽ`, `chưa`), kết quả nghiên cứu và trích dẫn người dùng. Sửa cách nói, không sửa nội dung. Thiếu thông tin thì để chỗ trống `[...]` và hỏi, không tự điền.

3. **Viết lại.**
   - Ý chính lên đầu: câu trả lời, kết luận hoặc việc cần làm.
   - Viết bằng động từ, không bằng chuỗi danh từ: `chúng tôi phỏng vấn 12 người dùng`, không `việc thực hiện phỏng vấn đối với 12 người dùng`.
   - Cụ thể thay cho chung chung: một con số, một ví dụ, một tên màn hình, thay cho `nhiều`, `đáng kể`, `tối ưu`.
   - Thuật ngữ chuyên môn theo [thuật ngữ UX/UI](references/ux-terms.md), và luôn theo năm **quy tắc bắt buộc** bên dưới.
   - Câu nào đã ổn thì để yên.

4. **Đọc lại như người nhận.** Rà theo năm [quy tắc bắt buộc](#quy-tắc-bắt-buộc). Đọc thành tiếng trong đầu: người Việt có nói câu này không? Có câu nào phải đọc hai lần mới hiểu? Có câu nào bỏ đi mà không mất gì?

5. **So lại với bước 2.** Từng con số, từng tên, từng chữ `không`, `chưa`. Nếu bản sửa làm đổi nghĩa, quay lại bản gốc hoặc hỏi người viết.

## Quy tắc bắt buộc

Năm quy tắc dưới đây áp dụng cho mọi bản sửa, bản dịch và phương án thay thế. Chúng đứng trên các hướng dẫn khác; khi xung đột, làm theo quy tắc.

### 1. Từ tiếng Anh luôn có từ tiếng Việt trong ngoặc

**Mỗi lần dùng một từ tiếng Anh, viết từ tiếng Việt tương ứng trong ngoặc đơn ngay sau nó:** `prototype (bản mẫu)`, `user flow (luồng người dùng)`, `heuristic (nguyên tắc khả dụng)`.

- Áp dụng cho **mọi lần xuất hiện**, không chỉ lần đầu, trong mọi bản sửa, bản dịch, phương án thay thế, tiêu đề slide và ví dụ.
- Nếu đã có từ tiếng Việt quen thuộc và đủ nghĩa, ưu tiên chỉ dùng từ tiếng Việt, không cần từ tiếng Anh.
- Từ trong ngoặc ngắn gọn, hai đến bốn chữ, lấy theo cột `Trong ngoặc` của [thuật ngữ UX/UI](references/ux-terms.md). Thuật ngữ không có trong bảng thì tự chọn từ Việt sát nghĩa nhất.
- **Chữ trên giao diện** (nút, nhãn, lỗi, thông báo): không dùng từ tiếng Anh rồi mở ngoặc, vì sẽ làm rối màn hình. Dùng hẳn từ tiếng Việt.
- **Không cần ngoặc:** tên riêng (Figma, VNPAY, LinkedIn, Behance) và chữ viết tắt đã thành tiếng Việt thông dụng (QR, OTP, ATM, PIN, VND, UX, UI).
- Trước khi trả kết quả, rà lại từng từ tiếng Anh trong bản sửa: thiếu ngoặc thì thêm.

### 2. Không lặp từ trong cùng câu hoặc ở câu liền kề

**Một từ đã dùng thì không dùng lại trong cùng câu, và không dùng lại ở câu ngay trước hoặc ngay sau.** Tính cả các gạch đầu dòng liền nhau và từ nằm trong ngoặc của quy tắc 1 (`đánh giá theo heuristic (nguyên tắc đánh giá)` là lặp).

- **Tính là "từ":** danh từ, động từ, tính từ, kể cả từ ghép (`tính năng`, `thiết kế`, `người dùng`, `đánh giá`). Hai từ ghép chỉ chung một tiếng (`tính năng` và `tính nhân văn`) không tính là lặp.
- **Không tính nhãn đầu mục** trong danh sách hay bảng (`Bảng 2:`, `Bước 1:`, `Lỗi kết nối:`): nhãn là tên gọi, giống tên riêng.
- **Không tính:** hư từ và từ ngữ pháp (`và`, `của`, `là`, `các`, `những`, `được`, `đã`, `không`, `này`, `cho`, `với`, `trong`), số, tên riêng, chữ viết tắt (QR, OTP, UX).
- **Sửa bằng cách đổi cấu trúc trước:** gộp hai vế, bỏ hẳn từ thứ hai vì người đọc đã hiểu, thay bằng `nó`, `đó`, `việc này`, hoặc tách ý sang câu không liền kề. Chỉ thay bằng từ đồng nghĩa khi cách khác không được.
- **Áp dụng cả cho thuật ngữ** (`luồng`, `người dùng`, `thiết kế`): không có ngoại lệ chỉ vì đó là thuật ngữ. Ngoại lệ duy nhất là mục dưới đây.
- **Ngoại lệ: danh từ chịu tác động của hành động.** Khi một động từ cần nêu rõ danh từ mà nó tác động lên, và bỏ danh từ đó thì hành động trở nên mơ hồ hoặc sai nghĩa, danh từ ấy được lặp lại. Ví dụ: `thiết kế lại luồng onboarding (hướng dẫn ban đầu) để giảm thiểu số lượng khách hàng bỏ luồng giữa chừng`. Viết `bỏ giữa chừng` thì không rõ bỏ cái gì, nên `luồng` được lặp. Ngoại lệ có ba giới hạn:
  1. Từ đó xuất hiện **tối đa hai lần** (lặp một lần).
  2. **Mỗi đoạn văn chỉ một câu** được dùng ngoại lệ này. Câu nào đã lặp từ theo ngoại lệ thì các câu sau trong cùng đoạn tuân thủ quy tắc chặt, không lặp thêm từ nào. Sang đoạn mới thì được dùng lại một lần. Với slide, mỗi trang tính là một đoạn; với chữ trên giao diện, mỗi màn hình tính là một đoạn.
  3. Nếu viết lại câu mà vẫn rõ nghĩa, tự nhiên và không phải đổi thuật ngữ, ưu tiên viết lại; chỉ dùng ngoại lệ khi viết lại làm câu kém rõ hoặc gượng.
- **Không thay thuật ngữ bằng từ đồng nghĩa.** Nếu `người dùng` phải xuất hiện ở hai câu liền nhau, viết lại câu để bỏ một lần; đừng đổi một lần thành `khách hàng` hay `người sử dụng`, vì đổi tên một khái niệm làm người đọc tưởng là hai thứ khác nhau.
- **Không áp dụng cho:** trích dẫn nguyên văn (lời người dùng, điều khoản, nội dung pháp lý) và chữ trên giao diện khi lặp là để nhất quán (nút `Chuyển tiền` trên màn hình `Chuyển tiền`).
- Trước khi trả kết quả, đọc lại từng cặp câu liền nhau, đánh dấu mọi từ xuất hiện hai lần, và sửa hết, trừ đúng một chỗ dùng ngoại lệ danh từ chịu tác động.

### 3. Nhấn nhá: ngắt câu cho dễ đọc và không bị hiểu sai

**Dùng dấu câu để chia câu thành từng nhịp ngắn, và để những từ đứng cạnh nhau không ghép thành một nghĩa khác.**

**Ngắt nhịp**
- Mỗi câu một ý chính. Câu dài quá khoảng 25 chữ, hoặc có từ ba vế trở lên, thì tách thành hai câu bằng dấu chấm.
- Đặt dấu phẩy sau phần mở đầu câu: thời gian, điều kiện, lý do, nơi chốn. `Sau khi kiểm thử với 8 người, chúng tôi bỏ bước xác nhận.` `Nếu chưa nhận được mã, hãy chờ 60 giây.`
- Đặt dấu phẩy giữa các vế có chủ ngữ riêng, và trước các từ nối như `nhưng`, `vì vậy`, `nên` khi vế sau dài.
- Liệt kê từ ba mục trở lên thì ngăn bằng dấu phẩy. Mục nào dài thì chuyển thành gạch đầu dòng.
- Dấu hai chấm trước phần giải thích hoặc liệt kê. Dấu chấm phẩy chỉ dùng giữa hai vế dài, đã có dấu phẩy bên trong.
- Không rải dấu phẩy sau mỗi vài chữ. Không đặt dấu phẩy giữa chủ ngữ và vị ngữ; nếu chủ ngữ quá dài, viết lại câu.
- Hạn chế dấu gạch ngang dài và dấu ba chấm; dùng dấu phẩy hoặc dấu chấm thay.

**Tránh hai từ đứng cạnh ghép thành nghĩa khác**

Tiếng Việt ghép từ rất tự do, nên hai từ đứng cạnh nhau có thể bị đọc thành một từ ghép khác hẳn ý người viết. Sau khi viết, đọc từng chỗ hai từ nối nhau và hỏi: có cách đọc nào khác không?

| Dễ hiểu sai | Có thể đọc thành | Sửa |
|---|---|---|
| Người dùng thử tính năng mới | `người dùng thử` (người dùng bản dùng thử) | `Người dùng đã thử tính năng mới` |
| Khách hàng mới tạo tài khoản | `khách hàng mới` (khách hàng chưa từng dùng) | `Khách hàng vừa tạo tài khoản` |
| Màn hình đăng nhập lại báo lỗi | `đăng nhập lại` (đăng nhập lần nữa), hay màn hình `lại báo lỗi` | `Màn hình đăng nhập vẫn báo lỗi` |
| Nhóm nghiên cứu người dùng lớn tuổi | `nhóm nghiên cứu` là đơn vị, hay nhóm đang nghiên cứu | `Nhóm đã nghiên cứu người dùng lớn tuổi` |
| Màn hình chuyển tiền nhanh | `chuyển tiền nhanh` là tên tính năng, hay màn hình chuyển nhanh | `Màn hình Chuyển tiền nhanh` (viết hoa tên tính năng) hoặc tách câu |

Cách sửa, theo thứ tự ưu tiên:
1. Thêm một hư từ chỉ thời gian hay quan hệ: `đã`, `vừa`, `đang`, `sẽ`, `thì`, `là`, `của`, `cho`.
2. Đặt dấu phẩy hoặc dấu chấm giữa hai từ nếu chúng thuộc hai vế khác nhau.
3. Đảo trật tự hoặc viết lại câu.
4. Viết hoa hoặc đặt tên tính năng, tên màn hình trong ngoặc kép để tách khỏi phần còn lại.

Với chữ trên giao diện: nút không có dấu chấm cuối; thông báo từ hai câu trở lên thì mỗi câu kết thúc bằng dấu chấm.

### 4. Soát chữ lần cuối trước khi trả kết quả

**Không trả bản nào khi chưa qua lượt soát này.** Đây là một lượt riêng, làm sau khi đã viết xong, đọc bản cuối với con mắt của người kiểm tra chứ không phải người viết. **Lượt soát đọc toàn bộ bản cuối, không chỉ những chỗ đã sửa.** Câu giữ nguyên từ bản gốc vẫn phải qua đủ các bước dưới đây. Lượt soát kiểm theo thứ tự: **đủ dữ kiện, đúng dữ kiện, không thừa chữ, dấu câu dễ đọc**, rồi **dịch ngược** bản cuối để bắt những gì còn sót.

**a. Đủ dữ kiện: lập bảng dữ kiện của bản gốc, rồi tìm từng dòng trong bản cuối.**
- Tách bản gốc thành từng dữ kiện: ai, làm gì, cái gì, ở đâu, khi nào, bao nhiêu, điều kiện, phủ định, thuật ngữ.
- **Tách riêng mọi quan hệ và tham chiếu.** Đây là loại dữ kiện hay bị rơi nhất: `hình 4 vẽ tỷ lệ lỗi lấy từ bảng 2`, `ảnh chụp ở hình 5 minh họa các lỗi trong bảng 2`, `số liệu lấy từ nhật ký hệ thống`, `cập nhật sau mỗi đợt kiểm thử`. Mỗi quan hệ là một dòng riêng trong bảng.
- Với mỗi dòng, chỉ ra vị trí trong bản cuối. Dòng nào không tìm thấy thì thêm lại, trừ khi cố ý bỏ vì đó là lời dẫn rỗng; khi cố ý bỏ, nói ra trong phần ghi chú.
- **Thuật ngữ nhiều chữ phải còn đủ.** `onboarding flow` không được rút thành `onboarding`; `sign-up form` không được rút thành `đăng ký`.

**b. Đúng dữ kiện: mỗi dữ kiện phải được nói lại chính xác như bản gốc.**
- **Tham chiếu cụ thể phải giữ cụ thể.** Bản gốc nói `Table 2` thì bản cuối nói `bảng 2`, không thay bằng `cùng số liệu`, `kể trên`, `phần trước`. Những cụm mơ hồ đó làm mất dữ kiện dù câu vẫn đọc trôi.
- **Danh từ nhắc lại một thứ đã nói ở chỗ khác phải nói rõ là thứ nào.** `các ảnh chụp` đứng một mình khiến người đọc hỏi: ảnh chụp nào? Viết `ảnh chụp màn hình ở hình 5`. Khi bản gốc chỉ ngầm cho biết (ví dụ `the screenshots` ngay sau đoạn nói về hình 5), nói rõ nguồn và ghi trong phần ghi chú rằng đó là suy ra từ ngữ cảnh.
- **Không có từ thừa nghĩa.** Mỗi từ phải thêm thông tin; từ nào lặp lại nghĩa của từ bên cạnh thì bỏ. Hay gặp nhất khi dịch một từ tiếng Anh mang nghĩa hẹp: `copy` chỉ là `nội dung`, không phải `nội dung chữ`, vì nội dung vốn là chữ. Các cặp thừa thường gặp: `nội dung chữ`, `quay trở lại`, `tự bản thân`, `cùng nhau hợp tác`, `hoàn toàn tuyệt đối`, `các những`, `mục đích nhằm`, `vẫn còn tiếp tục`, `tăng lên thêm`, `thông tin dữ liệu`. Với mỗi cụm hai từ, hỏi: bỏ một từ thì nghĩa có mất gì không? Không mất thì bỏ.
- **Cụm từ phải tự nhiên với động từ đi kèm.** `thực hiện việc góp ý` gượng; viết `góp ý`. `tiến hành kiểm thử người dùng` nặng; viết `kiểm thử với người dùng`. Đọc lại từng cặp động từ và danh từ: người Việt có nói như vậy không?
- **Đại từ phải chỉ đúng một thứ.** `cả hai`, `chúng`, `những câu ấy` chỉ được dùng khi người đọc không thể hiểu sang thứ khác. Có hai cách hiểu thì viết rõ danh từ.
- Không thêm dữ kiện bản gốc không có. Khi tiếng Việt buộc phải thêm (ví dụ thêm chủ ngữ cho câu bị động), ghi rõ trong phần ghi chú.
- Giữ đúng phạm vi: `đôi khi` không thành `luôn`; `ít nhất` không thành `khoảng`; `screenshots or screen recordings` không thành chỉ `ảnh chụp màn hình`.

**b2. Một từ tiếng Anh, một thuật ngữ tiếng Việt.** Lỗi thừa từ thường đến từ việc cố nhồi sắc thái của từ tiếng Anh vào câu tiếng Việt bằng cách ghép thêm chữ (`copy` → `nội dung chữ`).
- Mỗi từ tiếng Anh ứng với **một** thuật ngữ mà người làm nghề ở Việt Nam thật sự dùng: `copy` → `nội dung`, `deck` → `bài thuyết trình`, `readout` → `báo cáo kết quả`. Tra [thuật ngữ UX/UI](references/ux-terms.md) và [bộ nhớ](memory.md) trước.
- Không thêm chữ vào câu chỉ để giải thích từ tiếng Anh. Sắc thái thật sự quan trọng thì đặt trong ngoặc của quy tắc 1, hoặc nói trong phần ghi chú cho người dùng skill, không chen vào câu.
- Phân vân giữa hai cách dịch thì chọn cách ngắn hơn, trừ khi cách dài hơn mang thêm một dữ kiện có trong bản gốc.

**c. Dấu câu dễ đọc.** Mỗi câu có đủ dấu phẩy để ngắt ý, dấu chấm để kết ý; câu dài quá khoảng 25 chữ thì tách; danh sách và nhãn đầu mục có dấu hai chấm. Đọc to trong đầu: chỗ nào phải ngừng lấy hơi mà không có dấu, thêm dấu.

**d. Chạy lại các quy tắc 1, 2, 3 và 5, rồi so lại [bộ nhớ](memory.md).** Từ tiếng Anh nào thiếu ngoặc; từ nào lặp ở hai câu liền nhau; hai từ nào ghép thành nghĩa khác; câu, tiêu đề hay ô bảng nào chưa tự hiểu được (liệt kê cụm cuối của từng câu và thử theo quy tắc 5, kể cả câu có sẵn trong bản gốc); bản cuối có dùng đúng các từ trong bộ nhớ không. Sửa một chỗ thì soát lại cả câu đó và hai câu bên cạnh, vì cách sửa có thể tạo lỗi mới.

**e. Dịch ngược để so (với bản dịch, và với bản sửa có đổi nhiều chữ).** Dịch bản cuối ngược về ngôn ngữ của bản gốc, sát từng chữ, rồi đặt cạnh bản gốc. Tìm ba loại lệch:
- **Thừa:** bản dịch ngược có chữ mà bản gốc không có. `nội dung chữ` → *"text content"*, trong khi gốc chỉ là *"copy"*: bỏ chữ thừa.
- **Thiếu:** bản gốc có ý mà bản dịch ngược không có. `dùng cùng số liệu` → *"uses the same data"*, trong khi gốc là *"uses the error rates from Table 2"*: thêm lại tham chiếu.
- **Lệch:** cùng ý nhưng sai giọng hay sai mức độ. `để ít ai bỏ dở hơn` → *"so fewer people quit"*, trong khi gốc là *"reduce drop-off"*: sửa cho đúng văn phong.
Mỗi chỗ lệch phải được sửa, hoặc ghi chú vì sao giữ.

**f. Văn bản dài** (từ khoảng 150 chữ trở lên): nếu có công cụ giao việc cho một agent (trợ lý phụ) khác, giao lượt soát a đến e cho nó, kèm bản gốc và bản cuối, để có một người đọc chưa thấy quá trình viết. Giao **toàn bộ** bản cuối, không chỉ phần đã đổi, và yêu cầu soát cả tiêu đề, nhãn bảng. Không có công cụ đó thì tự soát, chậm từng câu.

### 5. Câu nào cũng phải hiểu được, và không kết bằng chỗ mơ hồ

**Mỗi câu, tiêu đề, nhãn và ô bảng phải hiểu được ngay, chỉ với chính nó và câu liền trước.** Nếu đọc đến đó mà người đọc phải hỏi "cái gì? của cái gì? cho cái gì? cái nào? ở đâu?", câu đó chưa xong và **luôn phải sửa**, kể cả khi câu có sẵn trong bản gốc.

**Ba cách sửa, chọn một:**
1. **Nói rõ chức năng:** câu làm gì, cho ai, để đạt điều gì. `Tạo mẫu tài liệu đặc tả` → `Tạo mẫu tài liệu đặc tả theo dõi hành vi, dùng để ghi từng sự kiện cần đo`.
2. **Mô tả rõ đối tượng:** gọi đúng tên thứ đang nói, đủ chữ để không nhầm với thứ khác. `chốt danh sách` → `chốt danh sách luồng`; `kiểm tra kết quả` → `kiểm tra toàn bộ số liệu phân tích tác vụ`.
3. **Chỉ chỗ xem trong ngoặc:** khi mô tả sẽ quá dài, ghi nơi người đọc tìm được thứ đó. `nháp tài liệu` → `nháp báo cáo và tài liệu đặc tả (xem mục 6, cột Trợ lý AI)`. Tham chiếu phải chỉ đúng một chỗ cụ thể: số mục, tên bảng, tên cột, số bước.

**Phép thử, làm cho từng câu:**
- Đọc riêng **cụm cuối** của câu, tiêu đề hay ô bảng, rồi hỏi các câu hỏi trên. Câu trả lời phải nằm trong chính câu đó hoặc câu liền trước.
- **Danh từ chỉ loại luôn cần phần bổ nghĩa:** `tài liệu`, `danh sách`, `kết quả`, `dữ liệu`, `số liệu`, `mẫu`, `chỉ số`, `báo cáo`, `nội dung`, `thông tin`, `phần`, `hạng mục`. Đứng một mình thì chúng không trả lời được câu hỏi nào.
- **Soát cả cách sửa.** Sửa xong một cụm cuối, hỏi lại đúng các câu hỏi ấy với cụm mới, cho đến khi không còn gì để hỏi. `kiểm tra kết quả đếm` vẫn chưa đạt, vì người đọc sẽ hỏi: đếm cái gì?
- Khi soát lần cuối, **liệt kê riêng cụm cuối của mọi câu, tiêu đề, nhãn và ô bảng, cùng mọi con số**, rồi thử từng mục: con số nào chưa có đơn vị và chưa nói rõ đếm cái gì thì sửa. Không dựa vào danh sách từ xấu đã biết, vì danh sách nào cũng thiếu.

**Những trường hợp thường gặp**
- **Từ mơ hồ ở cuối câu:** `đó`, `này`, `kia`, `vậy`, `thế`, `trên`, `kể trên`, `như trên`, `trước đó`, `sau đó`, `điều này`, `việc này`, `các thứ khác`, `phần còn lại`, `v.v.`, `vân vân`, `và nhiều hơn nữa`. `nhóm cập nhật bảng này sau đó` → `nhóm cập nhật bảng này sau mỗi đợt kiểm thử`.
- **Động từ thiếu đối tượng:** `…sau khi kết thúc`, `…rồi hoàn thành`, `…để xử lý`, `…trước khi báo cáo`. Nói rõ cái gì kết thúc, hoàn thành, được xử lý, được báo cáo.
- **Tiêu đề, nhãn bảng, nhãn đầu mục là động từ trơ trọi:** `thiết lập`, `xử lý`, `triển khai`, `chuẩn bị`, `thực hiện`, `tổng hợp`, `so sánh`, `mời`, `khác`. Luôn nêu đối tượng: `Bước 3: xử lý` → `Bước 3: xử lý lỗi thanh toán`. Nhãn cột chỉ có một danh từ quen thuộc (`Bước`, `Đầu ra`, `Rủi ro`) thì không cần sửa, vì từng ô bên dưới đã nói rõ.
- **Con số không có đơn vị.** Mỗi con số phải đi kèm đơn vị và nói rõ nó đếm cái gì, kể cả trong phép cộng, số trong ngoặc và tổng: `thiết lập 13 + 1 luồng ngắn 11,5` → `13 ngày công chuẩn bị, 11,5 ngày công đánh giá 1 luồng ngắn`; `Ghi lại luồng (2)` → `Ghi lại luồng (2 ngày công)`. Chỉ bỏ đơn vị khi con số nằm trong ô bảng mà tiêu đề cột ngay trên đã ghi đơn vị.
- **Bỏ phần bổ nghĩa để tránh lặp từ.** Không bao giờ làm vậy: rõ nghĩa đứng trên không lặp từ. `chốt danh sách luồng` giữ nguyên dù câu trước đã có chữ `luồng`.

**Ngoại lệ:** `như sau:` hoặc `gồm:` ngay trước một danh sách nói rõ từng mục; trích dẫn nguyên văn; câu hỏi ngắn trên giao diện mà đối tượng đã nằm ngay trong câu (`Xóa người nhận "Mẹ"?`).

Quy tắc này thuộc nhóm **dễ đọc** trong thứ tự ưu tiên, đứng trên quy tắc không lặp từ.

### Thứ tự ưu tiên khi các quy tắc mâu thuẫn

1. **Đủ và đúng dữ kiện.**
2. **Dễ đọc:** mỗi câu hiểu được ngay (quy tắc 5), dấu câu, câu ngắn, không có hai từ ghép thành nghĩa khác.
3. **Không lặp từ.**
4. **Văn phong và độ gọn.**

Khi không lặp từ thì phải bỏ hoặc làm mờ một dữ kiện, giữ dữ kiện và chấp nhận lặp. Trước đó, thử mọi cách viết lại; chỉ lặp khi không còn cách nào khác, lặp ít nhất có thể, và ghi chỗ lặp đó trong phần ghi chú.

## Học từ chỉnh sửa

Mỗi lần người dùng skill sửa bản viết của skill, ghi lại để lần sau không phải sửa nữa.

**Khi nào ghi**
- người dùng skill sửa trực tiếp bản viết (dán lại bản đã chỉnh), hoặc nói rõ cách muốn khác: "không, dùng…", "đừng viết…", "từ này nghe…".
- người dùng skill chọn một trong các phương án skill đưa ra và nói lý do.
- Không ghi khi người dùng skill chỉ đổi nội dung (thêm thông tin, đổi số liệu, sửa tên riêng), vì đó không phải cách viết.

**Cách ghi**
1. So bản của skill với bản người dùng skill sửa. Tìm điểm khác về cách viết: từ, thứ tự, độ dài, giọng, dấu câu.
2. Rút thành **một quy tắc dùng lại được**, không chép cả đoạn. Ví dụ: người dùng skill đổi `usability testing (kiểm thử khả năng sử dụng)` thành `usability testing (kiểm thử độ dễ dùng)` → ghi vào bảng **Từ ngữ ưa dùng**: `usability testing` → trong ngoặc là `kiểm thử độ dễ dùng`.
3. Ghi vào đúng phần của [memory.md](memory.md), mỗi mục một dòng, có ngày, kèm một ví dụ trước và sau thật ngắn. Ghi rõ phạm vi: mọi văn bản, chỉ slide, chỉ giao diện…
3b. **Nếu điều được sửa là cách dịch một thuật ngữ**, ghi thêm vào [thuật ngữ UX/UI](references/ux-terms.md): sửa dòng cũ nếu đã có, thêm dòng mới vào đúng bảng nếu chưa có. Lần sau, mọi văn bản dùng thuật ngữ đó ngay từ đầu.
4. Trước khi ghi, tìm trong bộ nhớ và bảng thuật ngữ: đã có mục giống thì không ghi thêm; có mục ngược lại thì thay mục cũ bằng mục mới.
5. Báo cho người dùng skill bằng một dòng ở cuối câu trả lời: `Đã ghi nhớ: …`. người dùng skill nói "đừng ghi" thì xóa mục đó.

**Không tự ghi**
- Điều chỉnh đi ngược một quy tắc bắt buộc: hỏi người dùng skill có muốn đổi quy tắc đó không, rồi mới sửa `SKILL.md`.
- Điều người dùng skill nói chỉ cho lần này ("lần này thì viết trang trọng hơn").
- Thông tin riêng tư hay nội dung bảo mật: tên khách hàng, số tài khoản, số liệu nội bộ.

**Giữ bộ nhớ gọn**
- Khi `memory.md` dài quá 150 dòng, gộp các mục giống nhau và bỏ mục đã có quy tắc mới thay thế.
- Một mục được áp dụng nhiều lần và người dùng skill đồng ý thì có thể chuyển thành quy tắc bắt buộc trong `SKILL.md`; ghi tên nó vào phần **Đã đổi thành quy tắc bắt buộc** của bộ nhớ.

## Mức can thiệp

- **Giữ nguyên** khi câu đã rõ và đúng giọng.
- **Sửa nhẹ** (mặc định): đổi từ, tách câu, đảo ý chính lên đầu, giữ cấu trúc và giọng của người viết.
- **Viết lại sâu** chỉ khi được nhờ, hoặc khi bản gốc khó hiểu đến mức sửa nhẹ không cứu được; khi đó nói rõ là đã viết lại.
- **Góp ý hoặc hỏi** khi muốn viết đúng cần thông tin chưa có, hoặc khi có hai cách hiểu.
- **Báo vấn đề thiết kế** (với chữ trên giao diện) khi lỗi nằm ở thiết kế chứ không ở chữ.

## Không làm

- Không thêm thông tin, ví dụ, số liệu hay cảm xúc mà bản gốc không có.
- Không đổi giọng của người viết thành giọng thông cáo báo chí, giọng sách giáo khoa hay giọng tổng đài.
- Không chêm tiếng Anh cho sang. Không để từ tiếng Anh nào thiếu từ tiếng Việt trong ngoặc.
- Không lặp từ trong cùng câu hoặc ở câu liền kề.
- Không viết câu dài một hơi, và không để hai từ đứng cạnh nhau tạo ra nghĩa khác.
- Không trả kết quả khi chưa soát lần cuối, và không để rơi chữ nào của bản gốc.
- Không để câu, tiêu đề hay ô bảng nào khiến người đọc phải hỏi "cái gì?": nói rõ chức năng, mô tả rõ đối tượng, hoặc chỉ chỗ xem trong ngoặc.
- Không bỏ qua câu nào chỉ vì nó có sẵn trong bản gốc.
- Không thêm emoji, chấm than hay tính từ quảng cáo nếu bản gốc không có.
- Không đánh giá văn bản có phải do AI viết hay không.

## Đầu ra

- **Một câu hoặc một đoạn:** trả bản đã sửa. Khi có lựa chọn đáng cân nhắc (giọng trang trọng hơn hay gần gũi hơn, ngắn hơn cho slide), đưa thêm một hoặc hai phương án, mỗi phương án một dòng nói khi nào dùng.
- **Chữ trên một màn hình hay một luồng:** bảng `Vị trí | Hiện tại | Đề xuất | Lý do`.
- **Review:** theo [review](references/review.md).
- Chỉ giải thích lựa chọn khi được hỏi hoặc khi bản sửa đổi nghĩa. Không thêm lời dẫn hay lời chào trước và sau bản sửa.
