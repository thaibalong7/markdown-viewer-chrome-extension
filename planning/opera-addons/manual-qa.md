# Checklist kiểm thử trên Opera

Ô chưa đánh dấu nghĩa là chưa có kết quả, không có nghĩa là lỗi. Test đúng gói ghi trong [README](./README.md#gói-ứng-viên), dùng profile riêng và file mẫu có thể bỏ đi.

## Thông tin lần test

| Mục | Kết quả |
| --- | --- |
| Ngày và người test | 2026-12-29, chạy tự động qua DevTools |
| Hệ điều hành | macOS 27.3 (arm64) |
| Opera và Chromium (xem ở `opera://about`) | Opera 142.0, Chromium 159.0.8154.59, profile tạm |
| SHA-256 của ZIP | `2fb8716541ac7fbc5402cb309a60b51ef1c5d3890abad80960fe5d5a4ac6b07b` |

## Chuẩn bị

1. Giải nén ZIP vào một thư mục mới.
2. Mở `opera://extensions`, bật Developer mode, chọn **Load unpacked** và trỏ tới thư mục đó.
3. Tắt các extension khác. Để nguyên quyền truy cập file ở trạng thái mặc định cho mục 1.
4. Dùng workspace mẫu tại `assets/chrome-web-store/screenshots/demo-workspace/`, sao chép ra nơi khác trước khi test lưu file.

## 1. Chặn nộp

Bất kỳ mục nào lỗi thì chưa nộp. Kết quả ngày 2026-12-29: 11/11 đạt trên macOS với gói 1.0.1.2. Popup được mở dưới dạng tab, chưa kiểm tra bằng nút trên thanh công cụ.

- [x] Extension cài được, `opera://extensions` không báo lỗi manifest, service worker khởi động.
- [x] Khi quyền file đang tắt, Popup và Settings → General báo đúng trạng thái bị chặn.
- [x] Nút mở chi tiết extension đưa tới đúng trang trên Opera. `chrome://extensions/?id=…` mở đúng trang chi tiết của Opera.
- [x] Bật **Allow access to file URLs** trong trang chi tiết: Popup báo sẵn sàng và Viewer hoạt động sau khi tải lại file. Tab Settings đang mở bị trình duyệt đóng, phải mở lại; Chrome for Testing 143 cũng vậy nên không tính là lỗi riêng của Opera.
- [x] Mở `.md` bằng `file://`: hiện Viewer, không phải văn bản thô.
- [x] Files explorer liệt kê file cùng thư mục và mở được file khác. Kiểm tra đồng thời `offscreen` và cách đọc trang danh sách thư mục của Opera.
- [x] Mở liên tiếp nhiều file và nhiều tab: không có lỗi tạo trùng offscreen document.
- [x] Tìm trong tài liệu và tìm trong thư mục đều trả kết quả đúng. Kiểm tra Worker trong offscreen document.
- [x] Code block có màu, công thức KaTeX và sơ đồ Mermaid hiển thị đúng.
- [x] Đổi theme và cỡ chữ, khởi động lại Opera: thiết lập còn nguyên. `storage.sync` đọc và ghi được, trái với tài liệu cũ của Opera. Chưa kiểm tra đồng bộ giữa các thiết bị.
- [x] Không có lỗi ảnh hưởng chức năng trong console. Khi thư mục không có `.gitignore`, service worker ghi `Failed to handle runtime message` và offscreen document ghi `ERR_FILE_NOT_FOUND`; việc quét vẫn hoàn tất.

## 2. Chức năng chính

- [ ] **Open folder** quét được workspace; hủy giữa chừng và hủy hộp thoại chọn đều không làm hỏng giao diện.
- [ ] Editor: bật, chọn đúng file gốc, cấp quyền ghi, lưu và tải lại để xác nhận nội dung trên đĩa.
- [ ] Editor: từ chối quyền hoặc chọn sai file thì không mất bản nháp.
- [ ] Sửa file bằng ứng dụng khác: extension phát hiện và hiện phần so sánh thay đổi.
- [ ] Export HTML, Word, Mermaid SVG và PNG tải về đúng file.
- [ ] Print hoặc Save as PDF chạy được.
- [ ] Tên file có dấu tiếng Việt, khoảng trắng và ký tự `#` hoặc `%`.
- [ ] Recent files mở lại được tài liệu.
- [ ] Custom theme có ảnh nền: lưu, tải lại, xóa.
- [ ] Đổi ngôn ngữ giao diện; **Browser language** nhận đúng ngôn ngữ của Opera.

## 3. Tích hợp với Opera

- [ ] Popup không bị cắt và không có thanh cuộn ngang.
- [ ] Phím tắt tìm kiếm không xung đột với phím tắt của Opera.
- [ ] Sidebar của Opera không che hoặc làm vỡ bố cục Viewer, kể cả cửa sổ hẹp.
- [ ] Tắt và bật lại ad blocker của Opera: Viewer vẫn hoạt động.
- [ ] Bật force dark pages, nếu phiên bản có: ghi lại mức ảnh hưởng tới theme.
- [ ] Settings → About và các câu nhắc đến Chrome: ghi lại câu nào sẽ gây hiểu nhầm trên Opera.
- [ ] Nếu Opera có đồng bộ extension data: ghi lại thiết lập có đồng bộ giữa hai profile không. Không quảng cáo tính năng này khi chưa xác nhận.

## 4. Hệ điều hành

Opera cho biết họ kiểm tra trên cả ba hệ điều hành.

- [ ] macOS: toàn bộ mục 1–3.
- [ ] Windows: toàn bộ mục 1, thêm đường dẫn `file:///C:/…`, chuyển thư mục và lưu file.
- [ ] Linux: tối thiểu toàn bộ mục 1.

## 5. Kiểm tra gói

- [x] SHA-256 của file sắp tải lên khớp với bản đã test.
- [ ] Làm theo hướng dẫn build trong [hồ sơ](./submission-form.md#build-instructions-for-reviewers) từ bản clone sạch, gồm một lần trên Windows.

## Kết quả

| Ghi nhận | Mức độ | Hướng xử lý |
| --- | --- | --- |
| Đổi quyền file làm đóng tab Settings, trên cả Opera và Chrome for Testing 143 | Nhẹ | Hướng dẫn reviewer cho Opera không yêu cầu giữ tab Settings. Hướng dẫn reviewer cho Chrome đang nói trạng thái cập nhật mà không cần mở lại Settings; nên kiểm tra và sửa. |
| Thiếu `.gitignore` bị ghi thành lỗi trong console | Nhẹ | Có thể hạ mức log khi file tùy chọn không tồn tại. |
| Trang chi tiết và hướng dẫn quyền file vẫn nhắc đến Chrome | Trung bình | Xem mục để sau trong [README](./README.md#để-sau-không-chặn-việc-nộp). |

Kết luận: mục 1 đạt trên macOS. Trong mục 5, hash khớp và build lại trên macOS cho nội dung giống ZIP; chưa thử trên Windows. Mục 2, 3 và các hệ điều hành khác chưa test, được chấp nhận là rủi ro không chặn việc nộp.
