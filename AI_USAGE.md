# AI Usage Log

## 1. Công cụ AI

Tên công cụ: AI assistant using Copilot SDK in VS Code.

## 2. Mục đích sử dụng

- Khảo sát website tham khảo và đề xuất bố cục thẻ sản phẩm.
- Hỗ trợ viết và chỉnh sửa HTML, CSS và JavaScript thuần.
- Kiểm tra tương tác nút, bộ chọn số lượng và hiển thị responsive.
- Soạn tài liệu mô tả dự án và nhật ký sử dụng AI.

## 3. Prompt đã sử dụng

Các prompt chính:

- Đề xuất phương án thiết kế lại thẻ sản phẩm Cocoon, chưa tạo mã nguồn.
- Tạo trang thương mại điện tử HTML5/CSS3 có ít nhất 4 sản phẩm, responsive, không backend.
- Chỉnh giao diện theo phản hồi: giữ nút thêm hàng, số lượng ban đầu bằng 0, có nút tăng/giảm và bỏ nhãn “Trong giỏ”.
- Giải thích vai trò các thành phần HTML/CSS và hoàn thiện tài liệu dự án.

## 4. Kết quả AI đề xuất

AI đã tạo `index.html` và `styles.css` gồm 4 thẻ sản phẩm, ảnh tham khảo từ Cocoon, tên sản phẩm, giá mẫu, giá giảm, bộ chọn số lượng, nút thêm hàng và bộ đếm tổng. JavaScript thuần xử lý các thao tác phía trình duyệt. AI cũng tạo tài liệu dự án trong `README.md`.

## 5. Kiểm tra và điều chỉnh

- Mở trang trong trình duyệt và kiểm tra đủ 4 sản phẩm, nút thêm hàng, số lượng ban đầu bằng 0 và tổng giỏ hàng.
- Thử thêm, tăng và giảm số lượng; kiểm tra bộ đếm cập nhật đúng và không giảm xuống dưới 0.
- Kiểm tra ở độ rộng điện thoại; lưới hiển thị 2 cột và không tràn ngang.
- Khi phát hiện nút thêm hàng khó nhìn trong trang xem trước, điều chỉnh màu nền/viền để nút có tương phản rõ.
- Các đề xuất ban đầu làm số lượng mặc định là 1 hoặc đổi chữ nút thành “Đã thêm” không được giữ lại; giao diện hiện giữ nút “Thêm vào giỏ hàng” và bắt đầu số lượng ở 0 theo yêu cầu.
- Giá và tỷ lệ giảm là dữ liệu mẫu; giỏ hàng không lưu sau khi tải lại vì dự án không có backend.

## 6. Phần tôi hiểu và có thể giải thích

- `<article class="product-card">` gom nội dung của một sản phẩm.
- `<img alt="...">` hiển thị ảnh và cung cấp mô tả thay thế.
- `<del>` biểu thị giá gốc; phần tử giá khuyến mãi và nhãn giảm giá giúp người mua nhận ra ưu đãi.
- Các nút `−` và `+` thay đổi số lượng của sản phẩm; nút giảm bị vô hiệu hóa khi số lượng bằng 0.
- `<button class="add-to-cart">` thêm một sản phẩm vào giỏ và luôn giữ nguyên nhãn thao tác.
- CSS Grid và các media query đổi số cột theo kích thước màn hình.
- JavaScript cập nhật số lượng từng sản phẩm, bộ đếm tổng và thông báo trạng thái.