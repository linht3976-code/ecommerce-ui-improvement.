# E-commerce UI Improvement

## 1. Giới thiệu
Đây là giao diện minh họa danh sách sản phẩm thương mại điện tử lấy cảm hứng từ Cocoon Vietnam. Khu vực được cải tiến là thẻ sản phẩm, tập trung làm rõ hình ảnh, tên, giá khuyến mãi, mức giảm và thao tác thêm hàng.

## 2. Website tham khảo

- Tên website: Cocoon Vietnam
- URL: https://www.cocoonvietnam.com/
- Khu vực đã khảo sát: Danh sách sản phẩm và thẻ sản phẩm nổi bật.

## 3. Chức năng

- Hiển thị 4 sản phẩm mẫu với hình ảnh, tên, giá gốc, giá khuyến mãi và nhãn giảm giá.
- Mỗi sản phẩm có bộ chọn số lượng `− / +`, số lượng ban đầu là 0 và nút “Thêm vào giỏ hàng”.
- Bộ đếm tổng giỏ hàng cập nhật khi thêm, tăng hoặc giảm số lượng.
- Bố cục thích ứng với máy tính và điện thoại.
- Bộ đếm chỉ lưu trong bộ nhớ của trang; tải lại trang sẽ đặt lại về 0.

## 4. Công nghệ

- HTML5
- CSS3 (tách riêng trong `styles.css`)
- JavaScript thuần để xử lý số lượng và bộ đếm phía trình duyệt; không có backend hoặc cơ sở dữ liệu.

## 5. Cách chạy

Mở file `index.html` bằng trình duyệt. Cần kết nối Internet để tải ảnh sản phẩm từ website Cocoon.

## 6. Cải tiến đã thực hiện

Ban đầu, thẻ sản phẩm cần phân biệt rõ hơn giá gốc, giá khuyến mãi và mức giảm; nút thêm hàng cũng cần dễ nhận biết và bố cục cần phù hợp với điện thoại.

- Tạo thẻ sản phẩm có thứ bậc thông tin rõ ràng, nhãn giảm giá, giá khuyến mãi nổi bật và giá gốc gạch ngang.
- Dùng lưới responsive: 4 cột trên màn hình rộng, 2 cột ở màn hình vừa và 1 cột ở màn hình rất hẹp.
- Dùng `object-fit: contain` để tránh cắt bao bì sản phẩm.
- Giữ nút “Thêm vào giỏ hàng” hiển thị rõ; thêm màu dự phòng cho nút để chữ không bị chìm trên nền.
- Thêm bộ chọn số lượng riêng cho từng sản phẩm; số lượng bắt đầu ở 0, không thể giảm xuống dưới 0.
- Cải thiện khả năng truy cập bằng văn bản thay thế cho ảnh, tên nhóm điều khiển, trạng thái focus và thông báo cập nhật giỏ hàng.

Giá và tỷ lệ giảm trong giao diện là dữ liệu minh họa, không phải thông tin giá bán hiện hành.

## 7. Hỗ trợ từ AI

AI hỗ trợ đề xuất bố cục và màu sắc, tạo cấu trúc HTML/CSS, triển khai tương tác số lượng/giỏ hàng và xử lý một số điểm hiển thị. Tôi đã kiểm tra giao diện trong trình duyệt, góp ý để nút thêm hàng luôn hiện rõ, số lượng bắt đầu từ 0 và bộ chọn không có chữ “Trong giỏ”. Chi tiết được ghi trong [AI_USAGE.md](./AI_USAGE.md).