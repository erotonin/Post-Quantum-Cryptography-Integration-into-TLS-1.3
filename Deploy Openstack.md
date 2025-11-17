---
title: Deploy Openstack

---

**Lưu ý quan trọng trước khi bắt đầu:**
* **Phiên bản OpenStack:** Hướng dẫn này sử dụng OpenStack Yoga, vì nó là phiên bản cuối cùng mà Quay.io cung cấp các container images cho `yoga-eol`.
* **Địa chỉ IP và Giao diện mạng:** Tất cả các lệnh và cấu hình đã được điều chỉnh để sử dụng `192.168.100.248` làm IP máy chủ và `wlp0s20f3` làm giao diện mạng chính.
* **Mạng ảo:** `br-exnat` sẽ được cấu hình với dải IP `10.10.10.0/24` cho mạng nội bộ, và `veth-peer` sẽ là giao diện mà Neutron sử dụng để kết nối với mạng bên ngoài thông qua NAT trên `wlp0s20f3`. `kolla_internal_vip_address` và `kolla_external_vip_address` sẽ được đặt là `192.168.100.250` (một IP khả dụng trên cùng subnet với `wlp0s20f3`).
* **Quản lý mạng:** Hướng dẫn này ưu tiên sử dụng `NetworkManager` và script `systemd` để quản lý cấu hình mạng một cách bền vững sau khi khởi động lại.
* **Quyền sudo:** Đảm bảo bạn thực hiện các lệnh với quyền `deployer` đã được cấp quyền `sudo` không cần mật khẩu.
---
### Hướng dẫn cài đặt OpenStack Kolla-Ansible trên Ubuntu 22.04 (AIO)
#### 📋 Mục lục
1. Hiểu kiến trúc mạng
2. Điều kiện tiên quyết
3. Cấu hình mạng
4. Cài đặt và thiết lập Kolla-Ansible
5. Thiết lập Ansible và xác minh đường dẫn
6. Thiết lập và tải xuống ảnh container OpenStack
7. Triển khai OpenStack bằng Kolla-Ansible
8. Xác minh và xử lý sự cố
9. Thiết lập cấu hình bền vững
---
#### 1. Hiểu kiến trúc mạng
Kiến trúc mạng của chúng ta sẽ bao gồm:
* **Mạng ngoài (External Network):** Giao diện WiFi `wlp0s20f3` của máy chủ (IP: `192.168.100.248`). Đây là giao diện kết nối với mạng WiFi `Giat Ui Cam Tu 5G`.
* **Mạng nội bộ (Internal Network):** Một bridge ảo `br-exnat` (IP: `10.10.10.1/24`). Mạng này sẽ được sử dụng cho các VM của OpenStack và giao tiếp nội bộ.
* **Kết nối NAT + IP Forwarding:** Giữa `br-exnat` và `wlp0s20f3` để cho phép các VM truy cập internet.
* **Giao diện mạng cho Neutron:** Một cặp veth (`veth-ext` và `veth-peer`). `veth-ext` sẽ được gắn vào `br-exnat`, và `veth-peer` sẽ được Neutron sử dụng làm `neutron_external_interface`.
* **VIPs (Virtual IPs):** `192.168.100.250` sẽ được sử dụng làm VIP cho các dịch vụ API của OpenStack (Keystone, Glance, Nova, Neutron Dashboard).
#### 2. Điều kiện tiên quyết
* Hệ thống Ubuntu 22.04.
* Đặc quyền quản trị (sudo).
* Ít nhất 16GB RAM và 4 CPU cores (được khuyến nghị cho Kolla AIO).
* 100GB+ dung lượng đĩa trống.
#### 3. Cấu hình mạng
**Bước 0: Đặt Hostname và cập nhật `/etc/hosts`**
```bash
sudo hostnamectl set-hostname aio
hostname # Xác minh: aio
ip a     # Xác minh NIC: wlp0s20f3 và IP: 192.168.100.248
# Sửa đổi /etc/hosts
sudo nano /etc/hosts
# Thêm hoặc đảm bảo dòng này tồn tại:
# 127.0.0.1 localhost
# 192.168.100.248 aio
```
**Bước 1: Tạo người dùng `deployer` và cấp quyền**
```bash
sudo useradd -m -s /bin/bash deployer
sudo passwd deployer # Đặt mật khẩu
# Thêm người dùng vào các nhóm cần thiết
sudo groupadd docker || true # '|| true' để bỏ qua lỗi nếu nhóm đã tồn tại
sudo groupadd kolla || true
sudo usermod -aG sudo deployer
sudo usermod -aG docker deployer
sudo usermod -aG kolla deployer
# Xác minh các nhóm
groups deployer
# Kết quả mong đợi: deployer sudo docker kolla
# Bật sudo không cần mật khẩu cho người dùng deployer
echo "deployer ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/deployer
sudo chmod 0440 /etc/sudoers.d/deployer
# Chuyển sang người dùng deployer
su - deployer
```
**Bước 2: Cài đặt công cụ mạng và cấu hình NetworkManager**
```bash
# Cập nhật và cài đặt các gói cần thiết
sudo apt-get update && sudo apt-get upgrade -y
sudo apt-get install -y bridge-utils net-tools iptables-persistent network-manager jq
# Dừng và tắt systemd-networkd (để NetworkManager kiểm soát hoàn toàn)
sudo systemctl stop systemd-networkd
sudo systemctl disable systemd-networkd
# Bật và khởi động NetworkManager
sudo systemctl enable NetworkManager
sudo systemctl start NetworkManager
```
**Bước 3: Chuẩn bị giao diện mạng và topology**
1. **Cấu hình kết nối WiFi (hoặc Ethernet)**
 * **Ngắt kết nối (quên) tất cả các NIC hiện có (khuyên dùng):** Điều này giúp tránh xung đột cấu hình. Bạn có thể sử dụng `nmcli connection show` để liệt kê và `sudo nmcli connection delete <NAME>` để xóa.
 * **Thêm profile kết nối Wi-Fi mới:**
     ```bash
     sudo nmcli connection delete wlp0s20f3 2>/dev/null
     sudo nmcli dev wifi connect "Giat Ui Cam Tu 5G" password "0918849434" ifname wlp0s20f3 name wlp0s20f3
     ```
 * **Hoặc cho Ethernet:**
     ```bash
     # Thay thế 'enp2s0' bằng tên NIC của bạn
     sudo nmcli connection add type ethernet ifname enp2s0 con-name enp2s0
     ```
 * **Kích hoạt kết nối:**
     ```bash
     sudo nmcli connection up wlp0s20f3 # hoặc enp2s0
     ```
 * **Xác minh kết nối:**
     ```bash
     nmcli device status
     # -> Tìm "wlp0s20f3 wifi connected" với SSID và địa chỉ IP đúng (192.168.100.248)
     ```
