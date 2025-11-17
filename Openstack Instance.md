---
title: Openstack Instance

---

### **Hướng Dẫn Hoàn Chỉnh: Triển khai PQC Proxy với OpenSSL 3.5.0 và OQS Provider**
Hướng dẫn này tuân thủ nghiêm ngặt kiến trúc mới: **OpenSSL 3.5.0 (bản gốc) + liboqs + oqs-provider (dưới dạng module)**.
### **Kế Hoạch Tổng Thể**
*   **Phần A: Thiết lập Hạ tầng trên OpenStack.**
*   **Phần B: Cấu hình Backend Server.**
*   **Phần C: Build và Cấu hình PQC Proxy Server.**
*   **Phần D: Kiểm tra từ Máy Local.**
---
### **Phần A: Thiết lập Hạ tầng trên OpenStack**
(Nếu bạn đã hoàn thành phần này và các instance vẫn đang chạy, bạn có thể bỏ qua và chuyển đến **Phần B**)
**Bước A.1: Chuẩn bị Môi trường và Tạo Flavor**
(Thực hiện trên máy host, nơi có OpenStack client)
```bash
source ~/kolla-venv/bin/activate
source /etc/kolla/admin-openrc.sh
Tải và Upload Image (Hệ điều hành cho VM)
echo ">> Tải image Ubuntu 22.04..."
wget https://cloud-images.ubuntu.com/jammy/current/jammy-server-cloudimg-amd64.img -O ubuntu-jammy.img
echo ">> Upload image lên OpenStack..."
openstack image create "Ubuntu-22.04" \
 --file ubuntu-jammy.img \
 --disk-format qcow2 \
 --container-format bare \
 --public
# Sử dụng flavor có tên pqc.build như trong hướng dẫn này
openstack flavor create pqc.build --vcpus 2 --ram 4096 --disk 20 --public
```
**Bước A.2: Tạo Security Groups chuyên biệt (ĐÃ HIỆU CHỈNH - THÊM LUẬT EGRESS)**
```bash
openstack security group create sg-pqc-proxy --description "For PQC Proxy Server"
openstack security group rule create --proto tcp --dst-port 22 --ingress sg-pqc-proxy
openstack security group rule create --proto tcp --dst-port 8443 --ingress sg-pqc-proxy
# THÊM LUẬT EGRESS cho sg-pqc-proxy (Quan trọng để VM có thể tải gói, clone repo, DNS, v.v.)
openstack security group rule create --proto icmp --egress sg-pqc-proxy
openstack security group rule create --proto tcp --egress sg-pqc-proxy
openstack security group rule create --proto udp --egress sg-pqc-proxy
openstack security group create sg-app-backend --description "For Backend App Server"
openstack security group rule create --proto tcp --dst-port 22 --remote-group sg-pqc-proxy --ingress sg-app-backend
openstack security group rule create --proto tcp --dst-port 80 --remote-group sg-pqc-proxy --ingress sg-app-backend
# THÊM LUẬT EGRESS cho sg-app-backend
openstack security group rule create --proto icmp --egress sg-app-backend
openstack security group rule create --proto tcp --egress sg-app-backend
openstack security group rule create --proto udp --egress sg-app-backend
```
**Bước A.3: Tạo Key Pair SSH (ĐÃ HIỆU CHỈNH - THỐNG NHẤT TÊN)**
```bash
# Generate key pair mới với tên file thống nhất (ví dụ: ~/.ssh/id_pqc_key)
ssh-keygen -t ecdsa -b 256 -f ~/.ssh/id_pqc_key -N ""
# Cấp quyền cho key file
chmod 600 ~/.ssh/id_pqc_key
# Upload public key lên OpenStack với tên 'pqc-key'
openstack keypair create pqc-key --public-key ~/.ssh/id_pqc_key.pub
```
**Bước A.4: Tạo 2 Instances và Ghi lại IPs (ĐÃ HIỆU CHỈNH - SỬ DỤNG TÊN ĐÃ THỐNG NHẤT)**
```bash
# Sử dụng flavor 'pqc.build' và image 'Ubuntu-22.04' đã có
openstack server create backend-app-server --flavor pqc.build --image "Ubuntu-22.04" --network private-net --key-name pqc-key --security-group sg-app-backend
openstack server create pqc-proxy-server --flavor pqc.build --image "Ubuntu-22.04" --network private-net --key-name pqc-key --security-group sg-pqc-proxy
sleep 60 # Đợi VM khởi động và nhận IP
# Gán Floating IP cho pqc-proxy-serverx`
PROXY_FLOATING_IP=$(openstack floating ip create public1 -f value -c floating_ip_address)
openstack server add floating ip pqc-proxy-server $PROXY_FLOATING_IP
Login: ubuntu
Password: Pqc@12345
echo "==================== IP INFORMATION (LƯU LẠI CẨN THẬN!) ===================="
echo "==> PQC Proxy Server Floating IP: $PROXY_FLOATING_IP"
# Lấy IP private của backend-app-server (robust hơn)
BACKEND_PRIVATE_IP=$(openstack server show backend-app-server -f json -c addresses | jq -r '.addresses."private-net"[0].addr')
echo "==> Backend Server Private IP:	$BACKEND_PRIVATE_IP"
echo "==========================================================================="
```
---
### **Phần B: Cấu hình Backend Server**
**Bước B.1:** SSH vào Backend (thông qua Proxy)
```bash
# (Trên máy local của bạn)
# Hãy thay $PROXY_FLOATING_IP bằng địa chỉ IP bạn vừa lưu
ssh -A -i ~/.ssh/id_pqc_key ubuntu@$PROXY_FLOATING_IP
172.24.4.185
# (Bên trong pqc-proxy-server, hãy thay $BACKEND_PRIVATE_IP bằng IP bạn đã lưu)
ssh ubuntu@$BACKEND_PRIVATE_IP
```
**Bước B.2:** Cài đặt Web Server
```bash
# (Bên trong backend-app-server)
sudo apt-get update && sudo apt-get install -y nginx
echo "<h1>SUCCESS: PQC Proxy (OpenSSL 3.5.0 + Provider) forwarded request to BACKEND!</h1>" | sudo tee /var/www/html/index.html
exit # Quay lại session của pqc-proxy-server
exit # Quay lại máy local
```
---
### **Phần C (SỬA ĐỔI): Build và Cấu hình PQC Proxy Server**
**Bước C.1: SSH vào `pqc-proxy-server` và Cài đặt Dependencies**
```bash
# (Trên máy local)
ssh -i ~/.ssh/id_pqc_key ubuntu@$PROXY_FLOATING_IP
``````bash
# (Bây giờ bạn đang ở trong pqc-proxy-server)
# Cài đặt các công cụ build cần thiết
-sudo apt-get update && sudo apt-get install -y \
  git build-essential cmake ninja-build gcc g++ \
  zlib1g-dev libffi-dev libssl-dev perl
