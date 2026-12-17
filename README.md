# humanizer-ux-vi

A Claude skill that writes, edits and translates **Vietnamese** so it sounds like a skilled UX designer wrote it, not a machine or a literal translation.

It covers two kinds of writing:

- **Interface text (microcopy):** buttons, error messages, empty states, confirmation dialogs, form labels and hints, OTP screens, push notifications. It has extra guidance for banking and e-wallet apps, where clear wording is a matter of trust.
- **Everything else a designer writes:** slides, case studies, portfolio descriptions, research reports, work emails and messages, social posts, and English-to-Vietnamese translation.

Its default style is **formal, yet easy to understand and concise**: standard business vocabulary, no colloquial constructions, no padding. It names who and what instead of hinting (*giảm thiểu số lượng khách hàng bỏ luồng giữa chừng*, not *để ít ai bỏ dở hơn*). You can ask for a different tone at any time.

It speaks the language of UX/UI work. It knows which terms Vietnamese designers say in Vietnamese (*thiết kế*, *trải nghiệm người dùng*, *nghiên cứu người dùng*) and which they keep in English (*user flow*, *wireframe*, *prototype*, *pipeline*).

Created by **Vũ Thái Ngân**.

## Hard rules

Five rules apply to every piece of writing the skill produces. They override all its other guidance.

1. **Every English term gets its Vietnamese meaning in brackets, every time it appears:** `prototype (bản mẫu)`, `user flow (luồng người dùng)`. If a common Vietnamese word exists, the skill uses that instead. Names (Figma, VNPAY) and everyday abbreviations (QR, OTP, UX, UI) are exempt. Interface text uses Vietnamese only, because brackets would clutter the screen.
2. **No repeated words** in the same sentence or the sentence next to it. The skill fixes repetition by restructuring the sentence, never by swapping a technical term for a synonym, since renaming a concept makes readers think it is a different thing. One exception: when a verb must name the noun it acts on (*bỏ luồng*, not just *bỏ*), that noun may repeat once. Only one sentence per paragraph may use this exception, and the rest of that paragraph follows the strict rule. On slides, each slide counts as a paragraph.
3. **Pacing (nhấn nhá):** short sentences, with commas and full stops placed to guide the eye. The skill also checks every point where two words meet, because Vietnamese compounds so freely that neighbouring words can form an unintended meaning.
4. **A final check before any output.** After writing, the skill rereads its whole draft as a checker, not as the writer, including text kept unchanged from the original, and works through these steps in order:
   - **All facts are there.** It lists every fact in the source, including each relationship and cross-reference (*figure 4 uses the error rates from table 2*), and finds each one in the output. Multi-word terms such as *onboarding flow* must survive whole.
   - **Every fact is stated correctly.** A specific reference stays specific: *table 2* never becomes a vague *the same data*. A noun that points back says which one (*ảnh chụp màn hình ở hình 5*, not *các ảnh chụp*). Pronouns point to exactly one thing, and nothing is added or widened.
   - **No redundant words.** Each two-word phrase is tested: drop one word, is any meaning lost? If not, it goes (*copy* is *nội dung*, never *nội dung chữ*).
   - **One English word, one Vietnamese term.** Each English word maps to the single term Vietnamese designers actually use (*deck* → *bài thuyết trình*, *readout* → *báo cáo kết quả*). No extra words are squeezed into a sentence to explain an English nuance; if the nuance matters, it goes in the brackets or in a note. Between two translations, the shorter wins unless the longer adds a fact.
   - **Punctuation is easy to read.** Commas where the reader needs a pause, full stops to end ideas, long sentences split.
   - **Rules 1, 2, 3 and 5 and the memory file**, checked again, including the last word of every sentence.
   - **Back-translation.** The skill translates its output back into the source language, word for word, and lines it up with the original to catch anything **extra** (*nội dung chữ* comes back as "text content"), **missing** (*dùng cùng số liệu* comes back as "uses the same data", losing "table 2") or **shifted** (*để ít ai bỏ dở hơn* comes back as "so fewer people quit", the wrong register for "reduce drop-off").

   For long texts, it hands the whole output to a separate agent that hasn't seen the drafting, when that tool is available.