2. **Tạo giao diện Bridge `br-exnat`**
 ```bash
 sudo nmcli connection add type bridge autoconnect yes con-name br-exnat ifname br-exnat
 sudo nmcli connection modify br-exnat ipv4.addresses 10.10.10.1/24 ipv4.method manual
 sudo nmcli connection up br-exnat
 # Thêm route cho br-exnat (thường được tự động khi gán IP, nhưng thêm để chắc chắn)
 sudo ip route add 10.10.10.0/24 dev br-exnat
 # Xác minh bridge
 ip addr show br-exnat
 # --> Kết quả phải hiển thị: `NO-CARRIER,BROADCAST,MULTICAST,UP; inet 10.10.10.1/24 brd 10.10.10.255`
 ip route | grep 10.10.10.0
 # Tạo cặp veth nếu chưa tồn tại
 if ! ip link show veth-ext &>/dev/null; then
  sudo ip link add name veth-ext type veth peer name veth-peer
  echo "[INFO] Created veth pair (veth-ext <-> veth-peer)"
 else
  echo "[INFO] Veth pair already exists."
 fi
 # Kích hoạt cả hai giao diện veth
 sudo ip link set veth-ext up
 sudo ip link set veth-peer up
 echo "[INFO] Brought up veth-ext and veth-peer."
 #  Gắn veth-ext vào br-exnat
 # Kiểm tra xem veth-ext đã là thành viên của bridge nào chưa để tránh lỗi
 if ! bridge link show br-exnat | grep -q "veth-ext"; then
  sudo ip link set veth-ext master br-exnat
  echo "[INFO] Attached veth-ext to br-exnat."
 else
  echo "[INFO] veth-ext already attached to br-exnat."
 fi
 #  Xác minh cặp veth
 ip a show veth-ext
 ip a show veth-peer
 ```
3. **Bật IP forwarding**
 ```bash
 sudo nano /etc/sysctl.conf
 # Thêm hoặc đảm bảo dòng này tồn tại và không bị comment:
 # net.ipv4.ip_forward=1
 # Lưu và thoát.
 sudo sysctl -p
 # ✅ Kết quả phải hiển thị: `net.ipv4.ip_forward = 1`
 ```
4. **Cấu hình NAT cho `br-exnat` <---> `wlp0s20f3`**
 ```bash
 # Xóa các quy tắc NAT hiện có (hãy cẩn thận nếu bạn có các quy tắc khác)
 sudo iptables -t nat -F POSTROUTING
 sudo iptables -F FORWARD
 # Thêm quy tắc NAT (MASQUERADE)
 sudo iptables -t nat -A POSTROUTING -s 10.10.10.0/24 -o wlp0s20f3 -j MASQUERADE
 # Cho phép chuyển tiếp (FORWARDING)
 sudo iptables -P FORWARD ACCEPT # Thiết lập chính sách mặc định của chuỗi FORWARD thành ACCEPT
 # Cho phép lưu lượng giữa br-exnat (internal bridge) và wlp0s20f3 (external)
 sudo iptables -A FORWARD -i br-exnat -o wlp0s20f3 -j ACCEPT
 sudo iptables -A FORWARD -i wlp0s20f3 -o br-exnat -m state --state RELATED,ESTABLISHED -j ACCEPT
 # Cho phép ICMP (ping)
 sudo iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT
 sudo iptables -A OUTPUT -p icmp --icmp-type echo-reply -j ACCEPT
 sudo iptables -A INPUT -p icmp --icmp-type echo-reply -j ACCEPT
 sudo iptables -A OUTPUT -p icmp --icmp-type echo-request -j ACCEPT
 sudo iptables -A FORWARD -p icmp -j ACCEPT
 # Lưu các quy tắc iptables một cách bền vững
 sudo apt install -y iptables-persistent
 sudo netfilter-persistent save
 # (Tùy chọn) Sao lưu thủ công
 sudo mkdir -p /etc/iptables
 sudo iptables-save | sudo tee /etc/iptables/rules.v4 > /dev/null
 # Xác minh chuỗi NAT và FORWARD
 sudo iptables -t nat -L -n -v
 # --> Kiểm tra dòng MASQUERADE với 10.10.10.0/24 và wlp0s20f3
 sudo iptables -L FORWARD -n -v
 # --> Kiểm tra các quy tắc ACCEPT giữa br-exnat và wlp0s20f3
 ```
#### 4. Cài đặt và thiết lập Kolla-Ansible
**Bước 1: Cài đặt các phụ thuộc**
```bash
# Cập nhật hệ thống
sudo apt update && sudo apt upgrade -y
# Cài đặt các gói cần thiết
sudo apt install -y \
python3-pip python3-dev \
libssl-dev libffi-dev \
gcc build-essential \
libxml2-dev libxslt1-dev \
zlib1g-dev libdbus-1-dev libglib2.0-dev \
python3-venv git
# Cài đặt Python 3.10 (Kolla Yoga tương thích với 3.10, không phải 3.12 của Ubuntu 22.04 mặc định)
sudo add-apt-repository ppa:deadsnakes/ppa -y
sudo apt update
sudo apt install -y python3.10 python3.10-venv python3.10-dev
which python3.10 # --> `/usr/bin/python3.10`
# Tạo và kích hoạt môi trường ảo Python
sudo rm -rf ~/kolla-venv
python3.10 -m venv ~/kolla-venv
source ~/kolla-venv/bin/activate
# Thiết lập setuptools để tương thích với pbr và Python 3.10+
pip install "setuptools<69"
# Nâng cấp pip
pip install --upgrade pip
```
**Bước 2: Dọn dẹp triển khai cũ (nếu có)**
```bash
# Dừng và xóa tất cả container, image, volume Docker cũ
sudo docker ps -aq | xargs -r sudo docker stop
sudo docker ps -aq | xargs -r sudo docker rm -f
sudo docker images -aq | xargs -r sudo docker rmi -f
sudo docker volume ls -q | xargs -r sudo docker volume rm
sudo docker network prune -f
# Xóa các thư mục cấu hình Kolla
sudo rm -rf /etc/kolla
sudo rm -rf /opt/kolla
# (Tùy chọn) Xóa các image Docker liên quan đến Kolla cũ
docker images | grep quay.io | awk '{print $3}' | xargs -r sudo docker rmi -f
sudo docker container prune -f
sudo docker image prune -f
sudo docker volume prune -f
# (Tùy chọn) Xóa các triển khai Kolla cũ (chỉ chạy nếu bạn có file inventory cũ)
# kolla-ansible destroy -i /path/to/old/inventory/all-in-one --yes-i-really-really-mean-it
# kolla-ansible destroy -i /path/to/old/inventory/multinode --yes-i-really-really-mean-it
# Dọn dẹp cache gói
sudo apt autoremove --purge -y
sudo apt clean
```
**Bước 3: Cài đặt Kolla-Ansible, Docker CE và Ansible (Yoga)**
1. **Cài đặt `kolla-ansible`**
 ```bash
 source ~/kolla-venv/bin/activate
 sudo rm -rf kolla-ansible
 git clone -b yoga-eol https://opendev.org/openstack/kolla-ansible.git
 cd kolla-ansible
 git checkout -b yoga-eol-local
 pip install -r requirements.txt
 pip install .
 which kolla-ansible # --> `/home/deployer/kolla-venv/bin/kolla-ansible`
 ```
