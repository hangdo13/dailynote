<!-- Verified 2026-12-30 against 114a3c2. -->

# lumi

lumi là web app cá nhân cho một người dùng, mở từ màn hình chính iPhone, gồm ba phần: Kế hoạch, Chi tiêu, Sức khỏe. Repo hiện chỉ có bộ công cụ BMad, chưa có code app và chưa chọn công nghệ. Yêu cầu chi tiết nằm trong PRD, không nằm trong file này.

## Quy tắc bắt buộc

- Khi còn phân vân, thắc mắc hoặc chưa rõ kết quả, phải hỏi và chờ chủ repo xác nhận trước khi thực hiện hay thay đổi. Không tự đoán rồi làm. Gom các câu hỏi vào một lần, kèm phương án đề xuất.
- Không gửi dữ liệu người dùng tới bất kỳ server nào, kể cả analytics, báo lỗi và đồng bộ cloud. Lưu trên máy; dữ liệu chỉ rời app qua file xuất do người dùng tự bấm.
- Mọi màn hình phải mở được, xem được và ghi được khi mất mạng. Ngoại lệ duy nhất: mở bài viết ở trang gốc.
- Đổi cấu trúc dữ liệu thì phải kèm bước chuyển đổi giữ nguyên mọi bản ghi cũ, và cập nhật cả phần xuất và nạp file.
- Lịch nhắc đưa sang Lịch iPhone không được chứa số cân, số đo hay số tiền.
- Không thêm tài khoản, đăng nhập, nhiều người dùng, kết nối ngân hàng, hoặc dịch vụ phải trả phí.
- Repo này công khai: không commit dữ liệu thật của người dùng, file xuất hay khóa bí mật. Dữ liệu mẫu và test dùng số bịa.
- Không push thẳng lên `main`. Làm trên nhánh riêng rồi mở pull request để chủ repo merge.

## Tài liệu ở đâu

- Trước khi thiết kế, chia việc hoặc viết code cho một tính năng: đọc `docs/project-context.md`, rồi đọc phần epic tương ứng trong PRD.
- PRD chưa nằm trong repo. Trong project Claude "Daily note", đọc `/mnt/project-files/prd/prd-dailynote.md`; link bản thiết kế nằm ở cuối PRD. Không mở được thì hỏi chủ repo, không tự đoán yêu cầu.
- PRD và file trong repo khác nhau thì theo PRD, và báo lại chỗ lệch. PRD còn thay đổi, nên đọc lại bản mới nhất mỗi lần bắt đầu việc.
- Tài liệu do BMad tạo ra được ghi vào `_bmad-output/` (đặt trong `_bmad/config.toml`).

## Chạy và kiểm tra

- TODO: lệnh cài đặt, chạy, test và build. Chưa có vì chưa chọn công nghệ; điền sau khi có code và đã chạy thử lệnh. Đừng đoán lệnh.
- Script trong `_bmad/` chạy bằng `uv run <script>`, không gọi `python` trực tiếp; cần Python 3.11 trở lên.

## Quy ước riêng

- Tên app là "lumi". "dailynote" là tên cũ, chỉ còn dùng cho tên repo và đường dẫn, không đưa lên giao diện.
- Chữ trên giao diện viết bằng tiếng Việt có dấu. Tên ba phần luôn đúng là "Kế hoạch", "Chi tiêu", "Sức khỏe".
- Trả lời chủ repo bằng tiếng Việt, câu ngắn, ít thuật ngữ kỹ thuật.
- Trong PRD, `[ASSUMPTION: ...]` là đề xuất chưa được xác nhận: trước khi làm một tính năng, liệt kê các đề xuất liên quan để chủ repo xác nhận một lần.
- Không sửa tay `.claude/skills/`, `_bmad/scripts/` hay `skills-lock.json`, vì cập nhật BMad sẽ ghi đè. Muốn đổi cách BMad chạy thì đặt trong `_bmad/custom/` bằng skill `bmad-customize`.
