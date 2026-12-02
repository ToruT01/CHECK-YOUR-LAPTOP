# NEXUS System Monitor

Phần mềm giám sát và tối ưu máy tính Windows. Không cần cài Python hay cài đặt gì thêm.

## Cách mở

1. Chép `NexusMonitor.exe` vào một thư mục cố định, ví dụ `D:\NexusMonitor`.
2. Nhấp đúp để mở.
3. Chọn **Yes** khi Windows hỏi quyền Administrator.

Nếu Windows SmartScreen chặn, chỉ bấm **More info → Run anyway** khi bạn nhận file từ nguồn tin cậy.

## Các màn hình

| Mục | Dùng để |
|---|---|
| **Giám sát** | Xem FPS, nhiệt độ và tải CPU, mạng, pin, RAM, ổ C: |
| **Tối ưu** | Dọn RAM, xóa file tạm, đổi chế độ nguồn, flush DNS, Game Boost, tắt ứng dụng ngốn RAM |
| **PowerShell** | Chạy lệnh PowerShell với quyền Admin |
| **HUD & Cài đặt** | Chỉnh HUD mini và tự khởi động cùng Windows |

## Thao tác nhanh

- **F9:** bật hoặc tắt HUD mini.
- **Di chuyển HUD:** kéo bằng chuột (khi đã tắt xuyên chuột).
- **Di chuyển cửa sổ:** kéo thanh tiêu đề phía trên.
- **Khay hệ thống:** chuột phải vào icon để mở app, bật HUD, dọn RAM hoặc thoát hẳn.

## Tùy chọn ở thanh dưới cùng

- **Báo pin ≥85%:** nhắc rút sạc.
- **Báo nhiệt ≥85°C:** cảnh báo CPU quá nóng.
- **Đóng = ẩn xuống khay:** nút ✕ chỉ ẩn ứng dụng, không thoát.

## Đổi logo

Đặt ảnh tên `logo.png` cạnh file exe rồi mở lại ứng dụng. Nên dùng ảnh vuông, nền trong suốt, cỡ 128×128. Logo này chỉ đổi ở góc sidebar, không đổi icon của file exe.

## Lưu ý trước khi dùng

- **Xóa Temp** xóa vĩnh viễn file tạm và Prefetch, không vào Thùng rác.
- **KILL** (bấm hai lần) tắt ứng dụng ngay, dữ liệu chưa lưu có thể mất.
- **Game Boost** dọn RAM và chuyển sang nguồn hiệu năng tối đa, máy laptop sẽ tốn pin hơn.
- **PowerShell** chạy với quyền Admin. Không dán lệnh mà bạn không hiểu.

## Gỡ bỏ

1. Tắt **Tự khởi động cùng Windows** trong HUD & Cài đặt.
2. Thoát hẳn ứng dụng từ khay hệ thống.
3. Xóa thư mục chứa file exe.

Nếu đã dùng chế độ nguồn hoặc Game Boost, hãy chuyển về **Cân bằng** trước khi gỡ.

## Gặp sự cố

| Hiện tượng | Cách xử lý |
|---|---|
| App không mở hoặc tự tắt | Xem `nexus_error.log` cạnh file exe |
| Cài đặt bị lỗi | Thoát app, xóa `nexus_config.json` rồi mở lại |
| FPS luôn là 0 | Mở một game để kiểm tra; bản đóng gói có thể thiếu `PresentMon.exe` |
| Nhiệt độ hiện N/A | Máy hoặc cảm biến có thể không được hỗ trợ |
| Mục pin hiện AC | Không đọc được pin, thường gặp ở máy bàn |
| F9 không hoạt động | Kiểm tra ứng dụng khác có đang chiếm phím F9 |
| Không tự khởi động sau khi chuyển file | Tắt rồi bật lại tùy chọn tự khởi động |