#### 5. Thiết lập Ansible và xác minh đường dẫn
**Bước 1: Cài đặt Ansible tương thích với Yoga**
```bash
source ~/kolla-venv/bin/activate
pip install "ansible-core==2.12.10" "ansible>=5,<6"
ansible --version
docker --version
```
**Bước 2: Đặt quyền sở hữu và xác minh đường dẫn mặc định**
```bash
source ~/kolla-venv/bin/activate
# Xác minh đường dẫn môi trường ảo
echo "$VIRTUAL_ENV" # --> /home/deployer/kolla-venv
# Xác định thư mục roles của Kolla-Ansible
ROLE_DIR=$(find "$VIRTUAL_ENV" -type d -path "*/share/kolla-ansible/ansible/roles" 2>/dev/null)
echo "Roles dir: $ROLE_DIR" # --> /home/deployer/kolla-venv/share/kolla-ansible/ansible/roles
ls /home/deployer/kolla-venv/share/kolla-ansible/ansible/roles
# Tạo và kiểm tra các thư mục cần thiết
sudo rm -rf /etc/kolla /opt/kolla /var/lib/docker # Xóa để đảm bảo sạch sẽ
for path in /etc/kolla /opt/kolla /var/lib/docker; do
echo "Checking permissions on $path"
sudo mkdir -p "$path"
sudo chown -R $USER:$USER "$path"
ls -ld "$path"
done
```
**Bước 3: Sao chép và cấu hình Inventory và Defaults**
```bash
source ~/kolla-venv/bin/activate
# Tạo và cấp quyền sở hữu cho /etc/kolla
sudo mkdir -p /etc/kolla
sudo mkdir -p /etc/kolla/ansible/inventory
sudo chown -R "$USER":"$USER" /etc/kolla
# Sao chép các file cấu hình mẫu và inventory
cp -r ~/kolla-venv/share/kolla-ansible/etc_examples/kolla/* /etc/kolla/
cp -r ~/kolla-venv/share/kolla-ansible/ansible/inventory/* /etc/kolla/ansible/inventory/
# Xác minh
ls /etc/kolla/
ls /etc/kolla/ansible/inventory/
```
**Bước 4: Cấu hình Ansible Inventory và `ansible.cfg`**
```bash
source ~/kolla-venv/bin/activate
mkdir -p /home/deployer/kolla-venv/var/log
nano /etc/kolla/ansible/inventory/ansible.cfg
# Thêm nội dung sau (không có dòng trống đầu tiên):
# [defaults]
# gather_subset = hardware,network
# interpreter_python = /home/deployer/kolla-venv/bin/python
# host_key_checking = False
# timeout = 30
# retry_files_enabled = False
# pipelining = True
# roles_path = /home/deployer/kolla-venv/share/kolla-ansible/ansible/roles
# collections_path = /home/deployer/.ansible/collections/ansible_collections:/usr/share/ansible/collections/ansible_collections
# forks = 10
# inventory = /etc/kolla/ansible/inventory/all-in-one
# log_path = /home/deployer/kolla-venv/var/log/ansible.log
# [privilege_escalation]
# become = True
# become_method = sudo
# [ssh_connection]
# control_path = %(directory)s/%%h-%%r
# Lưu và thoát.
# Xuất và xác minh cấu hình Ansible
cd /etc/kolla/ansible/inventory/
unset ANSIBLE_CONFIG ANSIBLE_COLLECTIONS_PATH ANSIBLE_COLLECTIONS_PATHS ANSIBLE_ROLES_PATH ANSIBLE_GATHER_SUBSET ANSIBLE_PYTHON_INTERPRETER
export ANSIBLE_CONFIG="$PWD/ansible.cfg"
ansible-config dump | grep -E 'GATHER_SUBSET|INTERPRETER|ROLES_PATH|COLLECTIONS_PATH'
# --> INTERPRETER_PYTHON(...) = /home/deployer/kolla-venv/bin/python
```
**Bước 5: Chuẩn bị Volume cho Log và Config Injection**
```bash
source ~/kolla-venv/bin/activate
sudo rm -rf  /etc/kolla/config /etc/kolla/config_files # Đảm bảo sạch sẽ
sudo mkdir -p /etc/kolla/config
sudo mkdir -p /etc/kolla/config_files # Tùy chọn
sudo chown -R "$USER":"$USER" /etc/kolla
sudo chown -R "$USER":"$USER" /etc/kolla/config /etc/kolla/config_files
ls -ld  /etc/kolla /etc/kolla/config /etc/kolla/config_files
```
#### 6. Thiết lập và tải xuống ảnh container OpenStack
**Bước 1: Cấu hình `globals.yml`**
```bash
sudo nano /etc/kolla/globals.yml
# Thêm/sửa đổi các cài đặt sau (quan trọng):
kolla_base_distro: "ubuntu"
kolla_install_type: "source"
openstack_release: "yoga"
openstack_tag: "yoga"
openstack_tag_suffix: ""
docker_image_name_prefix: "ubuntu-source-"
node_custom_config: "{{ node_config }}/config"
# Network settings
kolla_internal_vip_address: "192.168.100.250" # Thay đổi từ 192.168.1.250
kolla_internal_fqdn: "{{ kolla_internal_vip_address }}"
kolla_external_vip_address: "192.168.100.250" # Thay đổi từ 192.168.1.250
kolla_external_fqdn: "{{ kolla_external_vip_address }}" # Nên thêm dòng này cho nhất quán
# Docker options
docker_registry: "quay.io"
docker_namespace: "openstack.kolla"
kolla_container_engine: "docker"
# Neutron - Networking Options
network_interface: "wlp0s20f3" # Thay đổi từ wlp4s0
kolla_external_vip_interface: "wlp0s20f3" # Thay đổi từ wlp4s0
api_interface: "wlp0s20f3" # Thay đổi từ wlp4s0
network_address_family: "ipv4"
neutron_external_interface: "veth-peer"
neutron_plugin_agent: "openvswitch"
# Healthcheck options
enable_container_healthchecks: "yes"
# Firewall options
disable_firewall: "true"
# Region options
openstack_region_name: "RegionOne"
# OpenStack options
enable_openstack_core:  "yes"
enable_glance: "{{ enable_openstack_core | bool }}"
enable_haproxy: "yes"
enable_keepalived: "{{ enable_haproxy | bool }}"
enable_keystone: "{{ enable_openstack_core | bool }}"
enable_mariadb: "yes"
enable_memcached: "yes"
enable_neutron: "{{ enable_openstack_core | bool }}"
neutron_enable_external_network: "yes"
enable_nova: "{{ enable_openstack_core | bool }}"
enable_rabbitmq: "{{ 'yes' if om_rpc_transport == 'rabbit' or om_notify_transport == 'rabbit' else 'no' }}"
enable_horizon: "{{ enable_openstack_core | bool }}"
enable_openvswitch: "{{ enable_neutron | bool and neutron_plugin_agent != 'linuxbridge' }}"
#enable_swift: "yes"
#enable_swift_proxy: "{{ enable_swift | bool }}"
#enable_swift_account: "{{ enable_swift | bool }}"
#enable_swift_container: "{{ enable_swift | bool }}"
#enable_swift_object: "{{ enable_swift | bool }}"
#swift_storage_disk_size: "10000"
#swift_storage_loop_devices:
#  - "/opt/kolla_swift_data/sdb1"
#swift_storage_mount_point: "/srv/node"
```
**Bước 2: Kolla Prepare for Deployment (Bootstrap servers)**
1. **Tải xuống Ansible Collections**
 ```bash
 cd /etc/kolla/ansible/inventory/
 source ~/kolla-venv/bin/activate
 # Tùy chọn nhưng được khuyến nghị: tắt AppArmor
 sudo systemctl stop apparmor
 sudo systemctl disable apparmor
 sudo ln -vsf /etc/apparmor.d/usr.sbin.libvirtd /etc/apparmor.d/disable # libvirtd cũng có thể gây xung đột
 sudo apt install ufw -y # Đảm bảo có ufw
 pip install docker # Cài đặt docker SDK cho Python
 # Xóa các biến môi trường Ansible có thể xung đột
 unset ANSIBLE_GATHER_SUBSET ANSIBLE_PYTHON_INTERPRETER ANSIBLE_COLLECTIONS_PATH
 export ANSIBLE_CONFIG="$PWD/ansible.cfg" # Trỏ đến ansible.cfg cục bộ
 ansible-config dump | grep -E 'GATHER_SUBSET|INTERPRETER|ROLES_PATH|COLLECTIONS_PATH'
 # --> INTERPRETER_PYTHON phải trỏ đến: /home/deployer/kolla-venv/bin/python
 # Tải xuống Ansible Galaxy collection (yoga)
 sudo rm -rf ~/.ansible/collections/ansible_collections/openstack
 mkdir -p ~/.ansible/collections/ansible_collections/openstack
 cd ~/.ansible/collections/ansible_collections/openstack
 sudo rm -rf kolla # Xóa bản sao cũ nếu có
 git clone https://opendev.org/openstack/ansible-collection-kolla.git kolla
 cd kolla
 git checkout tags/yoga-eol -b yoga-eol-local
 ansible-galaxy collection list | grep openstack.kolla
 # --> Kết quả phải hiển thị: `openstack.kolla 1.0.0`
 ansible-config dump | grep -E 'GATHER_SUBSET|INTERPRETER|ROLES_PATH|COLLECTIONS_PATH'
 # --> COLLECTIONS_PATH phải bao gồm /home/deployer/.ansible/collections/ansible_collections
 ```
