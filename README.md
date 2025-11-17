# Tích hợp thuật toán hậu lượng tử ML-KEM (Kyber) và ML-DSA (Dilithium) vào giao thức TLS trên nền tảng Cloud OpenStack

## Mục tiêu

Đề tài nhằm tích hợp các thuật toán mật mã hậu lượng tử đã được NIST chuẩn hóa vào giao thức TLS 1.3, bao gồm:

- **ML-KEM (Kyber)**: dùng để **trao đổi khóa phiên**
- **ML-DSA (Dilithium)**: dùng để **xác thực bằng chữ ký số**

Việc tích hợp này giúp hệ thống cloud-native như OpenStack chống lại các tấn công lượng tử trong tương lai, đặc biệt là mô hình "Harvest Now, Decrypt Later".

## Kiến thức và công nghệ sử dụng

- **Thuật toán PQC**: CRYSTALS-Kyber (ML-KEM), CRYSTALS-Dilithium (ML-DSA)
- **OpenSSL 3.5**, **liboqs**, **OQS Provider**
- **Nginx 1.24** cấu hình làm Reverse Proxy
- **OpenStack Yoga** triển khai bằng **Kolla-Ansible**
- **Ubuntu 22.04** làm hệ điều hành cho tất cả các node

## Kiến trúc triển khai

Hệ thống gồm 3 tầng chính:

1. **Client**: Gửi yêu cầu HTTPS, hỗ trợ handshake với thuật toán PQC
2. **PQC Gateway (Nginx)**: 
   - Kết thúc kết nối TLS với ML-KEM + ML-DSA
   - Chuyển tiếp HTTP tới backend
3. **Backend App Server**:
   - Nhận yêu cầu HTTP
   - Xử lý logic ứng dụng

Tất cả các thành phần đều được triển khai dưới dạng máy ảo trong môi trường OpenStack.

## Kết quả đạt được

- Thiết lập thành công **kênh TLS 1.3 kháng lượng tử**
  - Xác thực server bằng **chữ ký ML-DSA**
  - Trao đổi khóa bằng **ML-KEM**
- Giao thức hoạt động trơn tru, **không cần thay đổi backend**
- Đảm bảo **Forward Secrecy và Post-Quantum Security**

## Hạn chế

- Trình duyệt phía người dùng cần hỗ trợ PQC
- Kích thước khóa và chữ ký lớn hơn so với RSA/ECC, ảnh hưởng đến hiệu năng ban đầu

## Hướng phát triển

- Đo đạc hiệu năng toàn hệ thống (độ trễ, CPU, thông lượng…)
- Tự động hóa toàn bộ quá trình triển khai bằng Ansible
- Hiện đại hóa kiến trúc theo mô hình Cloud-Native (sử dụng container, CI/CD...)

## Tác giả

- Phạm Lê Đăng Kha - 23520669
- Phan Cảnh Đăng Huân - 23520552
- Lê Đình Hiếu - 23520479

Giảng viên hướng dẫn: **TS. Nguyễn Ngọc Tự**

Khoa Mạng Máy Tính và Truyền Thông – Trường Đại học Công nghệ Thông tin – ĐHQG-HCM