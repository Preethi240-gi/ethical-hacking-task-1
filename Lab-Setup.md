# Lab Setup – Ethical Hacking Task 1

## 1. Objective
To create a legal and isolated cybersecurity testing environment using VirtualBox, Ubuntu, Docker, and OWASP Juice Shop.

## 2. Host System
- Host OS: Windows 11
- Virtualization Software: Oracle VirtualBox

## 3. Virtual Machine
- Guest OS: Ubuntu 24.04 LTS
- Network Adapter: Host-only Adapter
- VM Network IP: 192.168.56.101

## 4. Docker Setup
Docker Engine was installed successfully on Ubuntu.

Verification command:
```bash
sudo docker --version
sudo systemctl is-active docker
```

## 5. OWASP Juice Shop
The OWASP Juice Shop Docker image was downloaded and started successfully.

Container command:
```bash
sudo docker run -d --name juice-shop -p 192.168.56.101:3000:3000 bkimminich/juice-shop
```

Verification command:
```bash
sudo docker ps
```

Application URL:
http://192.168.56.101:3000

## 6. Network Isolation
The VirtualBox network was configured with:
- Adapter 1: Host-only Adapter
- Adapter 2, 3 and 4: Disabled

The Ubuntu VM uses the Host-only network. Docker uses its internal bridge network.

## 7. Baseline Snapshot
Snapshot name: Ethical-Hacking-Baseline-01

## 8. Result
Successfully created a local cybersecurity lab with Ubuntu, Docker, and OWASP Juice Shop for authorized security learning and testing.
