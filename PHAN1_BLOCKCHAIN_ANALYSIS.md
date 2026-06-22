# Phần 1 – Phân tích Logic: Session-based vs JWT cho Blockchain Explorer

## 1. Bối cảnh yêu cầu

| Yêu cầu nghiệp vụ | Mô tả |
|---|---|
| **Scalability** | Hàng triệu người dùng đồng thời toàn cầu |
| **Cross-platform** | Web, Mobile, API của bên thứ ba |
| **Microservices** | Nhiều dịch vụ phân tán, không có điểm xác thực trung tâm |

---

## 2. Session-based Authentication

### Cơ chế hoạt động

```
[Client] ---(POST /login)---> [Server]
                                 │
                    Tạo Session, lưu vào bộ nhớ/DB
                                 │
           <---(Set-Cookie: JSESSIONID)---
[Client] ---(Request + Cookie)---> [Server]
                                 │
                    Tra cứu Session trong Store
                                 │
           <---(Response nếu hợp lệ)---
```

### Ưu điểm trong ngữ cảnh Blockchain Explorer

| # | Ưu điểm | Lý do |
|---|---|---|
| 1 | **Revoke tức thì** | Có thể vô hiệu hóa session ngay lập tức khi phát hiện bất thường (gian lận, logout bắt buộc) — quan trọng với hệ thống tài chính |
| 2 | **Dễ triển khai ban đầu** | Spring Security tích hợp sẵn, không cần quản lý key pair, phù hợp prototype/MVP |

### Nhược điểm trong ngữ cảnh Blockchain Explorer

| # | Nhược điểm | Tác động thực tế |
|---|---|---|
| 1 | **Không stateless — bottleneck scalability** | Mọi request phải tra cứu Session Store trung tâm. Khi có hàng triệu user đồng thời, store này trở thành điểm thắt cổ chai. Cần giải pháp như Redis Cluster nhưng vẫn tăng độ trễ mạng |
| 2 | **Không phù hợp microservices** | Service A không thể xác thực token do Service B tạo ra mà không chia sẻ Session Store — buộc phải có infrastructure tập trung, phá vỡ nguyên tắc loose coupling |
| 3 | **Khó hỗ trợ mobile/API** | Cookie-based không tự nhiên với REST API và ứng dụng di động native; cần CORS configuration phức tạp |

---

## 3. JWT (JSON Web Token)

### Cơ chế hoạt động

```
[Client] ---(POST /login)---> [Auth Service]
                                    │
                       Ký JWT bằng Secret Key
                                    │
              <---(JWT Token)---
[Client] ---(Authorization: Bearer <JWT>)---> [Service A / Service B / ...]
                                    │
                       Mỗi service tự verify chữ ký
                       KHÔNG cần gọi trung tâm
                                    │
              <---(Response)---
```

### Ưu điểm trong ngữ cảnh Blockchain Explorer

| # | Ưu điểm | Lý do |
|---|---|---|
| 1 | **Stateless — scalability tuyến tính** | Server không lưu trạng thái. Thêm instance mới mà không cần đồng bộ Session Store → scale ngang dễ dàng với Kubernetes, load balancer bất kỳ |
| 2 | **Tự nhiên với microservices & đa nền tảng** | JWT là chuỗi ký tự, hoạt động trên HTTP header → tương thích web, mobile, REST API, gRPC. Mỗi microservice chỉ cần public key để verify |

### Nhược điểm trong ngữ cảnh Blockchain Explorer

| # | Nhược điểm | Tác động thực tế |
|---|---|---|
| 1 | **Không thể revoke trước hạn** | Nếu JWT bị lộ, không có cách nào vô hiệu hóa ngay (trừ khi duy trì blacklist — lại mất tính stateless). Trong hệ thống theo dõi giao dịch, đây là rủi ro bảo mật |
| 2 | **Payload có thể lớn, tăng bandwidth** | JWT mang claims (roles, user info) trong mỗi request. Với hàng triệu request/giây, overhead này cộng dồn |

---

## 4. So sánh trực tiếp theo tiêu chí nghiệp vụ

| Tiêu chí | Session-based | JWT |
|---|---|---|
| **Scalability** | ❌ Phụ thuộc Session Store trung tâm | ✅ Stateless, scale ngang tự do |
| **Cross-platform (web/mobile)** | ⚠️ Khó với mobile/API | ✅ Bearer token hoạt động mọi nơi |
| **Microservices** | ❌ Cần shared Session Store | ✅ Mỗi service tự verify |
| **Revoke ngay lập tức** | ✅ Có thể xóa session | ❌ Phải dùng blacklist |
| **Độ phức tạp triển khai** | ✅ Đơn giản | ⚠️ Cần quản lý key rotation |

---

## 5. Đề xuất giải pháp

### Lựa chọn: **JWT + Token Blacklist cho trường hợp đặc biệt**

**Lý do:**

1. **Scalability là ưu tiên #1**: Hệ thống phục vụ hàng triệu user toàn cầu — Session Store sẽ là điểm thắt cổ chai không thể tránh.
2. **Kiến trúc phân tán**: Blockchain Explorer nhiều khả năng sẽ có các service độc lập (indexer, alert service, API gateway) — JWT phù hợp hơn.
3. **Đa nền tảng**: Mobile app và web đều dùng Bearer token một cách tự nhiên.

**Giải pháp cho điểm yếu revocation:**
- Dùng **Access Token** thời hạn ngắn (15 phút) + **Refresh Token** thời hạn dài hơn.
- Chỉ maintain blacklist cho Refresh Token (ít hơn nhiều so với toàn bộ session) → giảm tải cho storage.
- Khi cần logout khẩn cấp: revoke Refresh Token, Access Token hết hạn tự nhiên sau 15 phút.