Before editing anything, the skill also reads the whole text once and marks every unclear heading and label. Wording in the original isn't assumed to be right: the original is the source of facts, not the standard for style.

5. **Every sentence must make sense on its own.** Each sentence, heading, label and table cell must be clear from itself and the sentence before it. If the reader would ask *of what? for what? which one? where?*, it gets fixed, even if the wording came from the original. There are three ways to fix it: state its function, describe the thing fully, or point to where it is in brackets (*xem mục 6, cột Trợ lý AI*). Category nouns such as *tài liệu, danh sách, kết quả, dữ liệu* always need their qualifier (*chốt danh sách* → *chốt danh sách luồng*). Every number carries its unit and says what it counts, including in sums and brackets (*13 + 11,5* becomes *13 ngày công chuẩn bị, 11,5 ngày công đánh giá 1 luồng ngắn*). The fix gets the same test, because *kiểm tra kết quả đếm* still leaves "counts of what?". In the final check, the skill lists the last phrase of every sentence, heading and cell and tests each one, instead of relying on a list of known bad words.

When rules conflict, facts come first, then readability, then no repetition, then style. The skill will repeat a word rather than lose or blur a fact, and notes where it did so.

## It learns from your corrections

The skill keeps a memory file, `memory.md`, and reads it before every task.

When you correct its output, it compares its version with yours, turns the difference into one reusable rule, and saves it with the date and a short before/after example. It confirms in one line (`Đã ghi nhớ: …`), and you can say *đừng ghi* to undo it. Next time it applies the rule without being asked.

When the correction is about how a term is translated, it also updates the vocabulary list (`references/ux-terms.md`), so every later text uses your term from the first draft.

Because the memory and the vocabulary list settle choices up front (how you translate a term, phrases you dislike), the skill often skips its longer reference guides, which saves tokens.

It does not save one-off requests, content changes (new facts, names, numbers) or private details. Anything that would override a hard rule needs your approval first.

## Example output

### Interface text: a money transfer screen

**Request:** *Soát chữ trên màn hình chuyển tiền này.*

| Vị trí | Hiện tại | Đề xuất | Lý do |
|---|---|---|---|
| Nút chính | Xác nhận | Chuyển 2.000.000 đ | Nút nói đúng kết quả, kèm số tiền |
| Lỗi số dư | Giao dịch thất bại | Số dư không đủ. Nạp thêm tiền hoặc nhập số nhỏ hơn. | Nói lý do và cách gỡ |
| Lỗi kết nối | Lỗi hệ thống (E503) | Chưa kết nối được tới ngân hàng. Tiền chưa bị trừ. Vui lòng thử lại sau ít phút. | Trấn an về tiền trước tiên |
| Ô nội dung | Nhập nội dung | Nhãn: `Nội dung chuyển tiền` · Gợi ý: `Tối đa 140 ký tự` | Nhãn không biến mất khi gõ; nói trước giới hạn |
| Hộp thoại | Bạn có chắc chắn? · Có / Không | Hủy lệnh chuyển tiền đang soạn? · Tiếp tục soạn / Hủy lệnh | Hai nút gọi đúng tên hai lựa chọn |

**Còn hỏi:** giới hạn 140 ký tự là giả định, cần đối chiếu với đặc tả thật.

### Translation: English to Vietnamese

**Request:** *Dịch sang tiếng Việt: "We redesigned the onboarding flow to reduce drop-off. Early usability tests show users complete sign-up 40% faster."*

> Chúng tôi đã thiết kế lại luồng onboarding (hướng dẫn ban đầu) để giảm thiểu số lượng khách hàng bỏ luồng giữa chừng. Các buổi usability testing (kiểm thử khả năng sử dụng) đầu tiên cho thấy người dùng hoàn tất đăng ký nhanh hơn 40%.