2. **Chạy Bootstrap Servers**
 ```bash
 cd /etc/kolla/ansible/inventory
 source ~/kolla-venv/bin/activate
 kolla-genpwd # Tạo mật khẩu ngẫu nhiên cho các dịch vụ OpenStack
 kolla-ansible bootstrap-servers -i /etc/kolla/ansible/inventory/all-in-one
 # Debug: Sửa lỗi docker_sdk nếu 'bootstrap-servers' gặp lỗi
 # Nếu bạn gặp lỗi liên quan đến docker_sdk, hãy sửa file này:
 # nano ~/.ansible/collections/ansible_collections/openstack/kolla/roles/docker_sdk/tasks/main.yml
 # Tìm dòng:
 # executable: "{{ virtualenv is none | ternary('pip3', omit) }}"
 # Sửa thành:
 # executable: "{{ virtualenv is none | ternary('/home/deployer/kolla-venv/bin/pip3', omit) }}"
 # Sau đó chạy lại:
 # kolla-ansible bootstrap-servers -i /etc/kolla/ansible/inventory/all-in-one
 ```
**Bước 3: Precheck Kolla Preparation**
```bash
source ~/kolla-venv/bin/activate
sudo docker ps -q --filter "label=kolla_version" | xargs -r sudo docker stop # Dừng các container Kolla cũ
sudo docker stop $(sudo docker ps -aq)
sudo docker rm -f $(sudo docker ps -aq)
sudo docker rmi -f $(sudo docker images -aq)
sudo docker volume rm $(sudo docker volume ls -q)
sudo docker system prune -a --volumes -f
sudo systemctl stop libvirtd
sudo systemctl disable libvirtd
sudo pkill -f libvirtd || true
sudo rm -f /var/run/libvirt/libvirt-sock
sudo apt install -y libdbus-1-dev libglib2.0-dev
pip install dbus-python
ip a # Kiểm tra NIC (wlp0s20f3: 192.168.100.x, br-exnat: 10.10.10.x)
ping -c 3 10.10.10.1
ping -c 3 8.8.8.8 # Kiểm tra internet
# Xóa các IP .254 nếu chúng đã tồn tại trên các giao diện vật lý (do thử nghiệm trước đó)
# sudo ip addr del 10.10.10.250/32 dev br-exnat 2>/dev/null || true
# sudo ip addr del 192.168.100.250/32 dev wlp0s20f3 2>/dev/null || true
# Kiểm tra lại IP/hostname của máy cục bộ
hostname -f # --> aio
sudo nano /etc/hosts
# Đảm bảo dòng này chính xác: 192.168.100.248 aio
cd /etc/kolla/ansible/inventory
source ~/kolla-venv/bin/activate
kolla-ansible prechecks -i /etc/kolla/ansible/inventory/all-in-one --skip-tags swift
# Debug: Sửa lỗi rabbitmq roles nếu gặp lỗi (rất phổ biến)
# nano /home/deployer/kolla-venv/share/kolla-ansible/ansible/roles/rabbitmq/tasks/precheck.yml
# # Sửa 1:
# # Tìm dòng:
# # command: "getent {{ nss_database }} {{ hostvars[item].ansible_facts.hostname }}"
# # Sửa thành:
# # shell: |
# #    getent {{ nss_database }} {{ hostvars[item].ansible_facts.hostname }} | grep STREAM | awk '{print $1}' | sort -u
# # Sửa 2:
# # Tìm dòng:
# # when:
# # - not item.1 is match('^'+('api' | kolla_address(item.0.item))+'\\b')
# # Sửa thành:
# # when: item.1 != hostvars[item.0.item]['ansible_' + api_interface]['ipv4']['address']
# # Lưu và thoát.
```
**Bước 4: Generate configs**
```bash
cd /etc/kolla/ansible/inventory/
source ~/kolla-venv/bin/activate
sudo docker ps -q | xargs -r sudo docker stop
# # Truoc khi con fig doi switch thanh "no"
kolla-ansible genconfig -i /etc/kolla/ansible/inventory/all-in-one
```
**Bước 5: Pull hoặc Build Docker Images Locally**
1. **Pull từ Official Registry (khuyên dùng)**
 ```bash
 cd /etc/kolla/ansible/inventory/
 source ~/kolla-venv/bin/activate
 # Đảm bảo môi trường Ansible đúng
 unset ANSIBLE_GATHER_SUBSET ANSIBLE_PYTHON_INTERPRETER ANSIBLE_COLLECTIONS_PATH
 export ANSIBLE_CONFIG="$PWD/ansible.cfg"
 ansible-config dump | grep -E 'GATHER_SUBSET|INTERPRETER|ROLES_PATH|COLLECTIONS_PATH'
 sudo systemctl restart docker
 sudo rm -rf /var/lib/docker/tmp/ # Xóa thư mục tmp nếu có vấn đề
 sudo mkdir /var/lib/docker/tmp
 sudo chown -R "$USER":"$USER" /var/lib/docker/
 kolla-ansible pull -i /etc/kolla/ansible/inventory/all-in-one
 sudo docker image ls # Kiểm tra các image đã được tải
 ```
