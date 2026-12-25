# OpenPresenter

Phần mềm trình chiếu miễn phí cho Hội Thánh: lời bài hát, Kinh Thánh, ảnh và video lên máy chiếu. Dùng được khi không có mạng.

Kho này chỉ chứa bản cài đặt. Tải ở mục [Releases](https://github.com/andyphan0508/OpenPresenter-Releases/releases).

## Chọn file nào

Cần macOS 12 trở lên. Bấm biểu tượng quả táo → **Giới thiệu về máy Mac này** để xem loại chip.

| Máy Mac | File |
| --- | --- |
| Chip Apple (M1, M2, M3…) | `OpenPresenter-…-arm64.dmg` |
| Chip Intel | `OpenPresenter-….dmg` (không có chữ `arm64`) |

Phát trực tiếp và thiết bị Blackmagic chỉ dùng được trên máy chip Apple.

## Cài đặt

1. Mở file `.dmg`, kéo OpenPresenter vào thư mục Applications.
2. Mở OpenPresenter. macOS sẽ chặn vì app chưa được Apple xác nhận. Bấm **Xong**.
3. Vào **Cài đặt hệ thống → Quyền riêng tư & Bảo mật**, kéo xuống cuối và bấm **Vẫn mở**, rồi xác nhận.

macOS 14 trở về trước: chuột phải vào app, chọn **Mở**, rồi bấm **Mở** lần nữa.

## Cập nhật

Trong app: **Cài đặt → Cập nhật → Kiểm tra bản mới**. App không tự kiểm tra. Bản 1.2.0 trở về trước phải tải tay một lần từ trang này.

Trước khi cập nhật, nên chép thư mục `~/Library/Application Support/open-presenter/backups` ra USB.

## Giấy phép

OpenPresenter chuyển đổi ảnh và video bằng FFmpeg và x264 (GPL), dav1d (BSD), chạy như chương trình riêng. Mã nguồn của chúng nằm trong file `ffmpeg-source.tar` ở mỗi bản phát hành.

OpenPresenter là dự án độc lập, không liên quan đến ProPresenter hay Renewed Vision.
