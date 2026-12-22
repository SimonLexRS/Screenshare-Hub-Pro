# Screenshare Hub Pro

Software propietario de **Elitech Solutions**. Todos los derechos reservados.
Este repositorio distribuye el **instalador Linux** (binario cerrado). No incluye código fuente.

[Último release](https://github.com/SimonLexRS/Screenshare-Hub-Pro/releases/latest)

## Novedades v1.4.7

- **Transmisión más fluida y nítida**: vídeo H.264 (el que descodifica por hardware casi cualquier TV) con más caudal, sin congelarse al hacer scroll o reproducir vídeo.
- **Mejor con wifi**: el hub recupera los paquetes perdidos y baja la calidad cuando la conexión de la TV no da abasto, en vez de congelarse.
- **Diagnóstico**: la página Monitoreo del panel muestra códec, búfer, imágenes descartadas y pausas de cada TV.
- **HTTP + HTTPS a la vez**: HTTP sigue siendo el acceso principal sin certificado; HTTPS (8443, certificado autofirmado) queda activo por defecto para presentar desde otros equipos.
- **Más robusto**: un problema con el certificado ya no detiene el acceso por HTTP.
- **Compartir pantalla**: corregido el error «getDisplayMedia must be called from a user gesture handler» (Safari y Firefox); cancelar el diálogo ya no gasta el PIN.
- **Presentador**: aviso claro con enlace HTTPS cuando el navegador no permite capturar por HTTP; cancelar el diálogo ya no deja la TV ocupada.
- **PIN y conexión**: la TV renueva el PIN sola al caducar y se corrigió una pérdida de candidatos ICE que podía impedir la conexión.
- **TV**: ya no se queda en silencio sin ofrecer «Activar sonido», y el vídeo se ve en navegadores de TV antiguos.
- **Panel admin**: el refresco automático ya no borra lo que estás escribiendo, y los errores se muestran.
- **Instalador**: ya no se detiene por repositorios ajenos con errores ni por tener el puerto 80 ocupado; funciona en servidores sin `sudo` previo, activa HTTPS en instalaciones nuevas y corrige los permisos de los archivos.
- **Actualizar ahora**: corregido el bloqueo que impedía actualizar desde el panel (ver [Actualizar](#actualizar)).

## Qué se licencia

- Puedes instalar **hubs ilimitados** (un servidor por sucursal, VLAN, etc.).
- Lo que cuenta —y se factura— es el **total de TVs/pantallas** de tu cuenta Elitech.
- Activa cada hub en `http://<IP>/admin` con la cuenta administradora de [app.elitech-solutions.com](https://app.elitech-solutions.com); indica la empresa si el correo está en varias cuentas.

## Distros

Un binario x86_64 (glibc ≥ 2.28):

- Ubuntu, Debian
- Red Hat Enterprise Linux, Rocky Linux, CentOS Stream, AlmaLinux

El instalador detecta la familia (`debian` vs `rhel`) y configura `apt`/`dnf`, `ufw`/`firewalld` y systemd.

## Descarga de archivos

Archivos del release [v1.4.7](https://github.com/SimonLexRS/Screenshare-Hub-Pro/releases/tag/v1.4.7):

- [screenshare-hub-1.4.7-linux-x86_64.tar.gz](https://github.com/SimonLexRS/Screenshare-Hub-Pro/releases/download/v1.4.7/screenshare-hub-1.4.7-linux-x86_64.tar.gz)
- [SHA256SUMS](https://github.com/SimonLexRS/Screenshare-Hub-Pro/releases/download/v1.4.7/SHA256SUMS)

Con `curl`:

```bash
curl -fL -O https://github.com/SimonLexRS/Screenshare-Hub-Pro/releases/download/v1.4.7/screenshare-hub-1.4.7-linux-x86_64.tar.gz
curl -fL -O https://github.com/SimonLexRS/Screenshare-Hub-Pro/releases/download/v1.4.7/SHA256SUMS
sha256sum -c SHA256SUMS
```

Con `wget`:

```bash
wget https://github.com/SimonLexRS/Screenshare-Hub-Pro/releases/download/v1.4.7/screenshare-hub-1.4.7-linux-x86_64.tar.gz
wget https://github.com/SimonLexRS/Screenshare-Hub-Pro/releases/download/v1.4.7/SHA256SUMS
sha256sum -c SHA256SUMS
```

También puedes bajarlos desde el navegador en la [página del release](https://github.com/SimonLexRS/Screenshare-Hub-Pro/releases/tag/v1.4.7).

## Instalación

Hace falta root. `install.sh` detecta Ubuntu/Debian (`apt`, `ufw`) o RHEL/Rocky/CentOS/AlmaLinux (`dnf`/`yum`, `firewalld`), instala el servicio systemd y abre los puertos.

```bash
tar -xzf screenshare-hub-1.4.7-linux-x86_64.tar.gz
cd screenshare-hub-1.4.7-linux-x86_64
sudo ./install.sh
```

Comprueba el servicio:

```bash
sudo systemctl status screenshare-hub
```

Abre `http://<IP>/admin`, inicia sesión con tu cuenta Elitech y registra las TVs.

| Uso | Dirección |
|---|---|
| TV | `http://<IP>/` |
| Presentar desde otro equipo | `https://<IP>:8443/share` |
| Administración | `http://<IP>/admin` |

Chrome solo permite capturar la pantalla por HTTPS. El certificado es autofirmado: la primera vez, acepta el aviso del navegador.

**Si el servidor ya tiene una web en el puerto 80**, el instalador usa el **8080**: `http://<IP>:8080/` y `http://<IP>:8080/admin`. Para elegir otro puerto en una instalación nueva: `sudo HTTP_PORT=8090 ./install.sh`.

Rutas: binario en `/opt/elitech/screenshare-hub/`, datos y licencia en `/var/lib/elitech/screenshare-hub/`, config en `/etc/elitech/screenshare-hub.env`.

## Actualizar

Desde `/admin` → **Sistema**: **Buscar actualizaciones** → **Actualizar ahora** (descarga, verifica SHA256 e instala). También puedes hacerlo a mano:

```bash
sudo /opt/elitech/screenshare-hub/update.sh /ruta/screenshare-hub-1.4.7-linux-x86_64.tar.gz
```

El instalador y `update.sh` configuran sudoers para que el servicio pueda aplicar updates sin contraseña.

> **Si vienes de la v1.4.3 o anterior**: el botón **Actualizar ahora** puede fallar, porque el servicio
> systemd de esas versiones bloqueaba `sudo`. Actualiza **una vez a mano**: descarga el tarball y ejecuta
> `sudo ./install.sh` (conserva config, datos y licencia). Desde la v1.4.4 el botón vuelve a funcionar.
>
> La actualización respeta tu configuración: si HTTPS estaba desactivado, actívalo en
> `/admin` → **Sistema** → **Red y puertos** para presentar desde otros equipos.

## Desinstalar

Desde el directorio del tarball extraído:

```bash
sudo ./uninstall.sh          # conserva datos y licencia
sudo ./uninstall.sh --purge  # borra también inventario y usuario
```

## Licencia de uso

Consulta [LICENSE](LICENSE). Queda prohibida la copia, redistribución, ingeniería inversa y elusión del licenciamiento SaaS.

Soporte y compras: [app.elitech-solutions.com](https://app.elitech-solutions.com)
