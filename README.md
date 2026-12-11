# CapCut-Style Studio (Photo & Video Web App)

Web app chỉnh sửa ảnh và dựng video phong cách CapCut viết bằng HTML/CSS/JS thuần, phù hợp đưa lên **GitHub Pages** hoặc bọc **WebView**.

## Tính năng chính
- **Chỉnh ảnh:**
  - Tỉ lệ khung hình cắt (`Tự do`, `1:1`, `4:5`, `9:16`, `16:9`), kéo khung cắt, xoay/lật, hoàn tác (`Undo`) & khôi phục.
  - Chỉnh sáng, tương phản, bão hòa, blur, hue, vignette và bộ lọc nhanh (`Rực rỡ`, `Trắng đen`, `Ấm áp`, `Lạnh / Film`).
  - Chèn chữ (có nền) và nhãn dán emoji, kéo thả vị trí trực tiếp trên canvas, xuất `PNG`.
- **Dựng video (Timeline):**
  - Thêm nhiều clip vào Timeline, tách clip tại mốc phát, đổi thứ tự trái/phải, xóa clip, lấy mốc đầu/cuối nhanh.
  - Điều chỉnh tốc độ (`0.5x` - `2.0x`), xoay góc, tắt tiếng gốc, bộ lọc màu, phụ đề (`Trên` / `Giữa` / `Dưới`), khung hình (`9:16`, `1:1`, `16:9`) và lồng nhạc nền.
  - Xuất `MP4` qua `@ffmpeg/ffmpeg` (tải ESM/WASM lúc chạy; hiệu năng phụ thuộc RAM/CPU thiết bị và chính sách trình duyệt).

## Cách chạy trên GitHub Pages
1. Tạo repository mới trên GitHub và tải file `index.html` lên thư mục gốc.
2. Vào **Settings > Pages**, chọn nhánh deploy (`main` / root) và lưu.
3. Mở đường dẫn GitHub Pages để sử dụng hoặc trỏ WebView của ứng dụng tới địa chỉ này.
