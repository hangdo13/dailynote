# Bối cảnh dự án lumi

Bản tóm tắt để agent hiểu app lumi trước khi làm. Repo vẫn tên là `dailynote`. File này chỉ giữ những điều ít thay đổi. Chi tiết màn hình, quy tắc tính và tiêu chí kiểm tra nằm trong PRD (cách mở: xem `AGENTS.md`). Tóm tắt từ PRD 1.20.0, ngày 2026-12-30.

## App này để làm gì

Gom kế hoạch mỗi ngày, chi tiêu, và cân nặng cùng số đo vào một chỗ. Mục tiêu là để việc ghi chép thành thói quen, nên thao tác nhập phải nhanh và ít bước.

- **Người dùng:** một người, dùng trên iPhone.
- **Nền tảng:** web app thêm vào màn hình chính, miễn phí. App iPhone thật để sau.
- **Màn hình chính:** Tổng quan, tóm tắt cả ba phần.

## Từ dùng trong dự án

| Từ | Nghĩa | Dễ nhầm |
|---|---|---|
| Việc | Một dòng kế hoạch thuộc một ngày, có thể có giờ | Không có trạng thái xong hay chưa xong, không tự chuyển sang ngày khác |
| Mục tiêu kế hoạch | Điều muốn đạt, có tên và ngày muốn đạt | Tên mục tiêu cũng là một tag kế hoạch. Không theo dõi tiến độ. Khác với mục tiêu cân nặng |
| Tag kế hoạch, tag chi tiêu | Nhãn có màu | Hai bộ tag tách riêng, tag của phần nào chỉ dùng ở phần đó |
| Tài khoản, còn gọi là "sổ" | Nơi để tiền, như tiền mặt hay ngân hàng | Không phải tài khoản đăng nhập, không kết nối ngân hàng |
| Budget | Mức chi tối đa trong một tháng, chung hoặc theo tag chi tiêu | Khác với budget riêng |
| Budget riêng | Tiền cho một việc cụ thể, như du lịch, không tính theo tháng | Có hai loại: có sẵn tiền, và để dành dần. Tên budget riêng cũng là một tag chi tiêu |
| Mức mong muốn | Cân nặng hoặc số đo muốn đạt | Chỉ nằm trong Sức khỏe |
| Calo cần ăn hôm nay | Số ước tính app gợi ý cho một ngày | Không phải tổng calo đã ăn, app không cộng calo |
| Tra kcal | Tìm số kcal của một món trong bảng có sẵn trong app | Chỉ để xem, không phải ghi món đã ăn |

## Quy tắc xuyên suốt

- Ghi thu thì cộng, ghi chi thì trừ vào đúng tài khoản đã chọn, với khoản của mọi ngày, kể cả ghi bù. Sửa hoặc xóa một khoản thì tính lại tài khoản đó.
- Tổng tài sản luôn bằng tổng các tài khoản. Tiền thu không nằm trong tổng đã chi.
- Số trên Tổng quan phải khớp với số trong từng phần.
- Thông báo chỉ hiện trong app. Nhắc nhở ngoài màn hình khóa đi qua Lịch iPhone, vì gửi thông báo khi app đã đóng cần có server.
- Sức khỏe không hỏi, không ghi và không nhắc về món đã ăn hay buổi tập, và không có mục tiêu tuần hay tổng kết tuần.

## Thứ tự làm

1. **E01 Kế hoạch:** gồm cả cách lưu dữ liệu, tag, khung Tổng quan, Cài đặt, xuất và nạp file. Hai phần sau dùng lại những thứ này.
2. **E02 Chi tiêu**
3. **E03 Sức khỏe:** theo dõi cân nặng và số đo, số calo cần ăn mỗi ngày, tra kcal món ăn, và Góc đọc.

## Cần chốt trước khi bắt đầu E01

- Công nghệ dùng để viết app.
- Dịch vụ miễn phí để đặt web app (OQ-4).
- Thử trên iPhone thật: thêm lịch nhắc từ web app, và dữ liệu có được giữ lâu dài không (OQ-8).
