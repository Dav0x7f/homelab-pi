# 01 · Instalación del sistema operativo

> **Resumen en una frase:** dejar la Raspberry Pi con Raspberry Pi OS Lite 64-bit, accesible por SSH con clave y con IP fija.

## 🎯 Objetivo
Tener una base limpia y ligera sobre la que montar todos los servicios.
Uso la versión **Lite** (sin escritorio) porque es un servidor: menos programas
significa menos consumo de RAM y menos superficie de ataque.

## 📚 Conceptos que aprendí
- **Headless:** usar la Pi sin monitor ni teclado, solo por red.
- **SSH:** protocolo para controlar otra máquina por terminal de forma cifrada.
- **Clave SSH (pública/privada):** la pública va en la Pi y la privada se queda en mi PC. Es más segura que una contraseña.
- **IP fija (reserva DHCP):** que el router le dé siempre la misma IP a la Pi.

## ✅ Requisitos previos
- Raspberry Pi 4, microSD de 64 GB, cargador oficial, cable de red
- PC con [Raspberry Pi Imager](https://www.raspberrypi.com/software/)

## 🛠️ Pasos

### 1. Crear una clave SSH en mi PC
Si ya tengo una en `~/.ssh/id_ed25519.pub`, me salto este paso.

```bash
ssh-keygen -t ed25519 -C "homelab-pi"
cat ~/.ssh/id_ed25519.pub   # esta es la clave pública que copiaré
```

### 2. Grabar el sistema con Raspberry Pi Imager
1. Dispositivo: **Raspberry Pi 4**
2. Sistema: **Raspberry Pi OS (other) → Raspberry Pi OS Lite (64-bit)**
3. Almacenamiento: la microSD
4. **Editar ajustes** (⚙️):
   - Hostname: `homelab`
   - Usuario: *(mi usuario, no uses `pi`)* + contraseña robusta
   - Zona horaria y teclado
   - Pestaña **Servicios** → Activar SSH → **Permitir solo autenticación con clave pública** → pegar mi clave pública

📸 *Captura: `img/01-imager-ajustes.png`*

### 3. Primer arranque
Meto la microSD, conecto el cable de red y la alimentación. Espero ~2 minutos.

```bash
ping homelab.local
ssh usuario@homelab.local
```

### 4. Actualizar el sistema
```bash
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```

### 5. Reservar IP fija en el router
1. Ver la IP y la MAC de la Pi:
   ```bash
   ip -br addr show eth0
   ip link show eth0
   ```
2. En el router → DHCP → *Reserva de direcciones* → asociar la MAC con la IP.

## 🔍 Verificación
```bash
uname -m           # debe mostrar: aarch64  (64 bits)
cat /etc/os-release
free -h            # ~3.7 GB de RAM total
```

## 🐛 Problemas que encontré
| Problema | Causa | Solución |
|---|---|---|
| | | |

## 🔗 Referencias
- [Documentación oficial de Raspberry Pi OS](https://www.raspberrypi.com/documentation/computers/getting-started.html)
- [SSH con claves – Arch Wiki](https://wiki.archlinux.org/title/SSH_keys)