# Tạo thư mục làm việc mới, sạch sẽ
mkdir -p ~/pqc_build_new && cd ~/pqc_build_new
```
**Bước C.2: Giai đoạn 1 - Build và Cài đặt OpenSSL 3.5.0 Gốc**
```bash
# (Trong pqc-proxy-server, thư mục ~/pqc_build_new)
wget https://www.openssl.org/source/openssl-3.5.0.tar.gz
tar -xvf openssl-3.5.0.tar.gz
cd openssl-3.5.0/
# Configure, Build, và Install OpenSSL 3.5.0 vào /opt/openssl-3.5.0-pqc
./config --prefix=/opt/openssl-3.5.0-pqc --openssldir=/opt/openssl-3.5.0-pqc/ssl shared zlib enable-ktls
make -j$(nproc)
sudo make install_sw
# Cấu hình đường dẫn thư viện động cho hệ thống biết về OpenSSL mới
# Ghi chú: Trên Ubuntu 22.04 64-bit, thư viện thường nằm trong 'lib64'.
echo "/opt/openssl-3.5.0-pqc/lib64" | sudo tee /etc/ld.so.conf.d/openssl-3.5.0-pqc.conf
sudo ldconfig
# Kiểm tra cài đặt OpenSSL 3.5.0
/opt/openssl-3.5.0-pqc/bin/openssl version
# KẾT QUẢ MONG MUỐN: OpenSSL 3.5.0 ...
```
**Bước C.3: Giai đoạn 2 - Build và Cài đặt `liboqs`**
```bash
# (Trong pqc-proxy-server)
cd ~/pqc_build_new
git clone --branch main https://github.com/open-quantum-safe/liboqs.git
cd liboqs
mkdir build && cd build
# Configure, Build, và Install liboqs vào /opt/liboqs-pqc
cmake -GNinja -DCMAKE_INSTALL_PREFIX=/opt/liboqs-pqc -DBUILD_SHARED_LIBS=ON ..
ninja
sudo ninja install
# Cấu hình đường dẫn thư viện động cho liboqs
echo "/opt/liboqs-pqc/lib" | sudo tee /etc/ld.so.conf.d/liboqs-pqc.conf
sudo ldconfig
```
**Bước C.4: Giai đoạn 3 - Build và Cài đặt `oqs-provider`**
```bash
# (Trong pqc-proxy-server)
cd ~/pqc_build_new
git clone --branch main https://github.com/open-quantum-safe/oqs-provider.git
cd oqs-provider
mkdir build && cd build
# Configure, Build, và Install oqs-provider vào thư mục module của OpenSSL 3.5.0
cmake -GNinja \
  	-DOPENSSL_ROOT_DIR=/opt/openssl-3.5.0-pqc \
  	-DLIBOQS_ROOT_DIR=/opt/liboqs-pqc \
  	-DCMAKE_INSTALL_PREFIX=/opt/openssl-3.5.0-pqc ..