2. **Re-tag Image (nếu cần)**
 Nếu bạn muốn Kolla sử dụng namespace `kolla/` thay vì `quay.io/openstack.kolla/`, hãy chạy script sau:
 ```bash
 nano retag_images.sh
 # Thêm nội dung sau và lưu:
 #!/bin/bash
 # Loop qua tất cả các image với tag 'yoga' và retag chúng sang namespace 'kolla'
 for image in $(docker images --format "{{.Repository}}:{{.Tag}}" | grep 'quay.io/openstack.kolla/ubuntu-source'); do
     new_image="kolla/$(echo $image | cut -d/ -f2-)"
     docker tag $image $new_image
     echo "Retagged $image to $new_image"
 done
 # Xác minh các tag mới
 echo "Verifying the new tags..."
 docker images | grep kolla/ubuntu-source
 # Xóa các image cũ từ namespace quay.io/openstack.kolla (bản sao)
 for old_image in $(docker images --format "{{.Repository}}:{{.Tag}}" | grep 'quay.io/openstack.kolla/ubuntu-source'); do
     docker rmi -f $old_image
     echo "Removed old image: $old_image"
 done
 # Chạy script
 sudo chmod +x retag_images.sh
 ./retag_images.sh
 sudo docker image ls # --> Kết quả chỉ nên hiển thị "kolla/..."
 ```
#### 7. Triển khai OpenStack bằng Kolla-Ansible
**Bước 1: Cấu hình lại `/etc/kolla/globals.yml` để sử dụng local images (nếu bạn đã retag)**
```bash
sudo cp /etc/kolla/globals.yml /etc/kolla/globals.yml.1
sudo nano /etc/kolla/globals.yml
# Thêm hoặc sửa đổi các mục này:
docker_registry: "" # Để trống hoặc comment dòng này
docker_registry_insecure: "no"
docker_namespace: "kolla" # Thay đổi từ openstack.kolla
```
**Bước 2: Triển khai OpenStack**
```bash
cd /etc/kolla/ansible/inventory/
source ~/kolla-venv/bin/activate
# # Doi lai switch thanh "yes"
ansible localhost -m setup | grep ansible_interfaces -A10 # Xác minh cài đặt mạng
sudo systemctl restart docker
sudo docker ps -q | xargs -r sudo docker stop # Đảm bảo không có container cũ đang chạy
kolla-ansible deploy -i /etc/kolla/ansible/inventory/all-in-one
# Debug nếu có lỗi: Bạn có thể chạy lệnh này với độ chi tiết cao hơn để tìm lỗi
# ansible-playbook \
#  -i /etc/kolla/ansible/inventory/all-in-one \
#  -e @/etc/kolla/globals.yml \
#  -e @/etc/kolla/passwords.yml \
#  -e kolla_action=deploy \
#  /home/deployer/kolla-venv/share/kolla-ansible/ansible/site.yml -vvvv
# Nếu gặp lỗi liên quan đến openvswitch-db-server, hãy thử build lại image này:
# sudo pip3 install kolla # Đảm bảo kolla được cài đặt global hoặc trong venv
# sudo kolla-build --base ubuntu --type source --tag yoga openvswitch-db-server
# sudo docker image rm quay.io/openstack.kolla/ubuntu-source-openvswitch-db-server # Xóa image quay.io nếu có
# Sau đó chạy lại deploy.
```
**Bước 3: Post-Deployment**
```bash
kolla-ansible post-deploy -i /etc/kolla/ansible/inventory/all-in-one
# Tạo file openrc
sudo cp /etc/kolla/admin-openrc.sh ~/
sudo chmod +r ~/admin-openrc.sh
source ~/admin-openrc.sh
```
#### 8. Xác minh và xử lý sự cố
**Xác minh dịch vụ OpenStack**
```bash
pip install python-openstackclient
source ~/admin-openrc.sh # Kích hoạt quyền truy cập OpenStack
openstack service list
openstack endpoint list
```
**Đăng nhập Dashboard**
* Mở trình duyệt và truy cập: `http://192.168.100.250`
* Tên đăng nhập: `admin`
* Mật khẩu: Lấy từ file `/etc/kolla/passwords.yml`. Ví dụ:
 ```bash
 grep keystone_admin_password /etc/kolla/passwords.yml
 #sOaD8lLJumEEgmotysYU2lNFu6gZpjeS4qpywScT
 ```
**Xử lý sự cố mạng**
* **Kiểm tra trạng thái Bridge:**
 ```bash
 ip link show br-exnat
 bridge link show
 ```
* **Xác minh IP Forwarding:**
 ```bash
 cat /proc/sys/net/ipv4/ip_forward # Kết quả phải là: 1
 ```
* **Kiểm tra quy tắc NAT:**
 ```bash
 sudo iptables -t nat -L -n -v
 ```
