# PHÂN TÍCH LOGIC BẢO MẬT - SMARTRETAIL HUB

## 1. Hiện tượng (Symptom)
Tài khoản người dùng thông thường (`user` - không sở hữu vai trò `ADMIN`) sau khi đăng nhập thành công vào hệ thống vẫn có thể truy cập toàn quyền vào đường dẫn quản trị nhạy cảm `/admin/orders`.

---

## 2. Nguyên nhân gốc rễ (Root Cause)

Nguyên nhân cốt lõi nằm ở **thứ tự cấu hình** và **thiếu bộ lọc phân quyền dựa trên vai trò (Role-based Authorization)** trong chuỗi `SecurityFilterChain` hiện tại:

```java
.authorizeHttpRequests(authorize -> authorize
    .requestMatchers("/").permitAll()
    .anyRequest().authenticated()
)