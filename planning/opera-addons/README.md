# Opera Add-ons — chuẩn bị nộp

Trạng thái ngày 2026-12-29: **phần chặn nộp đạt trên Opera 142 (macOS), chưa nộp**. Phạm vi chỉ gồm Opera desktop. Quyết định nộp dựa trên [checklist kiểm thử](./manual-qa.md); nội dung điền form nằm trong [hồ sơ nộp](./submission-form.md).

## Gói ứng viên

| Mục | Giá trị |
| --- | --- |
| Gói | `releases/markdown-plus-v1.0.1.2/markdown-plus-v1.0.1.2.zip` (thư mục `releases/` không có trong Git) |
| SHA-256 | `2fb8716541ac7fbc5402cb309a60b51ef1c5d3890abad80960fe5d5a4ac6b07b` |
| Source tương ứng | commit `5a45f3d` |
| Build lại | Ngày 2026-12-29, build sạch từ commit này trên macOS với Node 20.19.5 cho ra nội dung giống hệt ZIP. Chưa thử trên Windows hoặc Linux. |

`release.json` ghi commit `d5ea7e3` với `dirty: true` vì gói được build trước khi commit release. Khi gửi source cho Opera, dùng `5a45f3d`.

## Đối chiếu tiêu chí Opera

| Tiêu chí | Tình trạng |
| --- | --- |
| Có thể review code; code minify phải kèm source và cách build lại | Đạt trên macOS. Repo công khai, hướng dẫn build đã có trong hồ sơ. Nên thử trên Windows vì một developer trên forum từng bị reviewer yêu cầu. |
| Không tải JavaScript từ ngoài | Theo privacy disclosure hiện có, runtime được đóng gói toàn bộ. File HTML/Word export có công thức vẫn link CSS KaTeX trên jsDelivr. |
| Không xin quyền thừa | Có `storage`, `offscreen`, `downloads` và `file:///*`; lý do từng quyền có trong hồ sơ. |
| Không có file thừa | ZIP không chứa `.DS_Store` hay source map. Nộp file ZIP, không tự nén lại thư mục `extension/` vì thư mục này có `.DS_Store`. |
| Thư viện không có lỗ hổng đã biết | Không còn mục high; còn 3 mục low liên quan KaTeX, cần nâng major. |
| Icon PNG không interlaced | Đạt. |
| Screenshot tối đa 800×600, khuyên dùng 612×408 | Có 4 ảnh 612×408 trong [`assets/opera-addons/`](../../assets/opera-addons/), chụp nội dung trang trên Opera, không có khung trình duyệt. |
| Chạy trên Windows, Mac và Linux | macOS: phần chặn nộp đạt 11/11. Windows và Linux **chưa test**. |

## Việc cần xong trước khi nộp

- [x] Chạy phần "Chặn nộp" trong [checklist](./manual-qa.md) trên Opera Stable cho macOS.
- [x] Vá hai mục high: `dompurify` 3.5.2, `es-toolkit` 1.54.0. Đạt 1.555 test và 38 kiểm tra sanitizer trên Opera 142.
- [x] Build gói 1.0.1.2 và chạy lại phần "Chặn nộp" trên đúng ZIP này.
- [x] Chụp screenshot trên Opera.
- [ ] Đăng nhập Opera, đối chiếu form thật với [hồ sơ](./submission-form.md), tải ZIP và 4 ảnh lên rồi nộp. Form nằm sau đăng nhập nên tên trường và giới hạn ký tự chưa được xác minh.

## Để sau, không chặn việc nộp

- [ ] Test trên Windows và Linux, và các mục 2–3 của [checklist](./manual-qa.md). Opera tự kiểm tra trên cả ba hệ điều hành nên lỗi ở đây có thể khiến gói bị trả về.
- [ ] Chữ "Chrome" trong mô tả manifest và giao diện ở cả 7 ngôn ngữ.
- [ ] 3 cảnh báo low của KaTeX; đánh giá cùng [việc tồn đọng của Chrome Web Store](../chrome-web-store/README.md).
- [ ] Privacy policy đang viết cho Chrome, gồm Chrome Sync. `storage.sync` lưu được trên Opera nhưng chưa rõ có đồng bộ giữa các thiết bị không.

## Nguồn

- [Opera: Publishing Guidelines](https://help.opera.com/en/extensions/publishing-guidelines/)
- [Opera: Acceptance Criteria](https://help.opera.com/en/extensions/acceptance-criteria/)
- [Opera: Extension APIs](https://help.opera.com/en/extensions/apis/) — tài liệu cũ: ghi không hỗ trợ `storage.sync` và không nhắc `offscreen`. Trang manifest của Opera vẫn hướng dẫn `manifest_version: 2`. Test trên Opera 142 cho thấy cả hai API đều chạy.

Khi đã đăng, chuyển thông tin lâu dài sang `docs/` và xóa thư mục này.
