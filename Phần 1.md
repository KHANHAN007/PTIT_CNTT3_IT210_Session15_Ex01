Lỗi 1: Sai toán tử giá

Dùng LessThan ( < )
Nghiệp vụ yêu cầu <=
→ Mất các sản phẩm có giá đúng bằng maxPrice

Ví dụ:
Product A: category = Phone, price = 10tr, stock = 5
Filter: Phone, maxPrice = 10tr
→ Kết quả đúng: có A
→ Code hiện tại: không có A

Lỗi 2: Thiếu điều kiện còn hàng

Không kiểm tra stockQuantity > 0
→ Trả về cả sản phẩm hết hàng

Ví dụ:
Product B: category = Phone, price = 8tr, stock = 0
→ Code hiện tại: có B
→ Đúng: không có B