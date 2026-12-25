# Lab Topology – Ethical Hacking Task 1

## 1. Network Architecture

The lab uses a Windows 11 host system with an Ubuntu virtual machine running inside Oracle VirtualBox.

```text
Windows 11 Host
      |
      |
VirtualBox Host-only Network
      |
      |
Ubuntu 24.04 Virtual Machine
      |
      |
Docker Engine
      |
      |
OWASP Juice Shop Container
      |
      |
192.168.56.101:3000
```

## 2. Components

| Component | Purpose |
|---|---|
| Windows 11 | Host operating system |
| Oracle VirtualBox | Virtualization platform |
| Ubuntu 24.04 | Guest operating system |
| Docker Engine | Container management |
| OWASP Juice Shop | Intentionally vulnerable web application |

## 3. Network Configuration

- VirtualBox Adapter 1: Host-only Adapter
- Other network adapters: Disabled
- Ubuntu IP: 192.168.56.101
- Juice Shop Port: 3000
- Docker bridge: 172.17.0.0/16

## 4. Access

The application is accessed from the Windows host using:

http://192.168.56.101:3000

## 5. Security Boundary

The application is bound to the Ubuntu VM's Host-only IP address. The lab is intended for local educational testing, not public access.

## 6. Result

A local cybersecurity lab topology was successfully configured using VirtualBox, Ubuntu, Docker, and OWASP Juice Shop.
