# 🏡 Home Server Repository

![Debian Home Server](assets/banner.png)



<p align="center">
  <em>Home server dashboard providing a centralized interface for accessing and monitoring self-hosted services.</em>
</p>

Documentation for my personal home server and self-hosted homelab running on Debian Linux.

This repository documents the server's **architecture, storage, networking, Docker environment, self-hosted services, backups, hardware-specific configuration, and recovery procedures**.

> **Security + simplicity + reliability, with minimal ongoing maintenance.**

---

<p align="center">
  <img src="assets/Homepage.png" alt="Home Server Dashboard" width="900">
</p>

<p align="center">
  <img src="assets/Beszel.png" alt="Beszel Server Monitoring" width="900">
</p>

<p align="center">
  <em>Beszel server monitoring and resource statistics</em>
</p>

<p align="center">
  <img src="assets/UptimeKuma.png" alt="Uptime Kuma" width="900">
</p>

<p align="center">
  <em>Uptime Kuma service availability monitoring</em>
</p>

---

## 📚 Documentation

| Section | Description |
|---|---|
| 🏗️ [Architecture](architecture/) | Hardware, operating system, and overall server architecture |
| 💾 [Storage](storage/) | Disk layout, filesystems, encryption, mounts, and storage expansion |
| 🌐 [Networking](networking/) | Network configuration, Tailscale, Caddy, HTTPS, and DNS |
| 🐳 [Docker](docker/) | Docker, Compose structure, networking, storage, and configuration practices |
| ⚙️ [Services](services/) | Self-hosted services and their current configuration |
| ⚙️ [Security and Optimizations](security-and-optimizations/) | Security and Optimizations performed on the server |
| 💾 [Backup](backup/) | Automated backups, systemd configuration, and restore procedures |
| ☁️ [Nextcloud Preview](nextcloud-preview/) | Automated Nextcloud preview generation |
| 🔧 [Troubleshooting](troubleshooting/) | Common problems, diagnostics, and useful commands |
| 🔄 [Rebuild](rebuild/) | Complete server rebuild and recovery procedure |

---

## 🧱 Design Philosophy

The server is designed around a few simple principles:

- **Keep the infrastructure simple**
- **Minimize unnecessary dependencies**
- **Use Docker Compose for self-hosted services**
- **Keep services independently manageable**
- **Encrypt storage at rest**
- **Use Tailscale for remote access**
- **Keep sensitive data and secrets out of Git**
- **Document configuration and recovery procedures**

The storage architecture intentionally avoids **RAID, LVM, ZFS, and storage pooling**. Each SSD is encrypted and mounted independently, allowing individual drives to be replaced, disconnected, or upgraded without rebuilding the entire storage system.

---

## 🗂️ Repository Structure

Each independently managed component has its own directory and `README.md`.

The README inside each directory contains the documentation required for that component, including configuration, installation, usage, and recovery information where applicable.

```text
Debian-Home-Server-Documentation/
│
├── README.md
├── LICENSE
│
├── architecture/
│   └── README.md
├── storage/
│   └── README.md
├── networking/
│   └── README.md
├── docker/
│   └── README.md
├── services/
│   └── README.md
├── security-and-optimizations/
│   └── README.md
├── backup/
│   ├── README.md
│   ├── home-server-backup.sh
│   └── home-server-backup.service
├── nextcloud-preview/
│   ├── README.md
│   ├── nextcloud-preview.service
│   └── nextcloud-preview.timer
├── troubleshooting/
│   └── README.md
└── rebuild/
    └── README.md
```

---

## 📜 License

This repository contains personal documentation and configuration examples for my home server. Unless otherwise specified, the documentation is licensed under the MIT License. See `LICENSE` for details.
