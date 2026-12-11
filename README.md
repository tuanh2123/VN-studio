# CapCut-Style Studio (Photo & Video Web App)

Bản sửa lỗi cảm ứng di chuyển chữ/emoji và thay thế FFmpeg.wasm bằng engine render trực tiếp qua **HTML5 Canvas + Web Audio + MediaRecorder**, giúp xuất video ổn định ngay trên GitHub Pages và Android WebView mà không cần `SharedArrayBuffer`.

## Các lỗi đã khắc phục
1. **Di chuyển chữ & emoji trên ảnh:** Chuyển sang `Pointer Events` (`pointerdown` / `pointermove` / `pointerup`) kèm `touch-action: none` và vùng chạm mở rộng, kéo mượt bằng cả ngón tay trên điện thoại lẫn chuột.
2. **Sửa & xuất video không chạy:** Loại bỏ thư viện `FFmpeg.wasm` ngoài (thường lỗi trên GitHub Pages / WebView do thiếu header COOP/COEP), thay bằng pipeline native render từng clip trên Timeline + bộ lọc + phụ đề + lồng nhạc nền.
