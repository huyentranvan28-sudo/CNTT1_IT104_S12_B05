# Phiếu kết quả kiểm

Họ tên: ...
Lớp: ...
Trình duyệt và phiên bản (chrome://version hoặc edge://version): ...

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 106/106 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | Đã gửi yêu cầu kiểm; dịch vụ bị Cloudflare chặn ở truy cập bằng dòng lệnh, chưa lấy được kết quả |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | Đã gửi yêu cầu kiểm; dịch vụ bị Cloudflare chặn ở truy cập bằng dòng lệnh, chưa lấy được kết quả |
| 390 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | Xếp dọc, cao khoảng 320,64 px; khung lọc ẩn; 1 thẻ mỗi dòng |
| 768 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | Xếp dọc, cao khoảng 320,64 px; khung lọc ẩn; 2 thẻ mỗi dòng |
| 1024 px: phần đầu trang xếp dọc hay một hàng; khung lọc rộng bao nhiêu; số thẻ mỗi dòng; nút Giỏ hàng cao bao nhiêu | Một hàng, cao khoảng 70,26 px; khung lọc rộng 220 px; 4 thẻ mỗi dòng; nút Giỏ hàng cao 45,59 px |
| 1280 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | Một hàng, cao khoảng 70,26 px; khung lọc hiện, rộng 220 px; 4 thẻ mỗi dòng |
| Kéo bề rộng từ 320 px tới 1400 px: có lúc nào hiện thanh cuộn ngang không | Không, quét từng điểm từ 320 px đến 1400 px không thấy thanh cuộn ngang |
| Ngăn Styles ở 1024 px, chọn một thẻ: dòng `flex-basis` nào đang thắng, nằm trong khối `@media` nào; dòng nào bị gạch | `flex-basis: 20%` đang thắng trong khối `@media (min-width: 1024px)`; `flex-basis: 40%` của khối 768 px bị gạch; cơ sở `100%` trong `flex: 1 1 100%` của quy tắc gốc không còn là khai báo thắng |
