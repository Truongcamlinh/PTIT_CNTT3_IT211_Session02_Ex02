POST dùng để tạo mới tài nguyên. Mỗi lần gửi POST, server có thể tạo ra một bản ghi mới, nên POST thường không idempotent.

PUT dùng để cập nhật hoặc thay thế tài nguyên tại một URL cụ thể, ví dụ:

PUT /api/customers/1

PUT có tính idempotent, nghĩa là gửi cùng một request nhiều lần thì kết quả cuối cùng vẫn giống nhau.

Trong code cũ, bạn dùng POST cho cả tạo mới và cập nhật:

@PostMapping
public ResponseEntity<Customer> createOrUpdateCustomer(...)

Lỗi nằm ở chỗ nếu client gửi id nhưng server không tìm thấy khách hàng, code lại tự thêm mới:

customers.add(customer);
return new ResponseEntity<>(customer, HttpStatus.CREATED);

Vì vậy khi người dùng bấm cập nhật nhiều lần, gửi sai id, hoặc request bị lặp, hệ thống có thể tạo thêm bản ghi mới thay vì báo lỗi.