# 🏠 Homelab en Raspberry Pi 4

Mi laboratorio personal de ciberseguridad y autoalojamiento sobre una Raspberry Pi 4.
Aquí documento **todo lo que hago, por qué lo hago y qué aprendo**.

## 🖥️ Hardware

| Componente | Detalle |
|---|---|
| Placa | Raspberry Pi 4 Model B |
| CPU | Cortex-A72 quad-core 64-bit |
| RAM | 4 GB LPDDR4 |
| Almacenamiento | microSD 64 GB |
| Red | Gigabit Ethernet |

## 🗺️ Hoja de ruta

| # | Fase | Estado | Documentación |
|---|---|---|---|
| 01 | Instalación del sistema operativo | ⏳ En curso | [docs/01-instalacion-os.md](docs/01-instalacion-os.md) |
| 02 | Hardening: SSH, firewall, actualizaciones | ⬜ Pendiente | |
| 03 | Docker y Docker Compose | ⬜ Pendiente | |
| 04 | VPN con WireGuard | ⬜ Pendiente | |
| 05 | DNS con bloqueo de anuncios (Pi-hole / AdGuard) | ⬜ Pendiente | |
| 06 | Portafolio web (Hugo/Astro + Caddy) | ⬜ Pendiente | |
| 07 | Publicación segura con Cloudflare Tunnel | ⬜ Pendiente | |
| 08 | Monitorización (Uptime Kuma, Grafana) | ⬜ Pendiente | |
| 09 | Detección de ataques (CrowdSec, Suricata) | ⬜ Pendiente | |
| 10 | Honeypot aislado (Cowrie) | ⬜ Pendiente | |
| 11 | Copias de seguridad | ⬜ Pendiente | |

Leyenda: ✅ Hecho · ⏳ En curso · ⬜ Pendiente

## 📁 Estructura del repositorio

```
homelab-pi/
├── README.md        ← Estás aquí: resumen y hoja de ruta
├── docs/            ← Una guía por fase (cómo se hace, paso a paso)
├── bitacora/        ← Diario: qué hice cada día, errores y aprendizajes
├── servicios/       ← Un docker-compose.yml por servicio
├── scripts/         ← Scripts útiles (backups, actualizaciones…)
└── img/             ← Capturas y diagramas
```

## 🔐 Seguridad del repositorio

Este repositorio es **público**: nunca se suben contraseñas, claves privadas,
tokens ni IPs públicas. Los secretos van en archivos `.env` (ignorados por git)
y se incluye un `.env.example` con valores de ejemplo.
