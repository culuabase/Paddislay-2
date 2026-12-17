# Hướng dẫn build (tiếng Việt)

1. Tạo repo trống trên GitHub, rồi trong thư mục này chạy:
   git init && git add . && git commit -m "init" && git branch -M main
   git remote add origin https://github.com/<ten-ban>/PadDisplay.git
   git push -u origin main
2. Vào tab Actions > workflow "build" (hoặc bấm Run workflow). Chờ khoảng 10-20 phút.
3. Tải Artifacts:
   - PadDisplay-android            -> PadDisplay.apk  (cài lên máy tính bảng)
   - PadDisplay-windows-installer  -> PadDisplay-Setup-0.4.3.exe (cài lên PC Windows)

Ghi chú: thư mục host/third_party/padmic đã được chép sẵn nội dung của acxmic
(trước đây là submodule rỗng), và file .gitmodules đã được xóa để checkout không lỗi.
