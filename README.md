<div align="center">

# Berk

### 🔒 Sunucu Koruyucusu & Geliştirici

[![GitHub](https://img.shields.io/badge/GitHub-Berk8858-181717?style=for-the-badge&logo=github)](https://github.com/Berk8858)

</div>

---

## 🛠️ Teknolojiler

| Kategori | Teknolojiler |
|----------|-------------|
| **OS** | Debian 12 (Mint), Fedora 44 |
| **Container** | Docker, Docker Compose |
| **Ağ** | Cloudflare Tunnel, Tailscale VPN, Pi-hole |
| **Backend** | Python, FastAPI, Flask |
| **Frontend** | HTML, CSS, JavaScript |
| **Veritabanı** | PostgreSQL, SQLite |
| **Donanım** | KiCad, ESP32, ESPHome |

---

## 📦 Projeler

| Proje | Açıklama | Port |
|-------|----------|------|
| 🌐 **birolkurnaz.com** | Ana web sitesi | 8080 |
| 🔐 **Portal** | Güvenli giriş kapısı | 8085 |
| 💬 **Berk Chat** | Sohbet arayüzü | 8086 |
| 📊 **Speedtest** | İnternet hız testi | 8087 |
| 🎬 **Berk Media** | Film arama/izleme | - |
| 📸 **Immich** | Fotoğraf arsivi | 2283 |
| 🏠 **Home Assistant** | Ev otomasyonu | 8123 |
| 🖥️ **Jellyfin** | Medya sunucu | 8096 |
| 📡 **UniFi Controller** | AP yönetimi | 8443 |
| 🔍 **Uptime Kuma** | Servis izleme | 3001 |

---

## 🖥️ Altyapı

```
┌─────────────────────────────────────────────┐
│              Cloudflare Tunnel               │
│         *.birolkurnaz.com → Sunucu          │
├─────────────────────────────────────────────┤
│         Mint Server (Debian 12)             │
│         192.168.2.7 / Tailscale             │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐     │
│  │ Docker  │  │  Pi-hole│  │  UFW    │     │
│  │ 20+     │  │   DNS   │  │ Firewall│     │
│  │ container│  │  :53    │  │         │     │
│  └─────────┘  └─────────┘  └─────────┘     │
├─────────────────────────────────────────────┤
│           Fedora Workstation 44             │
│         192.168.2.11 / Tailscale             │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐     │
│  │ OpenCode│  │   Kali  │  │ Win10   │     │
│  │   AI    │  │   VM    │  │   VM    │     │
│  └─────────┘  └─────────┘  └─────────┘     │
└─────────────────────────────────────────────┘
```

---

## 📊 İstatistikler

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=Berk8858&show_icons=true&theme=radical)

---

<div align="center">

*"Bir hata yapma lüksün yok — CEO gibi yönet."*

</div>
