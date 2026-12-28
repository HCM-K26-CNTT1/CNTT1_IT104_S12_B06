# Nhật ký giữ - sửa - loại bỏ: trang Mũ Xinh Đi Học

Họ tên: Nguyễn Trần Đan Linh
Lớp: HCM-K26-CNTT1

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `.product-grid { display: flex; flex-wrap: wrap; gap: 16px; }` (`css/style.css`, dòng 103–107) | Giữ | Flexbox cho phép các thẻ sản phẩm xuống hàng; khoảng cách 16px được đặt tại hộp cha đúng bản thiết kế. | Đọc quy tắc CSS: có `display: flex`, `flex-wrap: wrap`, `gap: 16px`; script `kiem_tra.py` không báo lỗi thuộc tính. Cần xác nhận số thẻ mỗi hàng bằng DevTools ở 390, 768, 1024 và 1280px. |
| `img { max-width: 100%; height: auto; }` (`css/style.css`, dòng 28–31) | Giữ | Ảnh không vượt hộp chứa và giữ tỷ lệ gốc. | Script `kiem_tra.py` báo Đạt mục ảnh co theo hộp chứa, giữ tỷ lệ ở 390, 768, 1024 và 1280px. |
| `.main-nav { display: none; }` và nút `.menu-button` (`css/style.css`, bản gốc phần đầu trang; `index.html`, bản gốc dòng 15) | Sửa / loại bỏ | Menu bị ẩn trên điện thoại trong khi yêu cầu bốn liên kết luôn hiện. Nút Menu không có JavaScript để mở menu nên không có tác dụng; bỏ nút và cho menu hiển thị mặc định. | Đối chiếu với dòng yêu cầu “menu bốn liên kết xếp dọc luôn hiện”. Sau sửa, `.main-nav` có `display: block`; nút Menu đã được xóa khỏi HTML. Script cuối cùng báo 43/43 mục đạt. |
| `.filter-panel { display: block; }` trong `@media (min-width: 768px)` (`css/style.css`, bản gốc khối 768px) | Sửa | Bộ lọc phải tiếp tục ẩn ở máy tính bảng và chỉ hiện từ 1024px. | Đối chiếu bảng yêu cầu: 768px ghi “khung lọc vẫn ẩn”; quy tắc `display: block` đã được chuyển sang `@media (min-width: 1024px)`. Script không kiểm tra bố cục theo yêu cầu riêng. |
| `.filter-panel { display: block; }` trong `@media (min-width: 1024px)` (`css/style.css`, dòng 185–188) | Giữ / bổ sung | Bảo đảm bộ lọc xuất hiện từ 1024px, đúng yêu cầu máy tính. | Đọc khối `@media (min-width: 1024px)`; quy tắc gốc vẫn là `display: none`, quy tắc 1024px ghi đè thành `display: block`. Cần xác nhận trạng thái thực tế trong Computed ở 1024 và 1280px. |
| `.add-link` (`css/style.css`, dòng 128–138) | Sửa | Padding dọc cũ 4px làm vùng bấm thấp hơn yêu cầu 44px. Tăng padding dọc lên 11px. | Theo CSS, cỡ chữ 0.875rem = 14px; line-height kế thừa 1.6 tương đương 22.4px; chiều cao dự kiến 22.4 + 11 × 2 = 44.4px. Cần xác nhận số đo thực tế bằng DevTools. |
| `.main-nav a` và `.cart-link` (`css/style.css`, dòng 63–82) | Giữ | Padding dọc 10px kết hợp line-height 1.6 tạo chiều cao dự kiến 45.6px, đáp ứng vùng chạm 44px. | Theo CSS: 16px × 1.6 + 10px × 2 = 45.6px. Cần xác nhận kích thước thực tế trong DevTools ở điện thoại và máy tính. |

## Công cụ nào thấy vấn đề nào

| Vấn đề (tệp, dòng) | Script | Trình kiểm W3C | DevTools (Styles, Computed, đo kích thước, chế độ thiết bị) | So với yêu cầu ở từng bề rộng |
|---|---|---|---|---|
| Nút Menu không có `type` và không có chức năng mở menu (HTML bản gốc dòng 15) | Thấy: bản đầu báo thiếu `type` cho button | Chưa kiểm tra trực tuyến | Chưa kiểm tra trực tiếp | Thấy: không phù hợp vì menu phải luôn hiện và không dùng JavaScript |
| Menu bị ẩn trên điện thoại (`.main-nav`, CSS bản gốc) | Không thấy | Chưa kiểm tra trực tuyến | Cần kiểm tra `display` trong Computed | Thấy khi đối chiếu yêu cầu điện thoại 390px |
| Bộ lọc hiện ở 768px (CSS bản gốc, media 768px) | Không thấy | Chưa kiểm tra trực tuyến | Cần kiểm tra `display` trong Computed | Thấy khi đối chiếu yêu cầu máy tính bảng 768px |
| Vùng bấm “Thêm vào giỏ” quá thấp (CSS bản gốc `.add-link`) | Không thấy | Chưa kiểm tra trực tuyến | Cần đo chiều cao bằng DevTools | Thấy khi đối chiếu yêu cầu vùng chạm tối thiểu 44px |
| Ảnh co theo hộp chứa và giữ tỷ lệ (CSS dòng 28–31) | Thấy: mục ảnh co theo hộp chứa đạt ở bốn bề rộng | Chưa kiểm tra trực tuyến | Chưa đo trực tiếp | Có thể đối chiếu ở 390, 768, 1024 và 1280px |
| Nguy cơ cuộn ngang từ 320px đến 1400px | Không thấy | Chưa kiểm tra trực tuyến | Chưa kiểm tra trực tiếp | Phải kéo thử trong chế độ thiết bị từ 320px đến 1400px |

## Việc dùng AI

- Tôi đã hỏi: Giải thích các điểm không khớp giữa mã HTML/CSS do AI tạo và bảng yêu cầu; đề xuất sửa để menu luôn hiện trên điện thoại, bộ lọc chỉ hiện từ 1024px và vùng bấm đạt tối thiểu 44px.
- Đề xuất tôi giữ, và cách tôi kiểm chứng: Giữ menu hiển thị mặc định, chuyển việc hiện bộ lọc sang mốc 1024px và tăng padding dọc của liên kết “Thêm vào giỏ”. Đã kiểm tra lại cấu trúc bằng `python kiem_tra.py`, kết quả 43/43 mục đạt.
- Đề xuất tôi loại, và vì sao: Loại nút Menu vì không có JavaScript nên không thể mở/đóng menu; bản yêu cầu lại bắt buộc bốn liên kết luôn hiển thị trên điện thoại.
- Việc còn phải tự kiểm tra trước khi nộp: Gửi `index.html` lên Nu Html Checker và `css/style.css` lên W3C CSS Validator; mở DevTools kiểm tra 390, 768, 1024, 1280px và kéo từ 320px đến 1400px. Nhật ký không ghi kết quả W3C hoặc số đo DevTools khi chưa trực tiếp thực hiện.
