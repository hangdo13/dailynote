---
title: "dailynote"
template: prd
version: 1.5.0
status: final
created: "2026-12-23"
updated: "2026-12-23"
sources: ["Trao đổi với Hannah trong chat, 2026-12-23"]
---

# dailynote

Chỗ nào ghi `[ASSUMPTION: ...]` là đề xuất của John, dùng làm mặc định cho đến khi Hannah sửa.

## Table of Contents

- [Problem and users](#problem-and-users): app này là gì, cho ai
- [OKRs](#okrs): thế nào là đáng dùng
- [Scope and non-goals](#scope-and-non-goals): làm gì, để sau, không làm
- [Invariants](#invariants): những điều luôn phải đúng
- [Shared nouns and seams](#shared-nouns-and-seams): task, goal, tag, budget nghĩa là gì
- [Journeys](#journeys): một ngày, một tuần, một tháng dùng app
- [Capabilities Matrix](#capabilities-matrix): khả năng nào thuộc phần nào
- [Epic map](#epic-map): ba phần và thứ tự làm
- [Deferred decisions and risks](#deferred-decisions-and-risks): câu hỏi còn mở và rủi ro

## Problem and users

Người đọc bản này là Hannah và các agent sẽ thiết kế và viết code.

Hiện việc cần làm, cân nặng, số đo và chi tiêu của Hannah chưa được ghi ở đâu. dailynote gom cả ba vào một chỗ, giúp Hannah đi tới goal của tuần và tháng, chăm lo sức khỏe và giữ chi tiêu trong budget.

- **Người dùng:** chỉ một mình Hannah, trên iPhone.
- **Nền tảng:** web app thêm vào màn hình chính của iPhone, miễn phí. Hannah chọn cách này thay cho app iPhone trả phí Apple 99 USD mỗi năm.
- **Ba phần của app:** Kế hoạch, Chi tiêu, Sức khỏe. Hannah đã chọn ba tên này, và app hiển thị đúng ba tên này.
- **Kế hoạch và Sức khỏe tách riêng:** Kế hoạch chủ yếu để lưu task, việc cần làm mỗi ngày trong đời sống. Goal tuần và tháng là phần phụ, giúp nhóm các task lại. Mục tiêu cân nặng và số đo chỉ nằm trong Sức khỏe, có cách theo dõi riêng.
- **Điểm xuất phát:** repo chưa có code, và không có dữ liệu cũ cần chuyển sang.

## OKRs

**Mục tiêu: việc ghi chép trở thành thói quen và giúp Hannah đạt goal.**

[ASSUMPTION: toàn bộ các số trong bảng]

| ID | Đo điều gì | Hôm nay | Tạm được | Tốt | Xuất sắc | Cách đo | Epic |
|---|---|---|---|---|---|---|---|
| OKR-1 | **Ghi đều:** số ngày có ghi ít nhất một task hoặc khoản chi, trong 30 ngày đầu | 0 | 15 | 22 | 28 | Đếm từ dữ liệu trong app, xem sau 30 ngày | E01, E02 |
| OKR-2 | **Tiến độ goal:** % trung bình của các goal tháng khi hết tháng | Chưa có | 40% | 60% | 80% | Tiến độ goal trong app, xem cuối tháng | E01 |
| OKR-3 | **Giữ budget:** số tháng không vượt budget, trong 3 tháng đầu | Chưa có | 1 | 2 | 3 | Chi tiêu so với mọi budget đã cài trong app, xem cuối mỗi tháng | E02 |
| OKR-4 | **Theo dõi sức khỏe:** số tuần có cập nhật cân nặng hoặc số đo, trong 8 tuần đầu | 0 | 4 | 6 | 8 | Đếm từ dữ liệu trong app, xem sau 8 tuần | E03 |

Số đối trọng: nếu mỗi goal chỉ có một, hai task quá dễ thì tiến độ goal (OKR-2) cao nhưng không có ý nghĩa, nên xem kèm số task trong mỗi goal.

## Scope and non-goals

**Làm bây giờ**

- Ghi task mỗi ngày, đánh dấu khi xong. Một task có thể có nhiều subtask.
- Lên plan và đặt goal cho tuần và tháng. Mỗi goal gồm các task, và tiến độ tính theo số task đã xong.
- Task lặp lại, ví dụ 3 lần mỗi tuần thì tính là 3 task. [ASSUMPTION]
- Gắn tag đơn giản cho task và khoản chi, ví dụ Bản thân, Gia đình, Nhà cửa.
- Ghi chi tiêu mỗi ngày và xem đã chi bao nhiêu.
- Cài budget tháng theo cách người dùng chọn: một budget chung, hoặc mỗi tag một budget. [ASSUMPTION: có thể dùng cả hai cùng lúc]
- Ghi cân nặng và số đo, bắt đầu từ mức ban đầu. Số đo không bắt buộc ghi.
- Chọn mục tiêu cân nặng: giảm cân, giữ cân hoặc tăng cân. Đặt mức mong muốn, và đặt mức tiếp theo khi đã đạt.
- Đặt ngày muốn đạt, app nhắc nhẹ khi tốc độ quá gấp. [ASSUMPTION]
- Nhắc cập nhật cân nặng và số đo mỗi tuần, nhắc cài budget mỗi tháng, đặt qua Lịch của iPhone. [ASSUMPTION: nhắc cài budget vào đầu tháng]
- Báo trong app khi chi tiêu gần chạm hoặc vượt budget.
- Xuất dữ liệu ra một file và nạp lại từ file đó. [ASSUMPTION: Hannah muốn có tính năng này]

**Để sau**

- Goal dài hơn một tháng, khi Hannah thấy goal tháng không đủ.
- Thu nhập và mục tiêu tiết kiệm, khi Hannah đã quen ghi chi tiêu. [ASSUMPTION]
- App iPhone thật có thông báo riêng, khi Hannah đã dùng đều và thấy đáng trả phí.

**Không làm**

- Nối mục tiêu Sức khỏe với goal hoặc task của Kế hoạch.
- Tài khoản, đăng nhập, nhiều người dùng.
- Đồng bộ hoặc sao lưu dữ liệu lên cloud.
- Kết nối ngân hàng, tư vấn y tế. [ASSUMPTION]

## Invariants

- **INV-1 — Dữ liệu ở trên máy:** The dailynote app shall store Hannah's data only on Hannah's iPhone.
- **INV-2 — Dùng được khi mất mạng:** IF the iPhone has no network connection, THEN the dailynote app shall save every new record. [ASSUMPTION]
- **INV-3 — Cập nhật không mất dữ liệu:** IF a new app version changes the data format, THEN the dailynote app shall keep every existing record. [ASSUMPTION]
- **INV-4 — File xuất đầy đủ:** The dailynote app shall include every stored record in the export file. [ASSUMPTION]

File xuất chỉ được tạo khi Hannah bấm xuất, và Hannah tự chọn nơi giữ file.

## Shared nouns and seams

| Tên | Là gì | Trạng thái |
|---|---|---|
| Task | Một việc cần làm trong một ngày, có tag, có thể thuộc một goal [ASSUMPTION: mỗi task thuộc tối đa một goal] | Chưa xong, đã xong |
| Subtask | Một bước nhỏ trong một task | Chưa xong, đã xong |
| Goal | Điều Hannah muốn đạt trong một tuần hoặc một tháng, gồm nhiều task. Task không bắt buộc phải thuộc goal. Không dùng cho cân nặng và số đo | Đang làm, đã đạt |
| Tag | Nhãn đơn giản gắn vào task và khoản chi [ASSUMPTION: dùng chung một bộ, Hannah tự thêm được] | |
| Khoản chi | Số tiền đã chi trong một ngày, có tag [ASSUMPTION: tính bằng VND] | |
| Budget | Số tiền tối đa muốn chi trong một tháng, đặt chung cho mọi khoản chi hoặc riêng cho một tag | Trong mức, gần chạm, vượt |
| Số đo | Cân nặng và số đo cơ thể tại một ngày. Lần nhập đầu tiên là mức bắt đầu | |
| Mục tiêu cân nặng | Hướng Hannah chọn cho cân nặng | Giảm cân, giữ cân, tăng cân |
| Mức mong muốn | Cân nặng hoặc số đo Hannah muốn đạt, khác với goal của phần Kế hoạch | Đang theo, đã đạt |

**Cách tính tiến độ goal:** số task đã xong chia cho tổng số task của goal. Goal có 10 task, xong 5 task thì tiến độ là 50%. Subtask không tính riêng vào tiến độ. [ASSUMPTION: task có subtask được tính là xong khi mọi subtask đã xong]

**Điểm chạm bên ngoài:** Lịch của iPhone. dailynote tạo lịch nhắc lặp lại, Hannah thêm vào Lịch một lần. Lịch nhắc không chứa số cân, số đo hay số tiền.

## Journeys

- **UJ-1 — Một ngày:** Hannah mở app, xem các task hôm nay (E01), đánh dấu task đã xong và thấy tiến độ goal tăng (E01). Mua gì thì ghi khoản chi kèm tag (E02), và app báo nếu gần chạm budget (E02).
- **UJ-2 — Một tuần:** Hannah đặt goal tuần và chia thành task (E01). Lịch iPhone nhắc, Hannah ghi cân nặng và số đo rồi xem thay đổi so với tuần trước và còn cách mức mong muốn bao nhiêu (E03).
- **UJ-3 — Một tháng:** Lịch iPhone nhắc, Hannah cài budget tháng mới (E02), xem tháng trước chi vào tag nào nhiều (E02) và đặt goal tháng (E01).

[ASSUMPTION: ba luồng trên do John dựng từ lời kể của Hannah]

## Capabilities Matrix

| ID | Khả năng | Epic | OKR |
|---|---|---|---|
| CAP-1 | **Task và subtask** | E01 | OKR-1 |
| CAP-2 | **Goal tuần và tháng** | E01 | OKR-2 |
| CAP-3 | **Tag dùng chung** | E01, E02 | OKR-1 |
| CAP-4 | **Ghi chi tiêu** | E02 | OKR-1, OKR-3 |
| CAP-5 | **Budget và cảnh báo** | E02 | OKR-3 |
| CAP-6 | **Cân nặng, số đo và mức mong muốn** | E03 | OKR-4 |
| CAP-7 | **Lịch nhắc** | E02, E03 | OKR-3, OKR-4 |
| CAP-8 | **Xuất và nạp dữ liệu** | E01, E02, E03 | OKR-1 |

## Epic map

[ASSUMPTION: làm E01 trước, vì tag và cách lưu dữ liệu ở đây được hai phần kia dùng lại]

### E01: Kế hoạch

- Sở hữu CAP-1, CAP-2, CAP-3, CAP-8.
- Hannah mở app từ màn hình chính, thấy ngay task hôm nay và ghi thêm task. Khi cần thì đặt goal tuần và tháng.
- Kiểm tra được: goal có 10 task, đánh dấu xong 5 task thì hiện 50%.
- Tác động OKR-1, OKR-2. Không cần epic nào khác.

Saved for this epic:

- Task chưa xong khi hết ngày thì ở lại ngày cũ. Mỗi ngày bắt đầu với danh sách mới, muốn làm tiếp thì Hannah tự chuyển task sang ngày khác.

### E02: Chi tiêu

- Sở hữu CAP-4, CAP-5, và lịch nhắc cài budget của CAP-7.
- Hannah ghi khoản chi, chọn budget chung hoặc budget theo tag, và biết còn bao nhiêu trong từng budget.
- Kiểm tra được: ghi một khoản chi làm vượt budget chung hoặc budget của tag đó thì app báo ngay.
- Tác động OKR-1, OKR-3. Cần tag và cách lưu dữ liệu từ E01.

### E03: Sức khỏe

- Sở hữu CAP-6, và lịch nhắc hằng tuần của CAP-7.
- Hannah ghi cân nặng và số đo mỗi tuần, xem thay đổi theo thời gian.
- Kiểm tra được: với mục tiêu giảm cân hoặc tăng cân, khi cân nặng ghi vào đạt mức mong muốn, app hiện chỗ nhập mục tiêu tiếp theo.
- Tác động OKR-4. Cần cách lưu dữ liệu từ E01.

Saved for this epic:

- Khi bắt đầu, nhập cân nặng bắt đầu và số đo bắt đầu.
- Sau đó có thể nhập cân nặng mong muốn và số đo mong muốn.
- Khi đạt được mức đó, app mới hiển thị chỗ nhập mục tiêu tiếp theo.
- [ASSUMPTION: cân nặng và từng số đo có mức mong muốn riêng, đạt cái nào thì đặt tiếp cái đó]
- Các số đo không bắt buộc ghi. Bỏ trống số nào cũng lưu được.
- Cho phép chọn mục tiêu giữ cân, tăng cân, giảm cân.
- [ASSUMPTION: đổi được mục tiêu và mức mong muốn bất cứ lúc nào]
- [ASSUMPTION: giảm cân đạt khi cân nặng bằng hoặc thấp hơn mức mong muốn, tăng cân đạt khi bằng hoặc cao hơn]
- [ASSUMPTION: giữ cân nghĩa là ở trong khoảng 1,5 kg quanh mức muốn giữ. Mục tiêu này không có lúc "đạt xong", app chỉ báo khi ra khỏi khoảng đó]
- [ASSUMPTION: tốc độ tham khảo khi nhắc nhẹ là giảm khoảng 0,5 đến 0,9 kg mỗi tuần ([CDC](https://www.cdc.gov/healthy-weight-growth/losing-weight)), tăng khoảng 0,25 đến 0,5% cân nặng mỗi tuần, số này dành cho người tập thể hình ([Iraki, 2019](https://pubmed.ncbi.nlm.nih.gov/31247944/))]

Số đo khi tập gym, cách đo theo [ExRx, dẫn ACSM](https://exrx.net/Testing/Circumferences):

| Số đo | Hiện sẵn hay thêm khi cần [ASSUMPTION] | Đo ở đâu |
|---|---|---|
| Eo | Hiện sẵn | Chỗ nhỏ nhất, trên rốn |
| Hông | Hiện sẵn | Chỗ lớn nhất của hông hoặc mông |
| Ngực | Hiện sẵn | Ngang núm vú |
| Bắp tay | Hiện sẵn | Giữa vai và khuỷu tay, thả lỏng tay |
| Đùi | Hiện sẵn | Chỗ lớn nhất, ngay dưới mông |
| Bụng | Thêm khi cần | Ngang rốn |
| Bắp chân | Thêm khi cần | Chỗ lớn nhất giữa gối và cổ chân |
| Vai | Thêm khi cần | Chỗ lớn nhất quanh hai vai |
| Cẳng tay | Thêm khi cần | Chỗ lớn nhất |
| Cổ | Thêm khi cần | Chỗ lớn nhất, dưới yết hầu |

Gợi ý hiện trong app để số đo so sánh được giữa các tuần:

- Đo cùng một vị trí và cùng một cách mỗi lần, bên phải cơ thể, 2 đến 3 lần rồi lấy trung bình ([ExRx](https://exrx.net/Testing/Circumferences)).
- Đo mỗi tuần, hai tuần hoặc một tháng một lần. Đo mỗi ngày chủ yếu bắt được sai số ([MacroFactor](https://help.macrofactorapp.com/en/articles/350-tips-for-taking-good-body-measurements)).
- Cân buổi sáng, sau khi đi vệ sinh, trước khi ăn uống. Lên xuống vài pound (khoảng hơn 1 kg) giữa các ngày hiếm khi là thay đổi mỡ ([Houston Methodist](https://www.houstonmethodist.org/blog/articles/2026/nov/how-often-should-you-weigh-yourself/)).

## Deferred decisions and risks

| ID | Câu hỏi | Ai quyết định | Cần trước khi |
|---|---|---|---|
| OQ-2 | **Mức báo budget:** báo khi chi đến bao nhiêu % | Hannah | Bắt đầu E02 |
| OQ-4 | **Nơi đặt web app:** dùng dịch vụ miễn phí nào để mở app trên iPhone | Winston (kiến trúc) | Bắt đầu E01 |

Rủi ro:

- **Mất dữ liệu:** dữ liệu chỉ ở trên máy, nên mất máy, xóa app hoặc xóa dữ liệu trình duyệt là mất hết. Cách giảm: xuất dữ liệu ra file (CAP-8).
- **Bỏ dở:** Hannah chưa có thói quen ghi chép. Cách giảm: làm E01 trước và dùng thử thật rồi mới làm tiếp.

Nguồn về các cách đưa app lên iPhone: [Expo, so sánh miễn phí và trả phí](https://expo.dev/blog/apple-developer-program-explained-free-vs-paid), [Apple, các loại tài khoản](https://developer.apple.com/support/compare-memberships).
