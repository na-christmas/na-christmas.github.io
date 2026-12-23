MERRY CHRISTMAS - PROJECT

Cấu trúc thư mục khi đưa lên Worker:
  index.html   (file trang, có sẵn)
  love.mp3     (nhạc của màn trái tim khi nhập 3000, đã kèm trong zip)
  music.mp3    (file nhạc của bạn, TỰ CHÉP VÀO đây, giữ đúng tên music.mp3)

Luồng: Màn hình khóa (hộp quà 3D bên trái, thẻ khóa bên phải; điện thoại dọc thì hộp quà ở trên,
kéo xuống để thấy thẻ khóa) → đếm ngược → cây ASCII.
Mở hộp quà → album 9 ô → lật hết thì hiện vé cào → cào ra mật khẩu.

Mật khẩu: 0508 (đổi ở dòng: const CODE='0508' trong index.html, và data-code="0508" ở thẻ #gift)
Đổi tên file nhạc: sửa dòng const MUSIC_URL="music.mp3" trong index.html.
Nhạc phát ngay khi mở trang (nếu trình duyệt chặn thì phát ở lần chạm đầu tiên).

Hiệu ứng thư viện: nút "⚙ Hiệu ứng" ở góc phải trên để bật/tắt từng hiệu ứng (có mô tả).
Lựa chọn được nhớ trên máy đang dùng. Chọn xong báo lại để cố định và gỡ bảng này.

Mã đặc biệt (nhập trên bàn phím số ở màn hình khóa):
  0508  mở khóa vào cây thông
  0000  hiện / ẩn nút ⚙ Hiệu ứng (bảng chỉnh tạm, sẽ gỡ khi chốt)
  3000  màn trái tim "I love you" bằng nhiều thứ tiếng (nút "← Quay lại" hoặc phím Esc để thoát)

CẬP NHẬT (bản có lily):
  Ở cây thông, bấm vào hộp quà dưới gốc cây -> mở màn bông lily vẽ bằng chữ ASCII (kéo để xoay).
  Nút trên màn lily: Quay lại (về cây thông) | Đọc thư ở đây | Chạy lại.
  "Đọc thư ở đây" mở bức thư (tiếng Anh, có dòng P.S. với mã 3000); nút "Quay lại" trong thư về màn lily.
  Font nội dung thư: VNF-Comic Sans, đã nhúng sẵn trong index.html (không cần file font riêng).
  Ô gợi ý ở cây thông và màn lily tự tắt sau 30 giây.
  Màn trái tim (nhập 3000 ở bàn phím khóa): vẽ lại theo love_heart.py - viền chạy trước, ruột lấp sau, chữ rơi vào chỗ rồi nhấp nháy. Esc hoặc nút "Quay lại" để thoát.
  Nhập 3000: nhạc nền tạm dừng và love.mp3 phát lặp lại trong màn trái tim; thoát thì nhạc nền chạy tiếp.
  (Nhớ chép cả love.mp3 lên Worker cùng index.html và music.mp3.)