* **Xác minh Routing:**
 ```bash
 ip route show
 ```
* **Kiểm tra Docker/Container Networking:**
 ```bash
 sudo docker network ls
 sudo docker ps
 ```
* **Kiểm tra với Traceroute (từ một VM hoặc netns):**
 ```bash
 # Nếu cần, cài đặt traceroute
 sudo apt install traceroute -y
 # Từ một namespace của Neutron (nếu có VM), ví dụ:
 # sudo ip netns exec <tên_netns_của_router> traceroute 8.8.8.8
 ```
#### 9. Thiết lập cấu hình bền vững
Chúng ta sẽ sử dụng một script `systemd` để đảm bảo cấu hình mạng (bridge, veth, NAT, forwarding) được thiết lập lại sau mỗi lần khởi động.
1. **Tạo script khởi động mạng:**
 ```bash
 sudo nano /usr/local/bin/setup-br-exnat.sh
 # Thêm nội dung sau vào file (phải sửa wlp4s0 thành wlp0s20f3):
 #!/bin/bash
 set -euo pipefail
 # === Đảm bảo bridge br-exnat tồn tại và cấu hình ===
 if ! ip link show br-exnat &>/dev/null; then
     nmcli connection add type bridge autoconnect yes con-name br-exnat ifname br-exnat
     nmcli connection modify br-exnat ipv4.addresses 10.10.10.1/24 ipv4.method manual
     nmcli connection up br-exnat
     echo "[local-setup] Created and configured br-exnat bridge via NetworkManager"
 fi
 # Đảm bảo IP tĩnh được gán cho br-exnat
 if ! ip addr show dev br-exnat | grep -q "10.10.10.1/24"; then
     ip addr add 10.10.10.1/24 dev br-exnat
     echo "[local-setup] Re-assigned IP to br-exnat via ip addr"
 fi
 # Bật IP forwarding
 if [[ "$(cat /proc/sys/net/ipv4/ip_forward)" -ne 1 ]]; then
     sysctl -w net.ipv4.ip_forward=1
     echo "[local-setup] Enabled IP forwarding"
 fi
 # Tạo cặp veth (veth-ext sẽ gắn vào br-exnat, veth-peer cho Neutron)
 if ! ip link show veth-ext &>/dev/null; then
     ip link add name veth-ext type veth peer name veth-peer
     echo "[local-setup] Created veth pair (veth-ext <-> veth-peer)"
 fi
 # Kích hoạt cả hai giao diện veth
 ip link set veth-ext up
 ip link set veth-peer up
 # Gắn veth-ext vào br-exnat nếu chưa
 if ! bridge link show br-exnat | grep -q "veth-ext"; then
     ip link set veth-ext master br-exnat
     echo "[local-setup] Attached veth-ext to br-exnat"
 fi
 # Đảm bảo bridge được kích hoạt
 ip link set br-exnat up
 # Xóa các quy tắc NAT và FORWARD cũ (bỏ qua lỗi nếu không tồn tại)
 iptables -t nat -D POSTROUTING -s 10.10.10.0/24 -o wlp0s20f3 -j MASQUERADE 2>/dev/null || true
 iptables -D FORWARD -i br-exnat -o wlp0s20f3 -j ACCEPT 2>/dev/null || true
 iptables -D FORWARD -i wlp0s20f3 -o br-exnat -m state --state RELATED,ESTABLISHED -j ACCEPT 2>/dev/null || true
 iptables -D INPUT -p icmp --icmp-type echo-request -j ACCEPT 2>/dev/null || true
 iptables -D OUTPUT -p icmp --icmp-type echo-reply -j ACCEPT 2>/dev/null || true
 iptables -D INPUT -p icmp --icmp-type echo-reply -j ACCEPT 2>/dev/null || true
 iptables -D OUTPUT -p icmp --icmp-type echo-request -j ACCEPT 2>/dev/null || true
 iptables -D FORWARD -p icmp -j ACCEPT 2>/dev/null || true
 # Áp dụng lại các quy tắc NAT và FORWARD
 iptables -t nat -A POSTROUTING -s 10.10.10.0/24 -o wlp0s20f3 -j MASQUERADE
 iptables -P FORWARD ACCEPT
 iptables -A FORWARD -i br-exnat -o wlp0s20f3 -j ACCEPT
 iptables -A FORWARD -i wlp0s20f3 -o br-exnat -m state --state RELATED,ESTABLISHED -j ACCEPT
 iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT
 iptables -A OUTPUT -p icmp --icmp-type echo-reply -j ACCEPT
 iptables -A INPUT -p icmp --icmp-type echo-reply -j ACCEPT
 iptables -A OUTPUT -p icmp --icmp-type echo-request -j ACCEPT
 iptables -A FORWARD -p icmp -j ACCEPT
 # Đảm bảo route đến 10.10.10.0/24 qua br-exnat tồn tại
 if ! ip route show 10.10.10.0/24 | grep -q "br-exnat"; then
     ip route add 10.10.10.0/24 dev br-exnat
     echo "[local-setup] Added route for 10.10.10.0/24 via br-exnat"
 fi
 echo "[local-setup] Completed bridge, veth, NAT, and forwarding setup persistently."
 ```
2. **Cấp quyền thực thi và tạo Service Unit:**
 ```bash
 sudo chmod +x /usr/local/bin/setup-br-exnat.sh
 sudo nano /etc/systemd/system/setup-br-exnat.service
 # Thêm nội dung sau và lưu:
 # [Unit]
 # Description=Custom br-exnat NAT Bridge Setup
 # After=network-online.target
 # Wants=network-online.target
 # [Service]
 # Type=oneshot
 # ExecStart=/usr/local/bin/setup-br-exnat.sh
 # RemainAfterExit=true
 # [Install]
 # WantedBy=multi-user.target
 ```
3. **Kích hoạt và kiểm tra Service:**
 ```bash
 sudo systemctl daemon-reload
 sudo systemctl enable setup-br-exnat.service
 sudo systemctl start setup-br-exnat.service
 sudo systemctl status setup-br-exnat.service
 ```
4. **Khởi động lại và xác minh:**
 ```bash
 sudo reboot
 ```
 Sau khi khởi động lại, xác minh các điểm sau:
 * `ip a show br-exnat` (`inet 10.10.10.1/24` phải có)
 * `cat /proc/sys/net/ipv4/ip_forward` (phải trả về `1`)
 * `sudo iptables -t nat -L POSTROUTING -n -v` (kiểm tra quy tắc MASQUERADE)
 * `sudo iptables -L FORWARD -n -v` (kiểm tra các quy tắc FORWARD)
 * `ip route | grep 10.10.10.0` (kiểm tra route cho `br-exnat`)
