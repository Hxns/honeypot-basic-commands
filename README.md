# Honeypot SSH/Telnet con Raspberry Pi y Docker

Este documento detalla los pasos para desplegar un Honeypot de interacción media (**Cowrie**) en una Raspberry Pi utilizando Docker. Este sistema simula una shell de Linux vulnerable para capturar ataques de fuerza bruta y registrar las acciones de los atacantes.

## 1. Preparación del Sistema Host (Raspberry Pi)

Para que el Honeypot pueda escuchar en el puerto estándar de SSH (22), debemos mover el servicio SSH real de la Raspberry Pi a un puerto alternativo.

### Mover el SSH Real

1. Editar la configuración de SSH:
   ```bash
   sudo nano /etc/ssh/sshd_config
   ```
2. Buscar la línea `Port 22` y cambiarla a `Port 2222`.
3. Reiniciar el servicio para aplicar los cambios:
   ```bash
   sudo systemctl restart ssh
   ```
   > **Nota:** De ahora en adelante, conéctate a tu Raspberry Pi usando el nuevo puerto: `ssh usuario@IP -p 2222`

---

## 2. Creación de la Estructura de Archivos y Permisos

Cowrie requiere carpetas específicas persistentes para guardar logs y grabaciones. Es vital configurar los permisos correctamente para evitar errores de escritura (`Permission Denied`).

```bash
# Crear directorios principales del proyecto
mkdir -p ~/cowrie/var/lib/cowrie/tty
mkdir -p ~/cowrie/var/lib/cowrie/downloads
mkdir -p ~/cowrie/var/log/cowrie

# Ajustar dueños y permisos
# (El contenedor usa internamente el usuario con UID 1000)
sudo chown -R 1000:1000 ~/cowrie/var
sudo chmod -R 775 ~/cowrie/var
```

---

## 3. Despliegue del Contenedor Docker

A continuación, ejecutaremos el contenedor de Cowrie exponiendo los puertos del honeypot (22 para SSH y 23 para Telnet) en la máquina host.

```bash
# Borrar un contenedor previo si existe
docker rm -f cowrie-pi 2>/dev/null

# Ejecutar el contenedor
docker run -d \
  --name cowrie-pi \
  -p 22:2222 \
  -p 23:2223 \
  -v ~/cowrie/var:/cowrie/cowrie-git/var \
  --restart always \
  cowrie/cowrie:latest

# Ver los logs del contenedor para confirmar que está corriendo correctamente
docker logs cowrie-pi
```