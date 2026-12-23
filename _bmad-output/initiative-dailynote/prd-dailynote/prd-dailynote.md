---
title: "dailynote"
template: prd
version: 1.5.0
status: draft
created: "2026-12-23"
updated: "2026-12-23"
sources: ["Yêu cầu của Hannah trong chat, 2026-12-23"]
---

# dailynote

## Table of Contents
<!-- open -->

## Problem and users
dailynote là app mobile cho cá nhân, gom ba việc vào một chỗ: việc cần làm mỗi ngày, cân nặng và số đo, chi tiêu mỗi ngày.

Lời của Hannah: "Tạo 1 mobile app cho cá nhân, dùng để lưu lại các việc cần làm mỗi ngày, lưu lại số cân nặng, số đo, nhắc nhỏ cập nhật sau mỗi 1 tuần để chăm lo sức khỏe. Lưu lại các khoản chi tiêu mỗi ngày để đo chi tiêu nhắc nhỏ sử dụng, nhắc nhỏ cài budget"

- **Người dùng:** chỉ một mình Hannah, trên iPhone. App không dành cho người khác.
- **Vấn đề:** hiện việc cần làm, cân nặng, số đo và chi tiêu chưa được ghi ở đâu, nên app bắt đầu từ thói quen mới, không có dữ liệu cũ để chuyển sang.
- **Sản phẩm mới:** repo chưa có code.

## OKRs
<!-- open -->

## Scope and non-goals
<!-- open -->
Trong phạm vi:

- Ghi việc cần làm mỗi ngày.
- Lên plan và đặt goal cho tuần và tháng.
- Gắn tag đơn giản cho mỗi việc và mỗi khoản chi, ví dụ Bản thân, Gia đình, Nhà cửa. [ASSUMPTION: việc và chi tiêu dùng chung một bộ tag, và Hannah tự thêm được tag]
- Lưu cân nặng và số đo, nhắc cập nhật mỗi tuần.
- Lưu các khoản chi tiêu mỗi ngày và xem đã chi bao nhiêu.
- Nhắc về việc chi tiêu. [ASSUMPTION: nhắc khi chi gần chạm hoặc vượt budget]
- Nhắc cài budget. [ASSUMPTION: mỗi tháng một lần]

Không làm:

- Tài khoản, đăng nhập, nhiều người dùng.
- Đồng bộ hoặc sao lưu dữ liệu lên cloud.

## Invariants
<!-- open -->
- **INV-1 — Dữ liệu ở trên máy:** The dailynote app shall store every task, goal, body measurement, expense and budget only on Hannah's iPhone.

## Shared nouns and seams
<!-- open -->

## Journeys
<!-- open -->

## Capabilities Matrix
<!-- open -->

## Epic map
<!-- open -->
[ASSUMPTION: cách chia tạm, chờ Hannah xác nhận]

### E01: Việc hằng ngày
Ghi việc mỗi ngày kèm tag, đánh dấu khi xong, lên plan và đặt goal cho tuần và tháng.

### E02: Chi tiêu và budget
Ghi chi tiêu mỗi ngày kèm tag, cài budget, nhận nhắc về chi tiêu và budget.

### E03: Cân nặng và số đo
Ghi cân nặng và số đo, nhận nhắc cập nhật mỗi tuần.

## Deferred decisions and risks
<!-- open -->
| Câu hỏi | Ai quyết định | Cần trước khi |
|---|---|---|
| **OQ-1 — Cách đưa app lên iPhone:** web app trên màn hình chính (miễn phí, nhắc theo lịch qua Lịch của iPhone) hay app iPhone thật (Apple Developer Program, 99 USD mỗi năm, có thông báo riêng) | Hannah | Bắt đầu code |

Rủi ro:

- **Mất dữ liệu:** dữ liệu chỉ ở trên máy, nên mất máy hoặc xóa app là mất hết. Đề xuất: cho xuất ra một file để Hannah tự giữ. [ASSUMPTION: Hannah muốn có tính năng này]

Nguồn cho OQ-1: [Expo, so sánh miễn phí và trả phí](https://expo.dev/blog/apple-developer-program-explained-free-vs-paid), [Apple, các loại tài khoản](https://developer.apple.com/support/compare-memberships).