- Every phrase of the source is accounted for. "Onboarding flow" keeps both words: *luồng onboarding*, not just *onboarding*.
- "Reduce drop-off" is translated by meaning, in a formal register that names who and what: *giảm thiểu số lượng khách hàng bỏ luồng giữa chừng*.
- *Luồng* appears twice in the first sentence. That is the one allowed exception to the no-repetition rule: *bỏ* needs to say what is being abandoned, and the second sentence repeats nothing.
- The figure "40%" is kept exactly.

### Making stiff Vietnamese sound natural

**Request:** *Viết lại cho tự nhiên.*

**Before:**
> Trong bối cảnh chuyển đổi số đang diễn ra mạnh mẽ, việc tối ưu hóa trải nghiệm người dùng là vô cùng cần thiết. Do đó, chúng tôi đã tiến hành thực hiện việc nghiên cứu nhằm mục đích tìm hiểu các vấn đề mà người dùng gặp phải khi sử dụng tính năng chuyển tiền.

**After:**
> Chúng tôi nghiên cứu những khó khăn người dùng gặp phải khi chuyển tiền.

- The opening sentence was a warm-up that said nothing, so it was cut.
- "Tiến hành thực hiện việc nghiên cứu nhằm mục đích tìm hiểu" became a single verb.
- Nothing was added. The skill does not invent a sample size or a finding the original didn't have.

### Slides: titles that state the finding

**Request:** *Sửa slide này cho rõ.*

| Before | After |
|---|---|
| **Key findings** · 7 of 12 interviewees use a separate app to remind them to pay bills | **7/12 người được phỏng vấn dùng ứng dụng khác để nhắc trả hóa đơn** |

Someone who reads only the slide titles should still follow the story.

### Learning from a correction

An earlier draft of the translation above read *"thiết kế lại onboarding"*, dropping the word "flow". When this is pointed out, the skill fixes the text and ends with:

> Đã ghi nhớ: `onboarding flow` → `luồng onboarding (hướng dẫn ban đầu)`; khi dịch không làm rơi chữ nào của bản gốc.

It adds two entries to `memory.md` and uses them from then on:

```
| onboarding (khi bản gốc là `onboarding flow`) | luồng onboarding (hướng dẫn ban đầu) | mọi văn bản | 17/12/2026 |
- [17/12/2026] Không làm rơi chữ của bản gốc khi dịch, nhất là thuật ngữ nhiều chữ. …
```

This correction is also what led to hard rule 4, the final wording check.

## Installation

The skill is a folder that Claude Code and the Claude desktop app load from your skills directory.

```bash
git clone https://github.com/nganvu-1202/humanizer-ux-vi.git ~/.claude/skills/humanizer-ux-vi
```

Start a new Claude session. The skill loads on its own when you ask for Vietnamese writing, editing, translation or a microcopy review. You can also call it by name: *"dùng humanizer-ux-vi để…"*.

## Files

| File | What it holds |
|---|---|
| `SKILL.md` | The instructions: modes, steps, the five hard rules, the learning loop |
| `memory.md` | What the skill has learned from corrections |
| `references/components.md` | Writing each interface element, with examples |
| `references/banking.md` | Money, fees, OTP, security wording and transaction states |
| `references/voice.md` | Forms of address, tone by moment, consistency |
| `references/writing.md` | Everyday writing and English-to-Vietnamese translation |
| `references/slides.md` | Slides, case studies, short project descriptions |
| `references/ux-terms.md` | UX/UI vocabulary: what to say in Vietnamese, what to keep in English, and the Vietnamese to put in brackets. Grows with your corrections |
| `references/review.md` | An 18-point microcopy checklist tied to Nielsen's heuristics and WCAG 2.2 |

## What it will not do

- Add facts, figures or feelings the original doesn't have.
- Judge whether a text was written by AI, or try to get past AI detectors.
- Change legal or regulatory wording; it only comments on it.

## License

MIT, © 2026 Vũ Thái Ngân. You may use, change and share this skill, including commercially, as long as you keep the copyright notice. See [LICENSE](LICENSE).
