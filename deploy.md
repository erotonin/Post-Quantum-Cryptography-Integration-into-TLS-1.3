# OpenStack Kolla-Ansible (Yoga) Deployment on Ubuntu 24.04 (Single Wi-Fi NIC)

__Goal__: Deploy an All-in-One OpenStack (Yoga) using Kolla-Ansible on a fresh Ubuntu 24.04 system with a single Wi-Fi interface (wlp0s20f3) obtaining its IP via DHCP.

**Prerequisites:**
- Fresh Ubuntu 24.04 Desktop installation.
- Sudo privileges.
- Wi-Fi interface wlp0s20f3
- 32GB RAM, 16 CPU cores, 100GB for Ubuntu

# Phase 1: Host System Preparation
1. Set Hostname

```
sudo hostnamectl set-hostname aio
```

2. Update `/etc/hosts`:

Get your wlp0s20f3's current IP (it's DHCP, so it might change, but this helps Ansible resolution during setup).

```
ip addr show wlp0s20f3
# Note the IP, e.g., 10.20.3.2
```
Edit `/etc/hosts`
```
sudo nano /etc/hosts
```

Ensure it looks something like this

```
127.0.0.1   localhost
::1         localhost ip6-localhost ip6-loopback
10.20.3.2   aio # Replace with your wlp0s20f3's current IP

# The following lines are desirable for IPv6 capable hosts
ff02::1     ip6-allnodes
ff02::2     ip6-allrouters
```

3. Create `deployer` User:
```
sudo useradd -m -s /bin/bash deployer
sudo passwd deployer # Set a strong password
sudo usermod -aG sudo deployer
echo "deployer ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/deployer
sudo chmod 0440 /etc/sudoers.d/deployer

# Add to docker group (docker will be installed later)
sudo groupadd docker || true # Create if not exists
sudo usermod -aG docker deployer
```
Log out and log back in as the `deployer` user
```
su - deployer
# or exit the current session and SSH back in as deployer
```
4. Install Essential Packages:
```
sudo apt update
sudo apt upgrade -y
sudo apt install -y git python3-pip python3-dev libssl-dev libffi-dev gcc build-essential libxml2-dev libxslt1-dev zlib1g-dev bridge-utils net-tools iptables-persistent network-manager curl jq software-properties-common
```
5. Install Python 3.10 (for Kolla's venv):
Ubuntu 24.04 defaults to Python 3.12. Kolla Yoga needs Python 3.10.
```
sudo add-apt-repository ppa:deadsnakes/ppa -y
sudo apt update
sudo apt install -y python3.10 python3.10-venv python3.10-dev
python3.10 --version # Should show 3.10.x
```
# Phase 2: Host Network Configuration

This is the most critical part for your setup

1. Configure Wi-Fi with NetworkManager (if not already reliably connected):

Replace `YOUR_SSID` and `YOUR_PASSWORD`.
```
# List current connections
nmcli con show

# If you have an existing problematic profile for wlp0s20f3, delete it first
sudo nmcli con delete "Name or UUID of old wlp0s20f3 profile"

# Connect to Wi-Fi and name the connection 'wlp0s20f3-profile'
sudo nmcli dev wifi connect YOUR_SSID password YOUR_PASSWORD ifname wlp0s20f3 name wlp0s20f3-profile

# Verify
nmcli device status # wlp0s20f3 should show as connected
ip addr show wlp0s20f3 # Note down the IP (e.g., 10.20.3.2/32) and gateway
```