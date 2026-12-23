# Cờ Tướng (Xiangqi) - Web App

Ứng dụng cờ tướng chạy hoàn toàn trên trình duyệt, sẵn sàng đẩy lên GitHub Pages.

## Tính năng
- Luật cờ tướng đầy đủ (tướng, sĩ, tượng, mã, xe, pháo, tốt)
- Kiểm tra chiếu, chiếu bí
- Chơi 2 người trên cùng thiết bị
- Hoàn tác nước đi
- **Âm thanh hiệu ứng** (đi quân / ăn quân / chiếu) bằng Web Audio API
- **Nhạc nền** đơn giản (bật/tắt được)
- Giao diện đẹp, hỗ trợ cảm ứng (mobile)

## Cách chạy
1. Mở file `index.html` trực tiếp bằng trình duyệt, hoặc
2. Đẩy lên GitHub và bật GitHub Pages.

## Đưa lên GitHub cá nhân
```bash
# Trong thư mục chứa index.html
git init
git add .
git commit -m "Initial commit: Xiangqi web app"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/xiangqi.git
git push -u origin main
```

Sau đó vào Settings → Pages → chọn branch `main` / root.

## Ghi chú âm thanh
- Âm thanh và nhạc nền được tạo bằng Web Audio API nên không cần file âm thanh bên ngoài.
- Nếu muốn dùng file MP3/WAV thật, bạn có thể thêm thư mục `sounds/` và chỉnh lại phần audio trong `index.html`.

## License
MIT - tự do sử dụng và chỉnh sửa.