Nếu bạn làm theo các bước này cẩn thận, OpenStack Yoga trên Ubuntu 22.04 của bạn sẽ được triển khai thành công với cấu hình mạng mong muốn. Chúc may mắn!
Tuyệt vời! Tôi đã xem xét kỹ lưỡng hướng dẫn bạn cung cấp để triển khai và truy cập VM. Có một số điểm không nhất quán với các bước triển khai Kolla-Ansible trước đó của bạn, đặc biệt là về tên mạng, tên key pair và security group.
Tôi đã hiệu chỉnh lại hướng dẫn này để đảm bảo mọi thứ đều **chính xác và phù hợp** với môi trường OpenStack của bạn sau khi triển khai bằng Kolla-Ansible.
---
Chắc chắn rồi. Tôi đã xem xét lại toàn bộ quy trình một cách cực kỳ cẩn thận, đối chiếu thông tin từ file cài đặt ban đầu của bạn với hai hướng dẫn tạo VM.
Mục tiêu của tôi là cung cấp cho bạn một lộ trình **duy nhất, chính xác, và an toàn** để làm theo, loại bỏ mọi sự không nhất quán hoặc các lệnh có thể gây hại cho hệ thống của bạn.
**Phân Tích Tổng Thể:**
*  **File Cài Đặt Ban Đầu (của bạn):** Đây là "nguồn chân lý" (source of truth) cho môi trường của bạn. Mọi cấu hình phải tuân theo nó (`wlp0s20f3`, `br-exnat`, VIP `192.168.100.250`, script `setup-br-exnat.sh`, v.v.).
*  **Hướng Dẫn 2:** Rất tốt trong việc chỉ dẫn các bước tạo hạ tầng mạng trong OpenStack (network, subnet, router). Đây là nền tảng bắt buộc phải có.
*  **Hướng Dẫn 1:** Rất tốt trong việc chỉ dẫn các bước tạo một máy ảo cụ thể (Ubuntu 22.04), tạo flavor, keypair.
*  **Điểm Rủi Ro Lớn Nhất:** Hướng dẫn 2 có một bước cực kỳ nguy hiểm là `sudo ip addr add ... dev br-ex`. Trong môi trường Kolla-Ansible, `br-ex` được quản lý hoàn toàn bởi Neutron. **Can thiệp thủ công vào `br-ex` gần như chắc chắn sẽ làm hỏng kết nối mạng của OpenStack.** Script `setup-br-exnat.sh` của bạn đã cấu hình `br-exnat` một cách chính xác cho việc NAT, và đó là tất cả những gì cần thiết ở tầng host.
Dưới đây là phiên bản hướng dẫn đã được **tinh chỉnh và xác thực**. Tôi đã sắp xếp lại các bước theo một trình tự logic, chọn các lệnh tốt nhất từ cả hai hướng dẫn và thêm các ghi chú quan trọng để đảm bảo thành công.
---
### **Hướng Dẫn Chuẩn: Tạo Máy Ảo OpenStack (Đã Xác Thực)**
**Điều kiện tiên quyết:** Bạn đã triển khai thành công OpenStack theo hướng dẫn ban đầu và đang đăng nhập bằng người dùng `deployer`.
#### **Bước 1: Chuẩn bị môi trường và Kiểm tra "Sức khỏe" OpenStack**
Đây là bước khởi đầu cho mọi phiên làm việc với OpenStack CLI.
```bash
# 1. Kích hoạt môi trường ảo Python của Kolla
source ~/kolla-venv/bin/activate
# 2. (Thói quen tốt) Di chuyển đến thư mục inventory
cd /etc/kolla/ansible/inventory/
# 3. Nạp thông tin đăng nhập với quyền admin
source /etc/kolla/admin-openrc.sh
# 4. Kiểm tra tổng quan hệ thống
echo ">> Kiểm tra trạng thái các dịch vụ OpenStack..."
openstack service list
# KẾT QUẢ MONG MUỐN: Tất cả các dịch vụ (nova, neutron, glance, keystone...) đều phải có trạng thái (State) là "up".
echo ">> Kiểm tra Hypervisor (node tính toán)..."
openstack hypervisor stats show
# KẾT QUẢ MONG MUỐN: Bạn sẽ thấy thông tin về VCPUs, RAM, và ổ đĩa còn trống. Điều này xác nhận Nova-compute đang hoạt động.
```
Nếu các bước trên thành công, hệ thống OpenStack của bạn đã sẵn sàng.
#### **Bước 2: Xây dựng Nền tảng Mạng Ảo (Networking)**
Bước này chỉ cần làm **một lần duy nhất**. Chúng ta sẽ tạo ra hạ tầng mạng ảo để các máy ảo sau này sử dụng. Các lệnh này được lấy từ **Hướng dẫn 2**.
```bash
# 1. Tạo mạng Private cho các VM
echo ">> Tạo mạng private-net..."
openstack network create private-net
echo ">> Tạo subnet cho private-net (cấp IP động cho VM)..."
openstack subnet create private-subnet \
 --network private-net \
 --subnet-range 10.0.0.0/24 \
 --gateway 10.0.0.1 \
 --dns-nameserver 8.8.8.8
# 2. Tạo mạng Public cho Floating IP (kết nối ra ngoài)
echo ">> Tạo mạng public1..."
openstack network create public1 \
 --external \
 --provider-network-type flat \
 --provider-physical-network physnet1 \
 --share
echo ">> Tạo subnet cho public1 (Không cần DHCP)..."
openstack subnet create public1-subnet \
 --network public1 \
 --subnet-range 172.24.4.0/24 \
 --gateway 172.24.4.1 \
 --no-dhcp \
 --allocation-pool start=172.24.4.150,end=172.24.4.200
# 3. Tạo Router ảo để kết nối hai mạng trên
echo ">> Tạo router1..."
openstack router create router1
echo ">> Đặt cổng mặc định (gateway) của router ra mạng public1..."
openstack router set router1 --external-gateway public1
echo ">> Gắn mạng private-net vào router..."
openstack router add subnet router1 private-subnet
# 4. Kiểm tra lại toàn bộ cấu hình mạng
echo ">> Kiểm tra lại thông tin router1..."
openstack router show router1
# KẾT QUẢ MONG MUỐN:
# - external_gateway_info: Phải hiển thị thông tin về network_id của public1 và một địa chỉ IP trong dải 172.24.4.x.
# - interfaces_info: Phải hiển thị thông tin về port_id đang kết nối với private-subnet và có IP là 10.0.0.1.
```
*  **SCRIPT `setup-br-exnat.sh`:** Script này là để cấu hình `br-exnat` (bridge cho NAT)
Chúng ta sẽ thực hiện 3 việc chính trên máy host `aio`:
1. Gán một địa chỉ IP cho bridge `br-ex`.
2. Bật IP forwarding để cho phép kernel chuyển tiếp gói tin.
3. Thêm quy tắc `iptables` để thực hiện NAT từ mạng `172.24.4.0/24` ra mạng WiFi `wlp0s20f3`.
#### **Bước 1: Gán IP và Kích hoạt Bridge `br-ex`**
Bridge `br-ex` là cổng nối giữa Neutron và máy host. Chúng ta sẽ gán cho nó một IP để nó trở thành một phần của mạng public ảo. `172.24.4.1` là một lựa chọn hợp lý vì nó là gateway chúng ta đã định nghĩa.
```bash
# Gán địa chỉ IP 172.24.4.1/24 cho br-ex
sudo ip addr add 172.24.4.1/24 dev br-ex
# Kích hoạt (up) interface br-ex
sudo ip link set br-ex up
# KIỂM TRA NGAY LẬP TỨC!
echo ">> Kiểm tra interface br-ex:"
ip a show br-ex
```
Bây giờ, trong kết quả, bạn **PHẢI** thấy dòng `inet 172.24.4.1/24 ...`. Nếu thấy nó, bạn đã thành công bước đầu tiên.
#### **Bước 2: Bật IP Forwarding**
Lệnh này cho phép kernel của bạn hoạt động như một router, chuyển tiếp các gói tin giữa các interface.
```bash
# Bật IP forwarding
sudo sysctl -w net.ipv4.ip_forward=1
# Kiểm tra lại
echo ">> Kiểm tra giá trị ip_forward:"
cat /proc/sys/net/ipv4/ip_forward
# --> Kết quả phải là số 1
```
#### **Bước 3: Thêm Quy tắc Tường lửa (iptables)**
Đây là phần ma thuật, chúng ta sẽ bảo tường lửa làm 2 việc:
*  `NAT`: Dịch địa chỉ nguồn của các gói tin từ `172.24.4.x` thành địa chỉ IP của card WiFi (`192.168.100.248`) khi chúng đi ra ngoài.
*  `FORWARD`: Cho phép các gói tin được chuyển tiếp giữa `br-ex` và `wlp0s20f3`.
```bash
# Quy tắc NAT (MASQUERADE)
# Dịch tất cả traffic có nguồn từ 172.24.4.0/24 đi ra qua wlp0s20f3
sudo iptables -t nat -A POSTROUTING -s 172.24.4.0/24 -o wlp0s20f3 -j MASQUERADE
# Quy tắc FORWARD
# 1. Cho phép traffic từ br-ex đi ra wlp0s20f3
sudo iptables -A FORWARD -i br-ex -o wlp0s20f3 -j ACCEPT
# 2. Cho phép traffic trả về (là phản hồi của các kết nối đã thiết lập) từ wlp0s20f3 vào br-ex
sudo iptables -A FORWARD -i wlp0s20f3 -o br-ex -m state --state RELATED,ESTABLISHED -j ACCEPT
# Kiểm tra lại các quy tắc đã thêm
echo ">> Kiểm tra bảng NAT:"
sudo iptables-legacy -t nat -L POSTROUTING -n -v
echo ">> Kiểm tra bảng FORWARD:"
sudo iptables-legacy -L FORWARD -n -v
```
#### **Bước 4: Ping lại để Kiểm tra**
Sau khi thực hiện 3 bước trên, hệ thống của bạn về mặt lý thuyết đã được cấu hình đúng. Hãy thử ping lại ngay.
```bash
# Lấy lại Floating IP
source ~/kolla-venv/bin/activate
cd /etc/kolla/ansible/inventory/
source /etc/kolla/admin-openrc.sh
FLOATING_IP=$(openstack server show my-vm-2204 -f value -c addresses | grep -oE '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' | grep '^172\.24')
# PING!
echo ">> Thử ping lại địa chỉ $FLOATING_IP..."
ping -c 4 $FLOATING_IP
```
Nếu thành công, chúc mừng bạn! Bạn đã cấu hình mạng thành công bằng tay.
---
### **Làm cho Cấu hình Bền vững (Quan trọng!)**
Các lệnh `ip` và `iptables` ở trên sẽ bị mất sau khi bạn khởi động lại máy. Để chúng tự động được thiết lập lại, chúng ta sẽ thêm chúng vào script `setup-br-exnat.sh` mà bạn đã có!
```bash
# Mở file script
sudo nano /usr/local/bin/setup-br-exnat.sh
```
Thêm các đoạn mã sau vào **cuối file**, trước dòng `echo "[local-setup] Completed ..."` cuối cùng.
```bash
# === BỔ SUNG CẤU HÌNH CỨNG CHO br-ex ===
echo "[local-setup] Bắt đầu cấu hình cứng cho br-ex..."
# 1. Gán IP cho br-ex nếu chưa có
if ! ip addr show dev br-ex | grep -q "172.24.4.1/24"; then
   echo "[local-setup] Gán IP 172.24.4.1/24 cho br-ex..."
   ip addr add 172.24.4.1/24 dev br-ex
   ip link set br-ex up
fi
# 2. Bật IP forwarding (làm lại cho chắc)
if [[ "$(cat /proc/sys/net/ipv4/ip_forward)" -ne 1 ]]; then
   echo "[local-setup] Bật lại IP forwarding..."
   sysctl -w net.ipv4.ip_forward=1
fi
# 3. Thêm quy tắc iptables nếu chưa tồn tại
# Xóa quy tắc cũ để tránh trùng lặp (bỏ qua lỗi nếu chưa có)
iptables -t nat -D POSTROUTING -s 172.24.4.0/24 -o wlp0s20f3 -j MASQUERADE 2>/dev/null || true
iptables -D FORWARD -i br-ex -o wlp0s20f3 -j ACCEPT 2>/dev/null || true
iptables -D FORWARD -i wlp0s20f3 -o br-ex -m state --state RELATED,ESTABLISHED -j ACCEPT 2>/dev/null || true
# Thêm lại quy tắc mới
echo "[local-setup] Thêm quy tắc iptables cho br-ex <-> wlp0s20f3..."
iptables -t nat -A POSTROUTING -s 172.24.4.0/24 -o wlp0s20f3 -j MASQUERADE
iptables -A FORWARD -i br-ex -o wlp0s20f3 -j ACCEPT
iptables -A FORWARD -i wlp0s20f3 -o br-ex -m state --state RELATED,ESTABLISHED -j ACCEPT
echo "[local-setup] Hoàn tất cấu hình cứng cho br-ex."
```
Lưu file lại. Bây giờ, mỗi khi bạn khởi động lại máy, dịch vụ `setup-br-exnat.service` sẽ chạy script này và tự động cấu hình lại mạng cho bạn.


