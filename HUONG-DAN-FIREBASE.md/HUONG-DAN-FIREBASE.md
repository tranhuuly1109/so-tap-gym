# Tự đồng bộ bằng Firebase (gói Spark miễn phí)

Làm một lần trên máy tính.

## A. Tạo Firebase
1. Vào https://console.firebase.google.com, đăng nhập Google, bấm tạo dự án mới, tên `so-tap-gym`. Google Analytics: tắt. Không cần thêm thẻ.
2. Menu trái, mục Authentication: bấm **Get started**, chọn **Email/Password**, bật công tắc đầu tiên, **Save**.
3. Tab **Users > Add user**: nhập email và đặt một mật khẩu mới, riêng cho ứng dụng.
4. Tab **Settings > User actions**: bỏ chọn **Enable create (sign-up)**, **Save**. Người lạ sẽ không tự đăng ký được.
5. Menu trái, **Databases & Storage > Firestore > Create database**. Chọn **Standard edition**, giữ Database ID là `(default)`, chọn khu vực gần bạn (ví dụ asia-southeast1 Singapore), chế độ **production mode**, **Create**.
6. Trong Firestore, tab **Rules**: xoá hết, dán đoạn sau rồi bấm **Publish**.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

7. Bấm biểu tượng bánh răng > **Project settings > General**. Chép **Project ID** và **Web API Key**.

## B. Đưa bản ứng dụng mới lên GitHub
- Chưa tạo kho: làm theo `HUONG-DAN.md` bằng file zip mới này.
- Đã có kho: thay 3 file `app/src/main/assets/index.html`, `app/src/main/AndroidManifest.xml`, `app/build.gradle`. Mở thư mục tương ứng trên GitHub, **Add file > Upload files**, **Commit**. Đợi Actions có dấu tích xanh rồi tải và cài APK mới.

## C. Đăng nhập trên từng thiết bị
1. Đang có dữ liệu ở đâu thì tạo bản sao lưu trước cho chắc.
2. Mở app (hoặc web GitHub) > **Cài đặt > Tự đồng bộ**, nhập Project ID, Web API Key, email, mật khẩu.
3. Nên đăng nhập máy có dữ liệu trước, máy còn lại sau.

Ứng dụng đồng bộ khi mở, khi chuyển qua lại và vài giây sau khi bạn sửa. Mất mạng vẫn ghi được, có mạng sẽ đồng bộ.
Toàn bộ dữ liệu nằm trong một bản ghi (giới hạn khoảng 1 MB), đủ dùng rất lâu; nếu thấy báo lỗi quá dung lượng thì nhắn để chỉnh.
