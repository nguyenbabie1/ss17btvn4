
## Phần 1 - Phân tích logic

### 1. Session-based Authentication

#### Ưu điểm

##### Bảo mật và quản lý phiên tập trung

* Thông tin xác thực được lưu trên server.
* Có thể vô hiệu hóa (logout, khóa tài khoản) ngay lập tức bằng cách xóa session.

##### Triển khai đơn giản

* Dễ áp dụng trong các ứng dụng web truyền thống.
* Nhiều framework hỗ trợ sẵn cơ chế session.

#### Nhược điểm

##### Khả năng mở rộng thấp

* Mỗi người dùng tạo một session lưu trên server hoặc Redis.
* Với hàng triệu người dùng, chi phí lưu trữ và đồng bộ session tăng rất lớn.

##### Khó triển khai trong môi trường phân tán

* Nhiều server cần chia sẻ session store.
* Phải sử dụng Sticky Session hoặc Redis Cluster, làm tăng độ phức tạp vận hành.

##### Không tối ưu cho Mobile và API

* Chủ yếu dựa vào cookie.
* Việc tích hợp giữa web, mobile và các dịch vụ bên thứ ba kém linh hoạt hơn.

---

### 2. JWT (JSON Web Token)

#### Ưu điểm

##### Khả năng mở rộng cao

* JWT là stateless, server không cần lưu trạng thái đăng nhập.
* Bất kỳ server nào cũng có thể xác thực token bằng khóa bí mật hoặc public key.

##### Phù hợp với Microservices

* Token chứa thông tin người dùng và quyền truy cập.
* Các service có thể tự xác thực mà không cần truy vấn session store trung tâm.

##### Hỗ trợ đa nền tảng

* Hoạt động tốt trên Web, Mobile, API Gateway và các ứng dụng bên thứ ba.
* Chỉ cần gửi token trong HTTP Header.

#### Nhược điểm

##### Khó thu hồi token ngay lập tức

* Token vẫn hợp lệ cho tới khi hết hạn.
* Cần thêm blacklist hoặc refresh token để xử lý logout.

##### Kích thước token lớn hơn

* Mỗi request đều gửi JWT.
* Tăng băng thông khi hệ thống có lưu lượng rất lớn.

##### Triển khai phức tạp hơn

* Cần quản lý access token, refresh token, thời gian hết hạn và cơ chế ký số.

---

### 3. Đề xuất giải pháp

Đối với Blockchain Explorer có:

* Hàng triệu người dùng đồng thời.
* Truy cập từ Web và Mobile.
* Kiến trúc Microservices phân tán.
* Yêu cầu hiệu suất và khả năng mở rộng cao.

**JWT là lựa chọn phù hợp hơn Session-based Authentication.**

#### Lý do

* Không cần lưu session trên server ⇒ giảm tải tài nguyên.
* Dễ scale theo chiều ngang (horizontal scaling).
* Hoạt động hiệu quả với API Gateway và Microservices.
* Hỗ trợ tốt cho ứng dụng web, mobile và các dịch vụ phân tán toàn cầu.

#### Giải pháp thực tế nên sử dụng

* Access Token JWT ngắn hạn (15–30 phút).
* Refresh Token lưu an toàn trong Database hoặc Redis.
* HTTPS bắt buộc.
* Ký JWT bằng RS256 hoặc ES256.
* Triển khai cơ chế revoke/blacklist cho các trường hợp bảo mật đặc biệt.

---

