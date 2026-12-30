---
title: "dailynote"
template: prd
version: 1.23.0
status: final
created: "2026-12-23"
updated: "2026-12-30"
sources: ["Trao đổi với Hannah trong chat, 2026-12-23"]
---

# dailynote

Chỗ nào ghi `[ASSUMPTION: ...]` là đề xuất của John, dùng làm mặc định cho đến khi Hannah sửa.

## Table of Contents

- [Problem and users](#problem-and-users): app này là gì, cho ai
- [OKRs](#okrs): thế nào là đáng dùng
- [Scope and non-goals](#scope-and-non-goals): làm gì, để sau, không làm
- [Invariants](#invariants): những điều luôn phải đúng
- [Shared nouns and seams](#shared-nouns-and-seams): việc, tag, budget nghĩa là gì
- [Journeys](#journeys): một ngày, một tuần, một tháng dùng app
- [Capabilities Matrix](#capabilities-matrix): khả năng nào thuộc phần nào
- [Epic map](#epic-map): ba phần và thứ tự làm
- [Deferred decisions and risks](#deferred-decisions-and-risks): câu hỏi còn mở và rủi ro

## Problem and users

Người đọc bản này là Hannah và các agent sẽ thiết kế và viết code.

Hiện việc cần làm, cân nặng, số đo và chi tiêu của Hannah chưa được ghi ở đâu. dailynote gom cả ba vào một chỗ, giúp Hannah lưu lại kế hoạch mỗi ngày, chăm lo sức khỏe và giữ chi tiêu trong budget.

- **Người dùng:** chỉ một mình Hannah, trên iPhone.
- **Nền tảng:** web app thêm vào màn hình chính của iPhone, miễn phí. Hannah chọn cách này thay cho app iPhone trả phí Apple 99 USD mỗi năm.
- **Ba phần của app:** Kế hoạch, Chi tiêu, Sức khỏe. Hannah đã chọn ba tên này, và app hiển thị đúng ba tên này.
- **Tổng quan:** một màn hình tóm tắt thông tin chính của cả ba phần. [ASSUMPTION: đây là màn hình hiện ra khi mở app, trừ lần đầu tiên]
- **Phong cách:** tối giản, nam nữ đều dùng được. Nền trắng, xám, đen, màu chỉ dùng cho tag, thanh tiến độ, cảnh báo và thẻ chính của mỗi phần. Phần đầu Tổng quan có nền xanh trời và xanh lá hòa vào nhau, tan dần thành trắng, không có vân hay hình vẽ. Màu nhất quán trong cả app: thanh tiến độ, tag và thẻ ở Tổng quan dùng đúng màu của phần bên trong. [ASSUMPTION: Kế hoạch xanh trời, mục tiêu hồng đỏ nhạt, Chi tiêu cam mơ rất nhạt sang kem, Sức khỏe xanh trời sang bạc hà, bữa ăn xanh lá nhạt, cam đào cho cảnh báo và tag thứ tư]
- **Lịch:** nền trắng ở cả hai kiểu xem Ngày và Tháng.
- **Thanh dưới cùng:** Kế hoạch, Chi tiêu, Tổng quan, Sức khỏe, Cài đặt. Tổng quan ở giữa, biểu tượng nằm trên nền đen tròn. Nút dấu cộng nằm ở góc phải trên cùng của Tổng quan và ba phần. [ASSUMPTION: vị trí mới của nút dấu cộng]
- **Kế hoạch để lưu lại:** phần này ghi các việc dự định làm và các mục tiêu lớn, ví dụ "Đạt 7.0 IELTS". Việc không có xong hay chưa xong. Mục tiêu cân nặng và số đo vẫn chỉ nằm trong Sức khỏe.
- **Điểm xuất phát:** repo chưa có code, và không có dữ liệu cũ cần chuyển sang.

## OKRs

**Mục tiêu: việc ghi chép trở thành thói quen và giúp Hannah chăm lo sức khỏe, giữ chi tiêu.**

[ASSUMPTION: toàn bộ các số trong bảng]

| ID | Đo điều gì | Hôm nay | Tạm được | Tốt | Xuất sắc | Cách đo | Epic |
|---|---|---|---|---|---|---|---|
| OKR-1 | **Ghi đều:** số ngày có ghi ít nhất một việc hoặc khoản chi, trong 30 ngày đầu | 0 | 15 | 22 | 28 | Đếm từ dữ liệu trong app, xem sau 30 ngày | E01, E02 |
| OKR-3 | **Giữ budget:** số tháng không vượt budget, trong 3 tháng đầu | Chưa có | 1 | 2 | 3 | Chi tiêu so với mọi budget đã cài trong app, xem cuối mỗi tháng | E02 |
| OKR-4 | **Theo dõi sức khỏe:** số tuần có cập nhật cân nặng hoặc số đo, trong 8 tuần đầu | 0 | 4 | 6 | 8 | Đếm từ dữ liệu trong app, xem sau 8 tuần | E03 |

Số đối trọng: số ngày ghi đều (OKR-1) có thể cao dù chỉ ghi cho có, nên sau 30 ngày Hannah tự trả lời thêm: app có giúp ích thật không.

## Scope and non-goals

**Làm bây giờ**

- Mở app lần đầu: nhập tên, xem giới thiệu ngắn ba phần, rồi chọn "Nhập thông tin ngay" hoặc "Bỏ qua". Nhập ngay thì app hỏi lần lượt Kế hoạch, Chi tiêu, Sức khỏe. Bỏ qua thì vào Tổng quan trống.
- Màn hình Tổng quan gồm các card riêng:
  - **Việc hôm nay:** các việc trong ngày. Bấm vào thì mở lịch.
  - **Mục tiêu:** các mục tiêu, ngày muốn đạt và số ngày còn lại.
  - **Chi tiêu:** số tiền đã chi và biểu đồ đường xem theo tuần hoặc tháng. Nút "Chi tiêu hôm nay" mở màn hình nhập chi tiêu.
  - **Cân nặng:** đã tăng hoặc giảm bao nhiêu kg, và đang tăng, giữ hay giảm.
  - **Tra kcal:** câu hỏi "Món này bao nhiêu kcal?" và nút mở phần tìm món. Card này và card Cân nặng là hai ô vuông nền trắng cạnh nhau.
- Tạo mục tiêu trong Kế hoạch từ nút dấu cộng phía trên. Mỗi mục tiêu có tên, ngày muốn đạt và mô tả nếu muốn ghi, ví dụ "Đạt 7.0 IELTS", ngày 30/6/2027. Mục tiêu hiện ở Tổng quan kèm số ngày còn lại.
- Tạo mục tiêu xong thì tên mục tiêu trở thành một tag mới của Kế hoạch. Khi ghi việc, chọn tag đó để biết việc thuộc mục tiêu nào.
- Hiển thị kế hoạch dưới dạng lịch, mỗi việc có màu theo tag. Bấm vào tag để ẩn hoặc hiện.
- Ghi các việc dự định làm mỗi ngày. Mỗi việc có tên, và có thể có mô tả.
- Xem kế hoạch theo ngày và theo tháng, không có kiểu xem theo tuần. [ASSUMPTION: mỗi việc luôn thuộc một ngày, tháng chỉ là cách xem]
- Kiểu xem Ngày có dải bảy ngày trong tuần và khung giờ, mỗi việc nằm đúng giờ của nó.
- Đặt giờ bắt đầu và kết thúc cho việc. [ASSUMPTION: không bắt buộc, việc không có giờ nằm riêng phía trên khung giờ]
- Việc lặp lại, ví dụ mỗi thứ Hai, để không phải nhập lại. [ASSUMPTION]
- Sửa và xóa mọi thứ đã ghi. [ASSUMPTION]
- Gắn tag cho việc trong Kế hoạch: Công việc, Giải trí, Làm đẹp, Cá nhân.
- Gắn tag cho khoản chi trong Chi tiêu: Bản thân, Gia đình, Nhà cửa, Học tập.
- Tự tạo tag riêng, ngoài các tag có sẵn. App gợi ý ví dụ khi tạo, như tag theo tên dự án: "Dự án website". [ASSUMPTION: tạo được ở cả Kế hoạch và Chi tiêu, tag tạo ở phần nào chỉ dùng cho phần đó]
- Ghi chi tiêu mỗi ngày và xem đã chi bao nhiêu, kèm donut chart chi theo tag trong tháng.
- Ghi tiền thu, cộng vào một tài khoản, và chọn được budget riêng để thêm tiền vào.
- Nhập số tiền đang có theo từng tài khoản khi vào Chi tiêu lần đầu, và thêm tài khoản mới sau này. Tổng tài sản nằm trên một card ở đầu phần Chi tiêu.
- Cài budget tháng theo cách người dùng chọn: một budget chung, hoặc mỗi tag một budget. [ASSUMPTION: có thể dùng cả hai cùng lúc]
- Tạo budget riêng cho một việc, ví dụ du lịch, theo hai loại: đã có sẵn tiền để chi, hoặc để dành dần cho đủ rồi chi.
- Ghi cân nặng và số đo, bắt đầu từ mức ban đầu. Số đo không bắt buộc ghi.
- Chọn mục tiêu cân nặng ở bước đầu tiên của Sức khỏe: giảm cân, giữ cân hoặc tăng cân. Đổi lại sau trong mục "Đổi mục tiêu". Đặt mức mong muốn, và đặt mức tiếp theo khi đã đạt.
- Chọn bộ môn thể thao đang tham gia khi bắt đầu Sức khỏe: Gym, Yoga, Chạy bộ, Khác.
- Màn hình chung của Sức khỏe: cân nặng hiện tại, cân nặng cần đạt, biểu đồ cân nặng, số đo và số calo cần ăn hôm nay.
- Tra cứu calo: tìm kcal và lượng đạm của món ăn.
- Góc đọc: chỉ gồm các bài báo sức khỏe từ nguồn có tên rõ ràng, phù hợp với mục tiêu và bộ môn.
- Đặt ngày muốn đạt cho cân nặng, app nhắc nhẹ khi tốc độ quá gấp. [ASSUMPTION]
- Nhắc cập nhật cân nặng và số đo mỗi tuần, nhắc cài budget mỗi tháng, đặt qua Lịch của iPhone. [ASSUMPTION: nhắc cài budget vào đầu tháng]
- Nhắc ghi chi tiêu và kế hoạch mỗi tối, nhắc xuất file dự phòng mỗi tháng, cũng đặt qua Lịch của iPhone.
- Báo trong app khi chi tiêu gần chạm hoặc vượt budget.
- Nút chuông mở trang Thông báo, gom thông báo của Kế hoạch, Chi tiêu và Sức khỏe.
- Xuất dữ liệu ra một file và nạp lại từ file đó.
- Màn hình Cài đặt, mở từ thanh dưới cùng, chỉ gồm phần chung của app. Tag, budget, mục tiêu và bộ môn được sửa ngay trong từng phần. [ASSUMPTION: phần chung gồm nhắc nhở, xuất và nạp file, tên và phiên bản app]

**Để sau**

- App iPhone thật có thông báo riêng, khi Hannah đã dùng đều và thấy đáng trả phí.

**Không làm**

- Tiến độ của mục tiêu, và đánh dấu xong hay chưa xong trong phần Kế hoạch. Tag mục tiêu chỉ để biết việc đó thuộc mục tiêu nào.
- Tài khoản, đăng nhập, nhiều người dùng.
- Đồng bộ hoặc sao lưu dữ liệu lên cloud.
- Hỏi hoặc ghi món đã ăn, ghi buổi tập, mục tiêu tuần và tổng kết tuần cho ăn uống, tập luyện. Hannah chỉ vào Sức khỏe để theo dõi cân nặng, số đo và tìm kcal của món ăn.
- Cộng calo ăn vào mỗi ngày, chấm điểm món ăn, đếm chuỗi ngày liên tục.
- Tự lấy số bước chân từ Apple Health. [ASSUMPTION: web app không đọc được, Winston kiểm tra lại]
- Kết nối ngân hàng, tư vấn y tế. [ASSUMPTION]

## Invariants

- **INV-1 — Dữ liệu ở trên máy:** The dailynote app shall not send Hannah's data to any server.
- **INV-2 — Dùng được khi mất mạng:** IF the iPhone has no network connection, THEN the dailynote app shall open, show existing records and save new records. [ASSUMPTION]
- **INV-3 — Cập nhật không mất dữ liệu:** IF a new app version changes the data format, THEN the dailynote app shall keep every existing record. [ASSUMPTION]
- **INV-4 — File xuất đầy đủ:** The dailynote app shall include every stored record in the export file. [ASSUMPTION]

Dữ liệu chỉ rời khỏi app qua file xuất. File này chỉ được tạo khi Hannah bấm xuất, và Hannah tự chọn nơi giữ file.

## Shared nouns and seams

| Tên | Là gì | Trạng thái |
|---|---|---|
| Việc | Một dòng kế hoạch thuộc một ngày, có tag kế hoạch, có thể có giờ bắt đầu và kết thúc | Không có |
| Mục tiêu kế hoạch | Điều Hannah muốn đạt, gồm tên, ngày muốn đạt và mô tả không bắt buộc. Tên mục tiêu cũng là một tag kế hoạch | Còn bao nhiêu ngày, đúng hôm nay, đã qua |
| Mô tả | Phần ghi thêm của một việc, có thể nhiều dòng, ví dụ các bước nhỏ. Không bắt buộc | Không có |
| Tag kế hoạch | Nhãn có màu gắn vào việc: Công việc, Giải trí, Làm đẹp, Cá nhân, tên các mục tiêu, và các tag người dùng tự tạo | |
| Tag chi tiêu | Nhãn có màu gắn vào khoản chi: Bản thân, Gia đình, Nhà cửa, Học tập, tên các budget riêng, và các tag người dùng tự tạo | |
| Khoản chi | Số tiền đã chi trong một ngày, có tag chi tiêu [ASSUMPTION: tính bằng VND] | |
| Tiền thu | Số tiền nhận được trong một ngày, cộng vào một tài khoản, có thể thêm vào một budget riêng | |
| Tài khoản | Một nơi Hannah để tiền, gồm tên và số tiền đang có, ví dụ tiền mặt, ngân hàng, tiết kiệm. App không kết nối với ngân hàng | |
| Tổng tài sản | Tổng số tiền của mọi tài khoản | Chưa nhập, đã nhập |
| Budget | Số tiền tối đa muốn chi trong một tháng, đặt chung cho mọi khoản chi hoặc riêng cho một tag chi tiêu | Trong mức, gần chạm, vượt |
| Budget riêng | Tiền dành cho một việc, ví dụ Du lịch, gắn với một tài khoản, không tính theo tháng. Có hai loại: có sẵn tiền và để dành dần. Tên budget riêng cũng là một tag chi tiêu | Có sẵn tiền: trong mức, gần chạm, vượt. Để dành dần: còn thiếu, đã đủ |
| Số đo | Cân nặng và số đo cơ thể tại một ngày. Lần nhập đầu tiên là mức bắt đầu | |
| Mục tiêu cân nặng | Hướng Hannah chọn cho cân nặng | Giảm cân, giữ cân, tăng cân |
| Mức mong muốn | Cân nặng hoặc số đo Hannah muốn đạt | Đang theo, đã đạt |
| Bộ môn | Môn thể thao Hannah đang tham gia: Gym, Yoga, Chạy bộ, Khác | |
| Bài viết | Tiêu đề, tóm tắt, nguồn và đường dẫn, gắn với một mục (ăn uống, tập luyện, cân nặng), có thể gắn thêm mục tiêu hoặc bộ môn | |
| Calo cần ăn | Số kcal ước tính cho một ngày, tính từ cân nặng, chiều cao, năm sinh, giới tính, số buổi tập và mục tiêu, hoặc do Hannah tự nhập | Chưa tính, đã tính |
| Món tra cứu | Tên, khẩu phần, kcal, lượng đạm nếu có, nguồn. Có sẵn trong app hoặc do Hannah tự thêm | |

**Điểm chạm bên ngoài:** Lịch của iPhone. dailynote tạo lịch nhắc lặp lại, Hannah thêm vào Lịch một lần. Lịch nhắc không chứa số cân, số đo hay số tiền.

## Journeys

- **UJ-1 — Một ngày:** Hannah mở app, xem Tổng quan rồi ghi thêm việc (E01). Mua gì thì ghi khoản chi kèm tag (E02), và app báo nếu gần chạm budget (E02).
- **UJ-2 — Một tuần:** Hannah mở lịch và ghi việc cho các ngày tới, nhìn số ngày còn lại của mục tiêu ở Tổng quan (E01). Lịch iPhone nhắc, Hannah ghi cân nặng và số đo rồi xem thay đổi so với tuần trước và còn cách mức mong muốn bao nhiêu (E03).
- **UJ-3 — Một tháng:** Lịch iPhone nhắc, Hannah cài budget tháng mới (E02), xem tháng trước chi vào tag nào nhiều (E02) và xem lịch tháng để ghi việc (E01).

[ASSUMPTION: ba luồng trên do John dựng từ lời kể của Hannah]

## Capabilities Matrix

| ID | Khả năng | Epic | OKR |
|---|---|---|---|
| CAP-1 | **Việc và mô tả** | E01 | OKR-1 |
| CAP-2 | **Lịch ngày, tháng và việc lặp lại** | E01 | OKR-1 |
| CAP-3 | **Tag có sẵn và tag tự tạo** | E01, E02 | OKR-1 |
| CAP-4 | **Ghi thu chi và tài khoản** | E02 | OKR-1, OKR-3 |
| CAP-5 | **Budget và cảnh báo** | E02 | OKR-3 |
| CAP-6 | **Cân nặng, số đo và mức mong muốn** | E03 | OKR-4 |
| CAP-7 | **Lịch nhắc** | E01, E02, E03 | OKR-1, OKR-3, OKR-4 |
| CAP-8 | **Xuất và nạp dữ liệu** | E01, E02, E03 | OKR-1 |
| CAP-9 | **Màn hình Tổng quan** | E01, E02, E03 | OKR-1, OKR-3, OKR-4 |
| CAP-10 | **Calo cần ăn mỗi ngày** | E03 | OKR-4 |
| CAP-11 | **Tìm kcal của món ăn** | E03 | OKR-4 |
| CAP-12 | **Góc đọc: bài viết phù hợp** | E03 | OKR-4 |
| CAP-13 | **Màn hình Cài đặt** | E01 | OKR-1 |
| CAP-14 | **Bộ môn thể thao** | E03 | OKR-4 |
| CAP-15 | **Mục tiêu kế hoạch và ngày muốn đạt** | E01 | OKR-1 |
| CAP-16 | **Mở app lần đầu** | E01, E02, E03 | OKR-1 |

## Epic map

[ASSUMPTION: làm E01 trước, vì cách lưu dữ liệu và cách gắn tag ở đây được các phần sau dùng lại]

### E01: Kế hoạch

- Sở hữu CAP-1, CAP-2, CAP-15, khung và bước Kế hoạch của CAP-16, tag kế hoạch của CAP-3, CAP-8, khung màn hình và phần kế hoạch của CAP-9, CAP-13, và lịch nhắc mỗi tối, nhắc xuất file của CAP-7.
- Hannah mở app từ màn hình chính, thấy ngay kế hoạch hôm nay ở Tổng quan, mở lịch khi cần, rồi ghi thêm việc.
- Kiểm tra được: ghi một việc, đóng app, mở lại thì việc đó vẫn còn ở đúng ngày.
- Kiểm tra được: tạo mục tiêu "Đạt 7.0 IELTS" với một ngày sau hôm nay thì Tổng quan hiện tên, ngày và đúng số ngày còn lại.
- Kiểm tra được: mở app lần đầu, nhập tên rồi bấm "Bỏ qua" thì vào Tổng quan trống có lời chào kèm tên đó. Đóng app và mở lại thì vào thẳng Tổng quan.
- Tác động OKR-1. Không cần epic nào khác.

Saved for this epic:

- [ASSUMPTION: thẻ việc hôm nay hiện tối đa bốn việc kèm giờ và màu tag, bấm vào mở kiểu xem Ngày của hôm nay. Nút thêm ở Tổng quan cho chọn ghi việc, mục tiêu, khoản chi hoặc cân nặng]
- [ASSUMPTION: Kế hoạch mở vào kiểu xem Ngày]
- Mở app lần đầu đi theo thứ tự: nhập tên, giới thiệu ba phần, màn hình "Bắt đầu thôi". [ASSUMPTION: tên là bắt buộc, để trống thì app báo "Bạn chưa nhập tên." ngay dưới ô]
- Bước Kế hoạch hỏi một mục tiêu kèm ngày muốn đạt và một việc hôm nay. Bỏ trống phần nào cũng được. [ASSUMPTION: có tên mục tiêu thì cần cả ngày. Việc này mang tag Cá nhân]
- Bước Chi tiêu hỏi số tiền đang có theo từng tài khoản. Bước Sức khỏe hỏi mục tiêu, bộ môn, cân nặng, số đo và mức mong muốn. Hai bước này dùng lại màn hình nhập lần đầu của từng phần.
- [ASSUMPTION: mỗi bước có nút "Để sau" để sang bước tiếp theo. Xong bước cuối thì vào Tổng quan. Thanh dưới cùng ẩn cho đến khi vào Tổng quan]
- [ASSUMPTION: bấm "Bỏ qua" thì lần đầu vào Chi tiêu hoặc Sức khỏe, app vẫn hỏi như bình thường]
- Tổng quan khi chưa có thông tin: mỗi card ghi một câu ngắn và có chỗ bấm để nhập, không hiện biểu đồ trống hay số mẫu.
- Nút dấu cộng trong Kế hoạch cho chọn Việc hoặc Mục tiêu.
- [ASSUMPTION: mục tiêu cần cả tên và ngày muốn đạt, và ngày phải sau hôm nay. Thiếu phần nào thì app báo ngay dưới ô đó]
- Bấm vào ô "Ngày muốn đạt" thì mở lịch của app để chọn ngày. [ASSUMPTION: chạm tên tháng để nhảy nhanh tới tháng và năm khác, có bốn nút chọn nhanh 1 tháng, 3 tháng, 6 tháng, 1 năm. Ngày đã qua và hôm nay không chọn được. Dưới lịch ghi ngày đang chọn và số ngày còn lại]
- Hai ô giờ bắt đầu và kết thúc luôn nằm cạnh nhau, không chồng lên nhau trên iPhone.
- [ASSUMPTION: có thể có nhiều mục tiêu, mục tiêu có ngày gần nhất hiện trước. Bấm vào mục tiêu để sửa hoặc xóa]
- [ASSUMPTION: mục tiêu cũng hiện ở kiểu xem Tháng của Kế hoạch, phía trên lịch]
- Có nhiều mục tiêu thì thanh mục tiêu trong Kế hoạch vẫn là một khối đứng yên, mỗi lần hiện một mục tiêu. Vuốt trái hoặc phải để lật sang mục tiêu khác ngay trong khối đó. [ASSUMPTION: xếp theo ngày muốn đạt gần nhất, có dấu chấm trang ở dưới, chỉ có một mục tiêu thì không hiện chấm]
- [ASSUMPTION: đến ngày thì ghi "Hôm nay", sau đó ghi "Đã qua" mấy ngày. App không tự xóa mục tiêu. Card Mục tiêu có nút Thêm]
- Dưới ô nhập tên mục tiêu có dòng chú thích: "Tên này sẽ thành một tag mới trong Kế hoạch." Tag này nằm chung với các tag khác khi ghi việc, không có phần chọn mục tiêu riêng.
- [ASSUMPTION: đổi tên mục tiêu thì tag đổi theo. Xóa mục tiêu thì tag và các việc vẫn còn. Tên mục tiêu không được trùng với tag kế hoạch đã có. App tự chọn màu, mục tiêu đầu tiên màu hồng đỏ]
- Mục tiêu có ô mô tả, không bắt buộc. [ASSUMPTION: mô tả hiện một dòng trong khối mục tiêu ở Kế hoạch, xem đủ khi bấm vào mục tiêu]
- Việc nằm ở ngày đã ghi, không tự chuyển sang ngày khác. Muốn làm vào ngày khác thì Hannah tự chuyển.
- Tên việc là phần bắt buộc duy nhất. Bấm Lưu khi tên trống hoặc chỉ có dấu cách thì app không lưu, viền ô tên màu đỏ và ghi "Bạn chưa ghi tên việc." ngay dưới ô. Những phần đã điền vẫn giữ nguyên, gõ tên vào là hết báo lỗi.
- Khi ghi việc, người dùng tạo được tag mới ngay tại chỗ chọn tag. Ô tên tag có gợi ý ví dụ, như tên dự án "Dự án website". Lưu tag xong thì quay lại việc đang ghi, tag mới được chọn sẵn.
- [ASSUMPTION: tag mới gồm tên và một màu chọn từ bảng màu của app]
- [ASSUMPTION: không lưu được tag trống tên, hoặc hai tag trùng tên trong cùng một phần]
- [ASSUMPTION: đổi được tên và màu của tag, các việc cũ cập nhật theo]
- [ASSUMPTION: xóa tag thì các việc cũ vẫn còn, chỉ mất tag đó]
- [ASSUMPTION: chỉ nhập giờ bắt đầu thì việc dài 1 tiếng]
- [ASSUMPTION: hai việc trùng giờ nằm cạnh nhau trong khung giờ]
- Nút chuông nằm cạnh nút dấu cộng ở Tổng quan, Kế hoạch, Chi tiêu và Sức khỏe, có số thông báo chưa đọc. Bấm vào thì mở trang Thông báo, xếp theo ba module và lọc được từng module.
- Trang Thông báo gồm [ASSUMPTION]:
  - **Kế hoạch:** việc của hôm nay, mục tiêu còn 30 ngày trở xuống.
  - **Chi tiêu:** budget gần chạm hoặc vượt, budget để dành đã đủ tiền.
  - **Sức khỏe:** đến hẹn cân và đo mỗi tuần.
- [ASSUMPTION: bấm vào một thông báo thì tới đúng chỗ đó và thông báo thành đã đọc. "Đọc hết" đánh dấu tất cả. Thông báo tự mất khi việc đó không còn đúng, ví dụ đã ghi cân nặng tuần này. Tình trạng đổi, ví dụ từ gần chạm sang vượt, thì tính là thông báo mới]
- [ASSUMPTION: thông báo chỉ hiện trong app, không đẩy ra màn hình khóa. Nhắc nhở ngoài màn hình khóa vẫn qua Lịch của iPhone]
- Kiểm tra được: chi đến 80% budget thì chuông tăng thêm một số, bấm vào thông báo đó thì mở phần Chi tiêu và chuông giảm một số.

### E02: Chi tiêu

- Sở hữu CAP-4, CAP-5, bước Chi tiêu của CAP-16, tag chi tiêu của CAP-3, phần chi tiêu của CAP-9, và lịch nhắc cài budget của CAP-7.
- Hannah ghi khoản chi, chọn budget chung hoặc budget theo tag, và biết còn bao nhiêu trong từng budget.
- Kiểm tra được: ghi một khoản chi làm vượt budget chung hoặc budget của tag đó thì app báo ngay.
- Kiểm tra được: tổng tài sản là 48.500.000 đ, ghi khoản chi 500.000 đ hôm nay trả từ Tiền mặt thì Tiền mặt giảm 500.000 đ và tổng hiện 48.000.000 đ.
- Kiểm tra được: tạo budget riêng Du lịch 10.000.000 đ, ghi khoản chi 2.400.000 đ với tag Du lịch thì budget đó còn 7.600.000 đ.
- Kiểm tra được: ghi tiền thu 1.000.000 đ vào Tiết kiệm và chọn budget Du lịch thì Tiết kiệm tăng 1.000.000 đ, budget Du lịch còn thêm 1.000.000 đ, tổng đã chi trong tháng không đổi.
- Kiểm tra được: budget để dành Mua laptop cần 20.000.000 đ, đã để dành 8.000.000 đ, ghi tiền thu 2.000.000 đ vào budget này thì card hiện còn thiếu 10.000.000 đ.
- Kiểm tra được: budget để dành Mua laptop còn thiếu 12.000.000 đ, ghi tiền thu 12.000.000 đ vào budget này thì app báo đủ tiền và card ghi "Đã đủ". Ghi thêm 500.000 đ nữa thì app không báo lại.
- Kiểm tra được: Tiền mặt có 3.500.000 đ, ghi tiền thu 1.000.000 đ thì thành 4.500.000 đ, ghi tiếp khoản chi 200.000 đ thì còn 4.300.000 đ. Hai tài khoản kia không đổi.
- Kiểm tra được: ghi bù một khoản thu hoặc chi của ngày cũ thì số tiền của tài khoản vẫn tăng hoặc giảm đúng số đó.
- Kiểm tra được: khoản Tiền điện 640.000 đ trả từ ngân hàng, sửa thành 600.000 đ thì ngân hàng tăng 40.000 đ. Xóa khoản đó thì ngân hàng tăng nốt 600.000 đ, và tổng đã chi giảm theo.
- Tác động OKR-1, OKR-3. Cần cách gắn tag và cách lưu dữ liệu từ E01.

Saved for this epic:

- Mỗi tài khoản là một sổ có số tiền riêng. Ghi tiền thu thì cộng vào sổ đã chọn, ghi tiền chi thì trừ vào sổ đã chọn, với mọi khoản và mọi ngày. Các sổ khác không đổi. Tổng tài sản luôn bằng tổng các sổ.
- Chạm vào một khoản trong "Thu chi gần đây" thì mở màn hình sửa, điền sẵn những gì đã ghi, có nút Lưu và Xóa. Bấm Xóa thì app hỏi lại trước khi xóa, chỉ ghi tên khoản và số tiền.
- [ASSUMPTION: xóa một khoản chi thì cộng trả lại sổ đó, xóa một khoản thu thì trừ lại. Sửa số tiền hoặc đổi sổ thì app tính lại theo số mới. Tiền thu đã thêm vào budget riêng thì budget đó cũng tính lại]
- [ASSUMPTION: màn hình sửa ghi trước sổ nào tăng hay giảm bao nhiêu và còn bao nhiêu. Khoản đã xóa không lấy lại được]
- [ASSUMPTION: sổ của khoản đó đã bị xóa thì sửa hoặc xóa khoản không đổi sổ nào khác, trừ khi Hannah chọn sổ mới]
- [ASSUMPTION: không đổi được khoản chi thành khoản thu, muốn đổi thì xóa rồi ghi lại]
- [ASSUMPTION: danh sách hiện 8 khoản mới nhất, nút "Xem tất cả" mở hết các khoản]
- [ASSUMPTION: "Thu chi gần đây" ghi tên sổ của từng khoản, tiền thu có dấu cộng, tiền chi có dấu trừ]
- Tag chi tiêu tự tạo theo cùng quy tắc như tag kế hoạch, và cài được budget riêng.
- Biểu đồ chi tiêu ở Tổng quan là tổng đã chi cộng dồn trong tuần hoặc trong tháng. Nét liền chỉ cộng từ các khoản đã ghi, và luôn bằng tổng trong phần Chi tiêu. Khoản chi chưa ghi thì không có trong biểu đồ. Đường dừng ở hôm nay, app không tính số dự kiến.
- Biểu đồ có trục số, lưới mờ, nét thẳng mảnh và một chấm ở hôm nay, dùng màu của phần đó. Biểu đồ cân nặng dùng cùng kiểu, nét đứt là mức mong muốn.
- Nút "Chi tiêu hôm nay" ở Tổng quan ghi tổng đã chi trong ngày, bấm vào thì chuyển sang màn hình nhập chi tiêu, theo thứ tự: ngày chi, số tiền, chi cho việc gì, tag, trả từ. "Chi cho việc gì" do Hannah tự gõ, app không liệt kê gợi ý. "Trả từ" liệt kê tên các tài khoản Hannah đang có. Lưu xong thì quay lại Tổng quan. [ASSUMPTION: chỉ số tiền là bắt buộc, và nút dấu cộng trong Chi tiêu cũng mở màn hình này]
- [ASSUMPTION: khoản chi mặc định ghi vào hôm nay, và chọn được ngày khác khi ghi bù]
- [ASSUMPTION: khoản chi không chọn tag vẫn lưu được, và chỉ tính vào budget chung]
- Budget chung và budget theo tag của tháng được cài và sửa trong Chi tiêu, bằng nút "Sửa budget tháng" ở card biểu đồ. Để trống nếu không cần. [ASSUMPTION: vị trí của nút này]
- [ASSUMPTION: sang tháng mới, app dùng lại budget tháng trước cho đến khi Hannah đổi]
- App báo "gần chạm" khi chi đến 80% budget.
- Donut chart chia tổng đã chi trong tháng theo tag, dùng đúng màu của tag. Ở giữa ghi tổng đã chi, bên cạnh ghi tên tag, số tiền và phần trăm. [ASSUMPTION: chạm một đoạn hoặc một tag thì ở giữa hiện số của tag đó, chạm lại thì về tổng. Phần budget còn lại ghi bằng chữ dưới biểu đồ]
- Lần đầu vào Chi tiêu, app hiện màn hình nhập số tiền đang có trước: mỗi tài khoản gồm tên và số tiền, thêm được nhiều tài khoản. Bấm "Bắt đầu" thì vào phần Chi tiêu. [ASSUMPTION: có nút "Để sau" cho người chưa muốn nhập, khi đó card Tổng tài sản ghi "Chưa nhập"]
- Card Tổng tài sản ghi tổng, danh sách tài khoản kèm số tiền, và nút thêm tài khoản. [ASSUMPTION: chạm vào một tài khoản để sửa tên, sửa số tiền hoặc xóa. Tên tài khoản không được trống hoặc trùng nhau]
- [ASSUMPTION: khi ghi khoản chi, Hannah chọn trả từ tài khoản nào, mặc định là tài khoản dùng lần trước. Tài khoản không đủ tiền thì vẫn lưu và hiện số âm]
- Màn hình ghi có hai lựa chọn Tiền chi và Tiền thu. Tiền thu gồm: ngày thu, số tiền, thu từ đâu, thêm vào budget (không bắt buộc), cộng vào tài khoản nào. [ASSUMPTION: chỉ số tiền là bắt buộc, "Thu từ đâu" do Hannah tự gõ, và màn hình mở sẵn ở Tiền chi]
- Chọn budget để dành dần thì tiền thu cộng vào số đã để dành. [ASSUMPTION: chọn budget có sẵn tiền thì số tiền dự định chi tăng đúng bằng tiền thu]
- [ASSUMPTION: chọn budget thì "Cộng vào" chọn sẵn tài khoản của budget. Hannah đổi được sang tài khoản khác. Tiền thu không thêm vào budget tháng]
- [ASSUMPTION: tiền thu không nằm trong tổng đã chi, donut chart hay biểu đồ ở Tổng quan. Danh sách "Thu chi gần đây" hiện cả hai]
- [ASSUMPTION: app chưa có phần chuyển tiền giữa các tài khoản, nên khi đó Hannah tự sửa số tiền của tài khoản]
- Khi tạo budget riêng trong phần Chi tiêu, Hannah chọn một trong hai loại, và cả hai loại cùng tồn tại:
  - **Có sẵn tiền:** gồm tên, số tiền dự định chi và tài khoản lấy tiền. Card ghi đã chi bao nhiêu và còn được chi bao nhiêu.
  - **Để dành dần:** gồm tên, số tiền cần có, số đã để dành được và tài khoản để tiền. Card ghi đã để dành bao nhiêu và còn thiếu bao nhiêu. Đủ rồi thì ghi "Đã đủ". Chi từ budget này thì card ghi thêm đã chi và còn lại bao nhiêu trong số để dành.
- Khi budget để dành vừa đủ số tiền cần có, app hiện thông báo ngay sau khi lưu: tên budget, đã để dành bao nhiêu, dư bao nhiêu nếu có, và tiền đang để ở tài khoản nào.
- [ASSUMPTION: thông báo hiện trong app, một lần khi budget chuyển từ thiếu sang đủ, kể cả khi Hannah tự sửa số đã để dành. Ghi thêm tiền sau đó thì không báo lại. Số để dành tụt xuống dưới mức cần rồi đủ lại thì báo lại]
- [ASSUMPTION: số đã để dành không bắt buộc nhập và sửa được bất cứ lúc nào, ví dụ khi dành thêm từ tiền đang có. Chi tiền không làm số "còn thiếu" tăng lại. Tạo xong thì không đổi loại]
- [ASSUMPTION: tên budget tự thành một tag chi tiêu, ghi khoản chi với tag đó thì trừ vào budget này. Không giới hạn thời gian, cộng qua nhiều tháng]
- [ASSUMPTION: tạo budget riêng chưa trừ tiền trong tài khoản, chỉ khoản chi mới trừ. Khi ghi khoản chi với tag của budget đó, "Trả từ" chọn sẵn tài khoản của budget, và Hannah đổi được sang tài khoản khác]
- [ASSUMPTION: khoản chi thuộc budget riêng vẫn nằm trong tổng đã chi và donut chart của tháng, nhưng không tính vào budget chung của tháng. App ghi rõ số không tính dưới biểu đồ]
- [ASSUMPTION: xóa budget riêng thì tag và các khoản chi cũ vẫn còn. Xóa tài khoản thì các khoản chi cũ vẫn còn]

### E03: Sức khỏe

- Sở hữu CAP-6, CAP-10, CAP-11, CAP-12, CAP-14, bước Sức khỏe của CAP-16, phần sức khỏe của CAP-9, và lịch nhắc hằng tuần của CAP-7.
- Hannah ghi cân nặng và số đo mỗi tuần, xem thay đổi theo thời gian.
- Kiểm tra được: với mục tiêu giảm cân hoặc tăng cân, khi cân nặng ghi vào đạt mức mong muốn, app hiện chỗ nhập mức mong muốn tiếp theo.
- Kiểm tra được: gõ "pho" thì ra Phở bò kèm số kcal. Gõ món chưa có thì nhập được số kcal để thêm món, và lần sau tìm ra món đó.
- Kiểm tra được: nữ sinh năm 2000, cao 160 cm, nặng 56,4 kg, tập 1 đến 3 buổi mỗi tuần, muốn giảm còn 54 kg thì app ghi hôm nay cần ăn đủ khoảng 1.500 kcal.
- Kiểm tra được: chọn Yoga và giảm cân, thì Góc đọc hiện bài về yoga và giảm cân trước, không hiện bài chạy bộ.
- Tác động OKR-4. Cần cách lưu dữ liệu từ E01.

Saved for this epic:

- Nguyên tắc: dễ nhập nhất cho người dùng, bớt các bước rắc rối.
- Sức khỏe có ba mục: Chung, Tra cứu calo, Góc đọc. Mở vào Chung.
- Mục Chung gồm, từ trên xuống: thẻ cân nặng (hiện tại, cần đạt, biểu đồ, nút Đổi mục tiêu), số đo kèm mức thay đổi và mức cần đạt, số calo cần ăn hôm nay.
- Không có câu hỏi hay thông báo "Bạn đã ăn gì hôm nay?" ở bất cứ đâu, kể cả Tổng quan.
- Ghi cân nặng và số đo trên cùng một màn hình. [ASSUMPTION: chỉ ghi số đo mà không cân cũng lưu được]
- Calo cần ăn hôm nay [ASSUMPTION]:
  - Tính theo công thức [Mifflin-St Jeor](https://www.ncbi.nlm.nih.gov/books/NBK278991/table/diet-treatment-obes.table12est/), nhân với mức vận động theo [bảng hệ số](https://mhcc.pressbooks.pub/hpe295ed2/?p=447): không tập 1,2, tập 1 đến 3 buổi 1,375, 4 đến 5 buổi 1,55, 6 đến 7 buổi 1,725.
  - Muốn giảm cân thì bớt 250 kcal, người có BMI từ 25 thì bớt 500 kcal ([hướng dẫn giảm cân](https://pmc.ncbi.nlm.nih.gov/articles/PMC5819889/table/T4)). Muốn tăng cân thì thêm 300 kcal. Giữ cân hoặc đã đạt mức thì giữ nguyên.
  - Không bao giờ đặt dưới 1.200 kcal cho nữ và 1.500 kcal cho nam. Cân nặng hiện tại hoặc mức muốn đạt có BMI dưới 18,5 thì app để mức giữ cân.
  - Chỉ tính cho người từ 19 tuổi. App ghi rõ đây là số ước tính, và người mang thai, cho con bú hoặc có bệnh nên hỏi bác sĩ.
  - Chiều cao, năm sinh, giới tính, số buổi tập chỉ nhập một lần, và tự nhập số calo cũng được.
  - Chia gợi ý cho sáng, trưa, tối khoảng 25%, 40%, 35%.
- Bộ môn: chọn cùng màn hình với mục tiêu ở lần đầu. [ASSUMPTION: chọn được nhiều môn, bỏ qua được, chọn Khác thì ghi được tên môn, đổi lại trong "Đổi mục tiêu"]
- Góc đọc là một danh sách bài báo duy nhất, không có nút lọc hay nhóm con. Bài hợp với mục tiêu và bộ môn hiện trước, rồi tới bài chung. [ASSUMPTION: bài của môn không chọn thì không hiện, và mỗi bài ghi lý do, ví dụ "Vì bạn tập Yoga"]
- Tra cứu calo là một mục riêng, mở được từ Tổng quan. Tìm theo tên có dấu hoặc không dấu, lọc món giàu đạm và món Việt. Bảng nằm sẵn trong app nên dùng được khi mất mạng. Mỗi số ghi rõ khẩu phần và nguồn.
- [ASSUMPTION: món chưa có thì Hannah tự thêm kèm số kcal, và xóa được món mình thêm. Khi làm thật cần mở rộng bảng, vì bản mẫu mới có 25 món]
- Số calo và đạm là số ước tính. Các món Việt và khoai lang chưa có số đạm vì chưa tìm được nguồn. Cuối mục Tra cứu calo có đường dẫn tới từng trang nguồn:
  - [Phở bò: VOV](https://vov.vn/doi-song/mot-bat-pho-bo-co-bao-nhieu-calo-an-the-nao-cho-lanh-manh-post1359828.vov)
  - [Các món bún: Long Châu](https://nhathuoclongchau.com.vn/bai-viet/cac-loai-bun-bao-nhieu-calo-nhung-dieu-can-luu-y-khi-an-bun.html)
  - [Cơm tấm: Long Châu](https://nhathuoclongchau.com.vn/bai-viet/com-tam-bao-nhieu-calo-giam-can-an-com-tam-duoc-khong-68068.html)
  - [Bánh mì thịt: Long Châu](https://nhathuoclongchau.com.vn/bai-viet/1-o-banh-mi-thit-bao-nhieu-calo.html)
  - [Cơm trắng: Long Châu](https://nhathuoclongchau.com.vn/bai-viet/mot-bat-com-bao-nhieu-calo-cach-an-com-khong-beo-69048.html)
  - [Khoai lang: Bệnh viện Tâm Anh](https://tamanhhospital.vn/bang-calo-thuc-pham/)
  - [Thực phẩm khác, tính trên 100 g: Bệnh viện Tâm Anh](https://tamanhhospital.vn/thuc-pham-giau-dam/)
- Trước khi làm thật, đối chiếu và mở rộng bảng bằng trang tra cứu của Viện Dinh dưỡng Quốc gia: [món ăn](https://viendinhduong.vn/vi/cong-cu-va-tien-ich/gia-tri-dinh-duong-mon-an), [thực phẩm](https://viendinhduong.vn/vi/cong-cu-va-tien-ich/gia-tri-dinh-duong-thuc-pham). [ASSUMPTION: chưa đọc được số liệu ở hai trang này, và chưa rõ điều kiện dùng lại dữ liệu]
- Mỗi bài trong Góc đọc có tóm tắt ngắn do app viết, kèm đường dẫn tới trang gốc, không chép nguyên bài. Mở bài cần có mạng. [ASSUMPTION: danh sách bài có sẵn trong app, đổi khi cập nhật app]
- Lần đầu vào Sức khỏe, bước đầu tiên là chọn mục tiêu: giảm cân, giữ cân hoặc tăng cân. Các lần sau không hỏi lại.
- Sau này muốn đổi thì vào mục "Đổi mục tiêu" trong Sức khỏe.
- Chọn mục tiêu xong, nhập cân nặng bắt đầu và số đo bắt đầu.
- Sau đó có thể nhập cân nặng mong muốn và số đo mong muốn. Phần mong muốn hiện đủ các số đo như phần hiện tại, kể cả số chưa ghi mức hiện tại.
- Khi đạt được mức đó, app mới hiển thị chỗ nhập mức mong muốn tiếp theo.
- [ASSUMPTION: app báo khi mức mong muốn ngược với mục tiêu, ví dụ chọn giảm cân nhưng nhập số cao hơn cân nặng hiện tại]
- [ASSUMPTION: cân nặng và từng số đo có mức mong muốn riêng, đạt cái nào thì đặt tiếp cái đó]
- Tổng quan cho biết cân nặng đang tăng, đang giữ hay đang giảm, tính từ các lần cân đã ghi. Mới cân một lần thì ghi "Chưa rõ" và nhắc cân thêm một lần nữa.
- [ASSUMPTION: so lần cân mới nhất với lần cân gần mốc 4 tuần trước nhất, chưa đủ 4 tuần thì so với lần đầu. Lệch dưới 0,5 kg là đang giữ]
- Thẻ cân nặng ở Tổng quan ghi số kg đã giảm hoặc tăng so với lúc bắt đầu, ví dụ "Bạn đã giảm 2 kg", kèm nút ghi cân nặng. Chưa chọn mục tiêu thì thẻ hỏi muốn giảm, giữ hay tăng cân.
- Các số đo không bắt buộc ghi. Bỏ trống số nào cũng lưu được.
- [ASSUMPTION: mục "Đổi mục tiêu" cũng là chỗ sửa mức mong muốn. Đổi sang mục tiêu khác thì mức bắt đầu tính lại từ cân nặng hiện tại, các số đã ghi vẫn giữ nguyên]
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
| OQ-8 | **Thử trên iPhone thật:** thêm lịch nhắc vào Lịch từ web app, và dữ liệu có được giữ lâu dài không. Chưa kiểm chứng | Winston (kiến trúc) | Bắt đầu E01 |
| OQ-4 | **Nơi đặt web app:** dùng dịch vụ miễn phí nào để mở app trên iPhone | Winston (kiến trúc) | Bắt đầu E01 |

Thiết kế màn hình: [bản thiết kế dailynote](https://claude.ai/artifact/JxLSRXc3KHD3pBN2fBjdMD).

Rủi ro:

- **Mất dữ liệu:** dữ liệu chỉ ở trên máy, nên mất máy, xóa app hoặc xóa dữ liệu trình duyệt là mất hết. Cách giảm: xuất dữ liệu ra file (CAP-8) và nhắc xuất mỗi tháng (CAP-7).
- **Bỏ dở:** Hannah chưa có thói quen ghi chép. Cách giảm: nhắc ghi mỗi tối (CAP-7), làm E01 trước và dùng thử thật rồi mới làm tiếp.

Nguồn về các cách đưa app lên iPhone: [Expo, so sánh miễn phí và trả phí](https://expo.dev/blog/apple-developer-program-explained-free-vs-paid), [Apple, các loại tài khoản](https://developer.apple.com/support/compare-memberships).
