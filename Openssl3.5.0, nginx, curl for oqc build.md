---
title: 'Openssl3.5.0, nginx, curl for oqc build'

---


# Hướng dẫn Build Hoàn chỉnh: OpenSSL-PQC, Nginx, và curl

Tài liệu này hướng dẫn chi tiết các bước để biên dịch (build) một toolchain hoàn chỉnh hỗ trợ mật mã hậu lượng tử (Post-Quantum Cryptography - PQC), bao gồm:
1.  **OpenSSL 3.x** với các thuật toán từ **liboqs** thông qua **OQS Provider**.
2.  **Nginx** sử dụng phiên bản OpenSSL PQC vừa build.
3.  **curl** sử dụng phiên bản OpenSSL PQC vừa build.

## Điều kiện tiên quyết

*   Một hệ thống chạy Ubuntu 22.04 LTS.
*   Quyền `sudo`.
*   Kết nối Internet để tải các gói và mã nguồn.

## Giai đoạn 1: Cài đặt Dependencies và Chuẩn bị Môi trường

Đây là các công cụ và thư viện cần thiết cho quá trình biên dịch.

```bash
# Cập nhật danh sách gói
sudo apt-get update

# Cài đặt các công具 và thư viện build cần thiết
sudo apt-get install -y \
  git \
  build-essential \
  cmake \
  ninja-build \
  gcc \
  g++ \
  libtool \
  autoconf \
  automake \
  pkg-config \
  zlib1g-dev \
  libffi-dev \
  libssl-dev \
  perl

# Tạo thư mục làm việc
mkdir -p ~/pqc-build-all && cd ~/pqc-build-all
```

## Giai đoạn 2: Build Thư viện và OpenSSL PQC

### Bước 2.1: Build `liboqs`

`liboqs` là thư viện mã nguồn mở cung cấp các triển khai của các thuật toán PQC.

```bash
# Tải mã nguồn liboqs
git clone --branch main https://github.com/open-quantum-safe/liboqs.git
cd liboqs
mkdir build && cd build

# Configure, build, và cài đặt vào /opt/liboqs
cmake -GNinja -DCMAKE_INSTALL_PREFIX=/opt/liboqs -DBUILD_SHARED_LIBS=ON ..
ninja
sudo ninja install

# Quay lại thư mục làm việc chính
cd ../../
```

### Bước 2.2: Build `OpenSSL 3.5.0` (Phiên bản gốc)

Chúng ta cần một phiên bản OpenSSL hiện đại để OQS Provider có thể tích hợp vào.

```bash
# Tải và giải nén mã nguồn OpenSSL
wget https://www.openssl.org/source/openssl-3.5.0.tar.gz
tar -xvf openssl-3.5.0.tar.gz
cd openssl-3.5.0/

# Configure, build, và cài đặt vào /opt/openssl-pqc
# `shared` là để tạo thư viện động
./config --prefix=/opt/openssl-pqc --openssldir=/opt/openssl-pqc/ssl shared zlib

make -j$(nproc)
sudo make install_sw

# Cấu hình đường dẫn thư viện động cho hệ thống
# Ghi chú: Trên Ubuntu 22.04 64-bit, thư viện thường nằm trong 'lib64'.
echo "/opt/openssl-pqc/lib64" | sudo tee /etc/ld.so.conf.d/openssl-pqc.conf
sudo ldconfig

# Kiểm tra cài đặt
/opt/openssl-pqc/bin/openssl version
# Output mong muốn: OpenSSL 3.5.0 ...

# Quay lại thư mục làm việc chính
cd ../
```

### Bước 2.3: Build `oqs-provider`

Đây là "cầu nối" giúp OpenSSL 3.x có thể "gọi" các thuật toán từ `liboqs`.

```bash
# Tải mã nguồn oqs-provider
git clone --branch main https://github.com/open-quantum-safe/oqs-provider.git
cd oqs-provider
mkdir build && cd build

# Configure, chỉ rõ đường dẫn đến OpenSSL PQC và liboqs đã cài đặt
# Nó sẽ tự động cài đặt vào thư mục module của OpenSSL PQC
cmake -GNinja \
  -DOPENSSL_ROOT_DIR=/opt/openssl-pqc \
  -DLIBOQS_ROOT_DIR=/opt/liboqs ..
  
ninja
sudo ninja install

# Quay lại thư mục làm việc chính
cd ../../
```

### Bước 2.4: Cấu hình OpenSSL để tự động nạp Provider

```bash
# Tìm đường dẫn chính xác của provider module
OQS_PROVIDER_PATH=$(sudo find /opt/openssl-pqc -name "oqsprovider.so")

# Sao lưu file config gốc
sudo cp /opt/openssl-pqc/ssl/openssl.cnf /opt/openssl-pqc/ssl/openssl.cnf.bak

# Tạo file cấu hình mới
sudo tee /opt/openssl-pqc/ssl/openssl.cnf > /dev/null <<EOF
openssl_conf = openssl_init

[openssl_init]
providers = provider_sect

[provider_sect]
default = default_sect
oqsprovider = oqsprovider_sect

[default_sect]
activate = 1

[oqsprovider_sect]
module = $OQS_PROVIDER_PATH
activate = 1
EOF
```

**Hoàn tất Giai đoạn 2!** Bạn đã có một phiên bản OpenSSL PQC hoàn chỉnh tại `/opt/openssl-pqc`.

## Giai đoạn 3: Build các Ứng dụng sử dụng OpenSSL PQC

### Bước 3.1: Build `Nginx` với OpenSSL PQC

```bash
cd ~/pqc-build-all

# Tải mã nguồn Nginx (chọn một phiên bản ổn định)
wget https://nginx.org/download/nginx-1.24.0.tar.gz
tar -xvf nginx-1.24.0.tar.gz
cd nginx-1.24.0/

# Configure Nginx, trỏ đến thư mục mã nguồn của OpenSSL 3.5.0
# --with-openssl=../openssl-3.5.0 sẽ tự động xử lý việc liên kết
./configure \
  --prefix=/opt/nginx-pqc \
  --with-http_ssl_module \
  --with-openssl=../openssl-3.5.0

make -j$(nproc)
sudo make install

# Kiểm tra phiên bản OpenSSL mà Nginx đang sử dụng
/opt/nginx-pqc/sbin/nginx -V
# Trong output, bạn phải thấy: "built with OpenSSL 3.5.0 ..."

# Quay lại thư mục làm việc chính
cd ../
```

### Bước 3.2: Build `curl` với OpenSSL PQC

```bash
cd ~/pqc-build-all

# Tải mã nguồn curl
git clone https://github.com/curl/curl.git
cd curl/

# Chạy các script chuẩn bị
./buildconf
./configure \
  --prefix=/opt/curl-pqc \
  --with-openssl=/opt/openssl-pqc \
  --without-gnutls \
  --without-nss

make -j$(nproc)
sudo make install

# Kiểm tra phiên bản và các tính năng của curl
/opt/curl-pqc/bin/curl -V
# Trong output, bạn phải thấy: "SSL/3.5.0" và các thuật toán KEM/SIG của OQS
# Ví dụ: Kems: ...mlkem768... Sigs: ...dilithium3...

# Quay lại thư mục làm việc chính
cd ../
```

## Hoàn tất

Bây giờ bạn đã có một bộ công cụ PQC hoàn chỉnh được cài đặt trong thư mục `/opt`:
*   **OpenSSL PQC:** `/opt/openssl-pqc/bin/openssl`
*   **Nginx PQC:** `/opt/nginx-pqc/sbin/nginx`
*   **curl PQC:** `/opt/curl-pqc/bin/curl`