ninja
sudo ninja install
```
**Bước C.5: Giai đoạn 4 - Cấu hình `openssl.cnf` để nạp Provider**
```bash
# (Trong pqc-proxy-server)
# Tìm đường dẫn chính xác của provider module
OQS_PROVIDER_PATH=$(sudo find /opt/openssl-3.5.0-pqc -name "oqsprovider.so")
echo "==> OQS Provider Path: $OQS_PROVIDER_PATH"
# Sao lưu file config gốc
sudo cp /opt/openssl-3.5.0-pqc/ssl/openssl.cnf /opt/openssl-3.5.0-pqc/ssl/openssl.cnf.bak
# Tạo file cấu hình mới với các thiết lập PQC
sudo tee /opt/openssl-3.5.0-pqc/ssl/openssl.cnf > /dev/null <<EOF
openssl_conf = openssl_init
[openssl_init]
providers = provider_sect
ssl_conf = ssl_sect
[provider_sect]
default = default_sect
oqsprovider = oqsprovider_sect
[default_sect]
activate = 1
[oqsprovider_sect]
module = $OQS_PROVIDER_PATH
activate = 1
[ssl_sect]
system_default = system_default_ssl_conf
[system_default_ssl_conf]
MinProtocol = TLSv1.3
# Danh sách các nhóm trao đổi khóa ưu tiên, bao gồm KEM gốc của OSSL 3.5 và hybrid từ oqs-provider
Groups = MLKEM768:p384_mlkem768:X25519
EOF
```
**Bước C.6: Giai đoạn 5 - Build Nginx PQC và Cấu hình (ĐÃ SỬA LỖI VÀ TỐI ƯU)**
```bash
# (Trong pqc-proxy-server)
# 1. Lấy lại các địa chỉ IP cần thiết cho cấu hình
# Lấy Floating IP của chính server này từ metadata service của OpenStack
PROXY_FLOATING_IP=$(curl -s http://169.254.169.254/latest/meta-data/public-ipv4)
# Yêu cầu người dùng nhập IP private của backend server đã lưu ở Bước A.4
read -p ">> Vui lòng dán địa chỉ IP private của 'backend-app-server' vào đây: " BACKEND_PRIVATE_IP
echo "==> Sử dụng Floating IP của Proxy: $PROXY_FLOATING_IP"
echo "==> Sử dụng Backend Private IP:	$BACKEND_PRIVATE_IP"	
# 2. Tạo chứng chỉ PQC (chữ ký Dilithium) bằng OpenSSL mới
sudo mkdir -p /etc/ssl/pqc/{private,certs}
sudo /opt/openssl-3.5.0-pqc/bin/openssl req -x509 -new -newkey dilithium3 \
  -keyout /etc/ssl/pqc/private/pqc_proxy.key \
  -out /etc/ssl/pqc/certs/pqc_proxy.crt \
  -nodes -sha256 -days 365 -subj "/CN=$PROXY_FLOATING_IP"
# 3. Build Nginx trỏ đến thư mục mã nguồn OpenSSL 3.5.0
cd ~/pqc_build_new
git clone --branch release-1.24.0 https://github.com/nginx/nginx.git
cd nginx
./auto/configure \
  --prefix=/opt/nginx-pqc \
  --with-http_ssl_module \
  --with-openssl=../openssl-3.5.0
make -j$(nproc)
sudo make install
# 4. Cấu hình Nginx làm Reverse Proxy
sudo tee /opt/nginx-pqc/conf/nginx.conf > /dev/null <<EOF
worker_processes auto; # Tối ưu hóa số lượng worker processes
events {
	worker_connections 1024;
}
http {
	server {
    	listen 8443 ssl;
    	server_name $PROXY_FLOATING_IP; # Hoặc tên miền của bạn nếu có
    	ssl_certificate /etc/ssl/pqc/certs/pqc_proxy.crt;
    	ssl_certificate_key /etc/ssl/pqc/private/pqc_proxy.key;
    	ssl_protocols TLSv1.3;
    	# Ghi chú: Lệnh này ghi đè thiết lập 'Groups' trong openssl.cnf,
    	# buộc server chỉ quảng bá KEM này để dễ dàng kiểm tra.
    	ssl_conf_command Groups MLKEM768; # Chỉ quảng bá MLKEM768 cho mục đích kiểm tra
    	location / {
        	# Proxy đến Backend App Server (thường chạy trên HTTP nội bộ)
        	proxy_pass http://$BACKEND_PRIVATE_IP;
        	proxy_set_header Host \$host;
        	proxy_set_header X-Real-IP \$remote_addr;
        	proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
        	proxy_set_header X-Forwarded-Proto \$scheme; # Truyền protocol gốc (HTTPS)
        	proxy_redirect off; # Quan trọng để không bị redirect sai
        	# Các header khác cần thiết (ví dụ cho WebSockets nếu backend cần)
        	proxy_buffering off; # Tắt buffering để cải thiện phản hồi cho một số ứng dụng
    	}
	}
}
EOF
# 5. Kiểm tra cấu hình và Khởi động Nginx
echo "==> Kiểm tra file cấu hình Nginx..."
sudo /opt/nginx-pqc/sbin/nginx -t
echo "==> Nếu kết quả ở trên là 'syntax is ok' và 'test is successful', Nginx sẽ được khởi động."
sudo /opt/nginx-pqc/sbin/nginx
```
---
### **Phần D: Kiểm tra từ Máy Local**
Bạn cần có môi trường PQC tương tự (OpenSSL 3.5.0 + oqs-provider) đã được build trên **máy local** của mình để thực hiện bước này.
```bash
# (Trên máy local của bạn)

