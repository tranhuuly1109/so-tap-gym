# Đóng gói APK và đăng web (làm trên máy tính)

1. Giải nén file zip.
2. Đăng nhập github.com, bấm **New repository**, đặt tên `so-tap-gym`, chọn **Public**, bấm **Create**.
3. Vào **Settings > Pages**, ở mục Source chọn **GitHub Actions**.
4. Bấm **uploading an existing file** (ở trang chính của kho), kéo thả các mục `app`, `build.gradle`, `settings.gradle` vào, bấm **Commit changes**.
5. Thư mục `.github` là thư mục ẩn, dễ bị sót. Bấm **Add file > Create new file**, gõ tên `.github/workflows/apk.yml`, mở file `apk.yml` trong bản giải nén bằng Notepad, chép toàn bộ nội dung vào, rồi **Commit changes**.
   (Máy Mac: trong Finder bấm Cmd+Shift+. để thấy thư mục ẩn.)
6. Mở tab **Actions**, đợi lượt chạy mới nhất có dấu tích xanh (vài phút).
7. Bấm vào lượt đó, kéo xuống **Artifacts**, tải `SoTapGym-apk`, giải nén ra `app-debug.apk`.
8. Chép sang điện thoại, mở file, cho phép "Cài ứng dụng không rõ nguồn gốc".

Địa chỉ web: `https://<tên-tài-khoản>.github.io/so-tap-gym/`

Sửa ứng dụng: thay file `app/src/main/assets/index.html`, GitHub tự đóng gói lại. Cài đè APK mới, dữ liệu vẫn còn.
Nên sao lưu trong mục Cài đặt trước khi gỡ ứng dụng.

Không tải `app/personal.keystore` lên kho công khai. Để APK giữ cùng chữ ký giữa các lần cập nhật, lưu nội dung file dưới dạng Base64 trong **Settings > Secrets and variables > Actions** với tên `APP_KEYSTORE_B64`. Workflow sẽ khôi phục khóa trong lúc build.
