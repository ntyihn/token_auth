# token_auth
---

## Test với POSTMAN

Sau khi đã cài đặt thư viện (`npm install`) và chạy ứng dụng (`node app.js`), bạn sử dụng POSTMAN để kiểm tra các chức năng sau:

1. **Đăng ký tài khoản**
   - Tạo một request mới với phương thức **POST**.
   - Nhập địa chỉ:
     ```
     http://localhost:3000/api/auth/register
     ```
   - Vào tab **Body**, chọn **raw** và định dạng là **JSON**.
     - Nhập vào:
       ```json
       {
         "username": "admin",
         "password": "12345",
         "email": "abc@gmail.abc"
       }
       ```
   - Nhấn **Send** để gửi request.
   - Nếu thành công, server sẽ trả về thông tin user vừa tạo.

2. **Đăng nhập**
   - Tạo một request mới với phương thức **POST**.
   - Nhập địa chỉ:
     ```
     http://localhost:3000/api/auth/login
     ```
   - Tab **Body**, **raw**, định dạng **JSON**:
       ```json
       {
         "email": "abc@gmail.abc",
         "password": "12345"
       }
       ```
   - Nhấn **Send**.
   - Nếu đăng nhập thành công, server sẽ trả về một JWT token:
     ```json
     {
       "token": "eyJhbGciOiJIUzI1NiIsInR..."
     }
     ```
   - Copy token này để sử dụng ở bước tiếp theo.

3. **Truy cập profile với token**
   - Tạo một request mới với phương thức **GET**.
   - Nhập địa chỉ:
     ```
     http://localhost:3000/api/auth/profile
     ```
   - Vào tab **Headers**, thêm dòng:
     ```
     Authorization: Bearer <token>
     ```
     (Thay `<token>` bằng token nhận được ở bước đăng nhập).
   - Nhấn **Send**. Nếu token hợp lệ, server sẽ trả về thông tin user (ví dụ: username, email).

---

## Ảnh kết quả test

### Kết quả đăng ký user
![register](public/results/register.png)

### Kết quả đăng nhập
![login](public/results/login.png)

### Kết quả truy cập profile bằng token
![profile_with_token](public/results/profile_with_token.png)
