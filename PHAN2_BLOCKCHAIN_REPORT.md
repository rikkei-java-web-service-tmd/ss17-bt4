# Phần 2 – Báo cáo: Chiến lược Xác thực cho Blockchain Explorer

## Bối cảnh

Blockchain Explorer là hệ thống phục vụ hàng triệu người dùng toàn cầu trên nhiều nền tảng (web, mobile) và vận hành trong kiến trúc microservices phân tán. Việc lựa chọn phương thức xác thực phù hợp có tác động trực tiếp đến hiệu suất, khả năng mở rộng và trải nghiệm người dùng của toàn bộ hệ thống.

---

## Phân tích Session-based Authentication

Session-based Authentication là phương thức truyền thống, trong đó server duy trì trạng thái phiên làm việc của người dùng trong bộ nhớ hoặc cơ sở dữ liệu sau mỗi lần đăng nhập. Client nhận một Session ID qua Cookie và gửi kèm trong mỗi request tiếp theo.

**Ưu điểm:**

- **Revoke tức thì và dễ kiểm soát:** Khi cần vô hiệu hóa phiên đăng nhập (ví dụ: phát hiện truy cập bất thường, người dùng đổi mật khẩu), quản trị viên chỉ cần xóa session khỏi store. Đây là lợi thế quan trọng với hệ thống liên quan đến tài chính.
- **Đơn giản trong triển khai ban đầu:** Spring Security tích hợp session management sẵn có, không đòi hỏi cơ sở hạ tầng bổ sung cho giai đoạn phát triển đầu tiên.

**Nhược điểm:**

- **Bottleneck về scalability:** Mỗi request buộc phải tra cứu Session Store trung tâm. Khi lượng người dùng đồng thời tăng lên hàng triệu, Session Store trở thành điểm thắt cổ chai, dù có dùng Redis Cluster vẫn phát sinh độ trễ mạng và chi phí vận hành cao.
- **Không tương thích microservices:** Trong kiến trúc phân tán, các service độc lập không thể xác minh session do service khác tạo ra mà không chia sẻ chung Session Store — vi phạm nguyên tắc loose coupling và làm tăng sự phụ thuộc giữa các thành phần.

---

## Phân tích JWT (JSON Web Token)

JWT là chuẩn mở cho phép truyền tải thông tin xác thực dưới dạng token tự chứa (self-contained), được ký số bằng secret key hoặc cặp khóa RSA/ECDSA. Server không cần lưu trạng thái — mỗi service chỉ cần public key để tự xác minh.

**Ưu điểm:**

- **Stateless — scalability tuyến tính:** Không có Session Store trung tâm, mọi instance server đều xử lý request độc lập. Hệ thống có thể scale ngang tự do với Kubernetes hoặc bất kỳ load balancer nào mà không cần đồng bộ trạng thái.
- **Tích hợp đa nền tảng và microservices tự nhiên:** JWT là chuỗi ký tự chuẩn HTTP header, hoạt động đồng nhất trên web, mobile native và REST API. Mỗi microservice (indexer, alert service, API gateway) có thể tự xác thực mà không cần gọi về trung tâm.

**Nhược điểm:**

- **Không thể revoke trước hạn:** Khi token bị lộ hoặc người dùng cần logout khẩn cấp, không có cơ chế vô hiệu hóa ngay lập tức nếu không duy trì blacklist — điều này làm mất đi tính stateless.
- **Payload tăng kích thước mỗi request:** JWT mang theo claims (thông tin vai trò, user ID) trong mỗi request. Với hàng triệu request mỗi giây trên hệ thống Blockchain Explorer, overhead này cộng dồn thành chi phí băng thông đáng kể.

---

## Đề xuất

**Lựa chọn: JWT kết hợp chiến lược Access Token ngắn hạn + Refresh Token.**

Xét theo ba tiêu chí cốt lõi của hệ thống — scalability, cross-platform và microservices — JWT vượt trội hoàn toàn so với Session-based Authentication. Session Store trung tâm là điểm thắt không thể tránh khi phục vụ hàng triệu người dùng đồng thời, trong khi JWT cho phép scale ngang tự do mà không cần thay đổi kiến trúc.

Để khắc phục điểm yếu về revocation: sử dụng **Access Token** thời hạn ngắn (15 phút) và **Refresh Token** thời hạn dài hơn được lưu trong cơ sở dữ liệu. Khi cần logout hoặc thu hồi quyền truy cập, chỉ cần vô hiệu hóa Refresh Token — Access Token sẽ hết hạn tự nhiên trong thời gian ngắn. Cách tiếp cận này duy trì phần lớn lợi ích stateless của JWT trong khi vẫn đảm bảo kiểm soát bảo mật cần thiết cho một hệ thống ở quy mô lớn.

---

*Báo cáo: Chiến lược Xác thực Blockchain Explorer — Session 15, BT3*
