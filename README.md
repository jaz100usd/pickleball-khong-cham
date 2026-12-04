# Pickleball Không Chạm 3D — Bản mẫu web (04/12/2026)

Bản mẫu 3D thật dựng theo `~/workspace/y-tuong-game/pickleball-khong-cham-mo-ta-day-du.md`
(lệnh thầy tối 03/12/2026: "mai mình là thử đánh pickeball ảo xem").

## Chơi thế nào
- **Bằng camera (đúng chất game):** bấm "Bắt đầu bằng camera" → cho phép webcam →
  giơ 1 bàn tay trước camera, **tay chính là vợt**, vung tay là đánh bóng.
- **Bằng chuột (test nhanh, không cần camera):** bấm "Chơi ngay bằng chuột" →
  rê chuột di vợt, bấm chuột để giao bóng.
- Giao bóng chéo sân, bóng giao phải nảy 1 lần mới được đánh; rally tính điểm tới 11
  (cách biệt 2, tối đa 15). Đối thủ ảo cấp Dễ: tốc độ 2,2 m/s, sai số ±1,2 m,
  tự đánh hỏng 18%. Có vòng báo điểm rơi + bóng đổ trên sân để canh thời gian.

## File
- `index.html` — 1 file duy nhất (Three.js 0.160 + MediaPipe Hands qua CDN jsdelivr,
  đúng mẫu bóng rổ đang chạy). `shot-demo.png` — ảnh chụp bản chạy thật.

## Đã kiểm chứng thật trên máy (04/12/2026 ~07:15 giờ VN)
- `node --check` qua cú pháp module: OK.
- Chạy headless Chromium (WebGL swiftshader) với `?demo=1` (chế độ tự chơi để
  kiểm chứng máy): canvas render được, **0 lỗi JS**, máy trạng thái chạy đủ
  giao bóng → rally → kết điểm; tỉ số demo 1–1 (cả 2 bên đều ghi được điểm),
  2 điểm đã kết thúc trong 30 giây ảo. Ảnh chụp: sân/lưới/vợt/đối thủ/HUD đều hiện.
- Lưu ý môi trường kiểm chứng: Chrome trên máy PHỤ không ra được Internet nên
  bản kiểm chứng dùng bản sao local của 2 file CDN; **bản giao thầy giữ nguyên
  link CDN** (giống hệt bóng rổ đang chạy tốt). Chưa kiểm chứng nhận diện tay
  thật qua webcam — đó chính là cổng test hôm nay của thầy.

## Đăng lên web (còn chờ — gh CLI trên máy PHỤ chưa đăng nhập)
Theo đúng mẫu THÀNH PHỐ MỌC RỪNG: tạo repo public `jaz100usd/pickleball-khong-cham`,
đẩy `index.html` lên nhánh chính, bật GitHub Pages → link chơi ngay:
`https://jaz100usd.github.io/pickleball-khong-cham/`
(nhớ kiểm chứng link sau khi đẩy: mở link, bấm "Chơi ngay bằng chuột", xem sân
hiện + giao bóng được).

## Cổng quyết sau khi thầy test tay thật (theo mô tả đã duyệt)
1. Đánh trúng bóng có "đã tay" không (lực vung → tốc độ bóng có khớp cảm giác)?
2. Tỉ lệ nhận diện tay ổn định ~90% trong ánh sáng phòng học?
3. Canh điểm rơi bằng bóng đổ + vòng báo có dễ không?
→ Đạt thì lên spec chính thức + lắp khung nhà; chưa đạt thì chỉnh thông số
vật lý/vợt rồi test lại. Còn 3 quyết định chờ thầy: tên game, số đối thủ lúc
ra mắt (3 hay 5 cấp), có làm chế độ 2 người cùng 1 camera không.
