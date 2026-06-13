# Sunny Mini Games - GitHub Safe v3

Bản này dùng cho trường hợp upload vào GitHub Pages mà bấm game vẫn đứng ở menu.

Điểm sửa:
- Bỏ đăng ký Service Worker để tránh cache PWA giữ bản cũ.
- Nút chọn game có `onclick` trực tiếp.
- Vẫn giữ listener JavaScript dự phòng.
- Giữ 3 game.
- Giữ âm thanh thật online.
- Không có Game 4.

## Cách upload

Upload đè toàn bộ file/thư mục này lên đúng thư mục GitHub Pages anh đang dùng:

- `index.html`
- `manifest.webmanifest`
- `sw.js`
- `.nojekyll`
- `assets/`

Nếu anh upload vào thư mục mới, link phải trỏ đúng tới thư mục đó, ví dụ:

`https://ten-github.github.io/repo-name/thu-muc-moi/`

## Sau khi upload

1. Mở link bằng Safari.
2. Thêm sau link đoạn `?v=3`, ví dụ:
   `https://ten-github.github.io/repo-name/thu-muc-moi/?v=3`
3. Reload 2 lần.
4. Nếu đã thêm ra màn hình chính, hãy xóa icon cũ rồi thêm lại.
