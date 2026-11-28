# 🎬 HolyArrs

[![GitHub](https://img.shields.io/badge/GitHub-HolyArrs%2FHolyArrs-181717?logo=github)](https://github.com/HolyArrs/HolyArrs)
[![Docker](https://img.shields.io/badge/Docker-holyarrs%2Fholyarrs-2496ED?logo=docker)](https://hub.docker.com/r/holyarrs/holyarrs)
[![License](https://img.shields.io/badge/License-AGPL--3.0-orange)](https://github.com/HolyArrs/HolyArrs/blob/main/LICENSE)

## 📋 Descripción general

**HolyArrs** es una aplicación autohospedada única que reemplaza a Sonarr, Radarr, Lidarr, Prowlarr, Bazarr y Overseerr en un solo contenedor de aproximadamente **16,1 MB**. Gestiona series, películas y música con una interfaz tipo catálogo de streaming, solicitudes centralizadas, reglas de selección automáticas, subtítulos automáticos y alertas multiplataforma. Todo con un solo inicio de sesión, un solo puerto (6262) y un consumo de memoria de ~95-140 MiB en reposo.

## ✨ Características principales

- **Explorar como streaming**: Interfaz tipo catálogo con reproducción de tráiler al pasar el ratón, reparto, puntuaciones y botón para solicitar el título.
- **Solicitudes centralizadas**: Gestiona peticiones de series completas o temporadas sueltas. Aprobar manualmente o permitir que usuarios de confianza salten la cola. Importa watchlists de Plex y Pulsarr como solicitudes.
- **Reglas de selección (Pick rules)**: Define qué versión gana priorizando tamaño, calidad, idioma, códec o fuente. HolyArrs aplica tus reglas automáticamente en cada búsqueda.
- **Subtítulos automáticos**: Descarga subtítulos en los idiomas que elijas desde múltiples proveedores y los mantiene junto al archivo de vídeo.
- **Calendario de estrenos**: Vista de próximos episodios para todo lo que sigues, con filtros por día y estado.
- **Alertas multiplataforma**: Notificaciones por Discord, email, Telegram, ntfy, Gotify, Pushover o webhook personalizable.
- **Importación desde otras apps**: Migra bibliotecas, perfiles de calidad, indexers, clientes de descarga, usuarios y solicitudes desde Sonarr, Radarr, Lidarr, Prowlarr, Bazarr, Seerr, Overseerr, qBittorrent y SABnzbd. La importación es de solo lectura y reversible.
- **Compatibilidad API legacy**: Activa endpoints compatibles con Seerr, Prowlarr, Bazarr, Unpackerr y Homepage para que tus herramientas actuales sigan funcionando.
- **Sin claves API obligatorias**: Metadatos, pósters, tráilers y gráficos provienen del servidor de metadatos de HolyArrs (gratuito). Puedes usar tus propias claves o servidor si lo prefieres.
- **Claves cifradas**: Contraseñas y claves almacenadas se cifran con una clave maestra (`holyarrs.key`) que reside solo en tu carpeta de configuración.
- **Imagen mínima**: Imagen Docker de ~16,1 MB (amd64/arm64/armv7) sin dependencias externas en el contenedor.

## 📋 Requisitos del sistema

- Docker Engine y Docker Compose (o Docker CLI)
- Disco local para la carpeta `/config` (bases de datos, ajustes, clave maestra, backups, logs). **No se admite share de red para `/config`**.
- Carpetas de medios (películas, series, música) accesibles con permisos de escritura para el usuario/grupo definido en `PUID`/`PGID`.
- Cliente de descarga compatible: qBittorrent, Transmission, Deluge, rTorrent, aria2, SABnzbd o NZBGet.
- Servidor de medios compatible: Plex, Jellyfin o Emby (opcional, para escaneo automático).
- Fuentes de búsqueda: indexers Torznab/Newznab, o Prowlarr/Jackett como agregadores.

## 🐳 Instalación

### Docker Compose (recomendado)

Guarda el siguiente contenido como `docker-compose.yml` en una carpeta nueva en disco local. Ajusta las rutas del host (lado izquierdo de los volúmenes) y la zona horaria. El puerto 6262 es el de la interfaz web.

```yaml
name: holyarrs
services:
  holyarrs:
    image: holyarrs/holyarrs:latest
    container_name: holyarrs
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=America/New_York
    volumes:
      - /your/local/path:/config
      - /path/to/movies:/movies #opcional
      - /path/to/tv:/tv #opcional
      - /path/to/music:/music #opcional
      - /path/to/downloads:/downloads #opcional
    ports:
      - 6262:6262
    restart: unless-stopped
```

### Iniciar el contenedor

Ejecuta en la misma carpeta donde guardaste `docker-compose.yml`:

```bash
docker compose up -d
```

### Docker CLI (alternativa)

Equivalente en una sola línea para entornos sin Compose:

```bash
docker run -d \
  --name=holyarrs \
  -e PUID=1000 \
  -e PGID=1000 \
  -e TZ=America/New_York \
  -p 6262:6262 \
  -v /your/local/path:/config \
  -v /path/to/movies:/movies `#opcional` \
  -v /path/to/tv:/tv `#opcional` \
  -v /path/to/music:/music `#opcional` \
  -v /path/to/downloads:/downloads `#opcional` \
  --restart unless-stopped \
  holyarrs/holyarrs:latest
```

### Acceder al proyecto

**Interfaz web**: Abre `http://tu-servidor:6262` en el navegador. La primera visita crea la cuenta de propietario (no hay contraseña por defecto). Un asistente inicial guiará la configuración de carpetas, cliente de descarga y fuente de búsqueda.

**Red y seguridad**: No expongas el puerto 6262 directamente en el router. Usa VPN (Tailscale, WireGuard) o proxy inverso con HTTPS (Nginx Proxy Manager, Traefik, Caddy).

## ⚙️ Configuración

1. **Variables de entorno desde archivos (secrets)**: Prefija cualquier variable con `FILE__` para leer su valor desde un archivo (p. ej. Docker secrets):
   ```yaml
   environment:
     - FILE__HOLYARRS_ALLOWED_HOSTS=/run/secrets/holyarrs_hosts
   ```

2. **Usuario y grupo (PUID/PGID)**: `PUID` y `PGID` deben coincidir con el propietario de tus carpetas de medios. Obténlos con `id tuusuario`. HolyArrs nunca cambia propietarios; ese usuario debe tener escritura en las carpetas de medios y descargas.
   ```bash
   id tuusuario
   # uid=1000(tuusuario) gid=1000(tuusuario)
   ```

3. **Estructura de carpetas para movimientos instantáneos**: Monta una carpeta padre común que contenga descargas y bibliotecas, y da al cliente de descarga el mismo montaje en la misma ruta. Así los imports son movimientos atómicos sin copia ni espacio extra.
   ```yaml
   volumes:
     - /mnt/media:/media
   # Dentro del contenedor:
   # /media/downloads, /media/movies, /media/tv, /media/music
   # Cliente de descarga usa /media/downloads
   ```

4. **Variables de entorno adicionales**: Proxy inverso, base URL, ruta de guardado y más. Ver lista completa en [https://docs.HolyArrs.com/reference/env-vars/](https://docs.HolyArrs.com/reference/env-vars/)

5. **Clave maestra (holyarrs.key)**: La clave maestra cifra contraseñas y claves almacenadas. Los backups no la incluyen. Como propietario, ve a **Ajustes → Backups → Descargar kit de claves** y guárdala en lugar seguro.

6. **Contenedor de solo lectura**: Solo `/config` y `/tmp` necesitan escritura. Puedes endurecer el contenedor con:
   ```yaml
   --read-only=true
   ```

## 🚀 Primeros pasos

1. Abre `http://tu-servidor:6262` en el navegador.
2. Crea la cuenta de propietario (primera visita, sin contraseña por defecto).
3. Sigue el asistente inicial para configurar:
   - Carpetas de medios (películas, series, música)
   - Cliente de descarga (qBittorrent, SABnzbd, etc.)
   - Fuente de búsqueda (indexers Torznab/Newznab o Prowlarr/Jackett)
4. Opcional: Importa tu configuración actual desde Sonarr, Radarr, Lidarr, Prowlarr, Bazarr, Seerr u Overseerr (Ajustes → Importar).
5. Define tus reglas de selección (Pick rules) en Ajustes → Reglas de selección.
6. Configura proveedores de subtítulos e idiomas en Ajustes → Subtítulos.
7. Activa notificaciones en Ajustes → Notificaciones (Discord, Telegram, email, etc.).
8. Si usas Plex/Jellyfin/Emby, conecta el servidor de medios para escaneo automático.

## 💡 Casos de uso

- **Servidor multimedia doméstico unificado**: Una sola app gestiona series, películas y música eliminando la pila *arr completa.
- **Migración gradual**: Importa tu configuración actual de Sonarr/Radarr/Lidarr/Prowlarr/Bazarr/Seerr y ejecuta ambos lados a la vez hasta validar.
- **Gestión de peticiones de familia y amigos**: Cola de solicitudes con aprobaciones, usuarios de confianza y watchlists de Plex/Pulsarr.
- **Automatización ligera en hardware modesto**: ~95-140 MiB RAM en reposo, imagen de 16 MB, compatible con amd64, arm64 y armv7 (Raspberry Pi, NAS, Apple Silicon).
- **Integración con infraestructura existente**: Usa tus indexers, clientes de descarga y servidores de medios actuales sin cambios.

## 🔒 Acceso remoto seguro

- **VPN recomendada**: Tailscale o WireGuard para acceso privado sin exponer puertos.
- **Proxy inverso con HTTPS**: Nginx Proxy Manager, Traefik o Caddy con certificados TLS válidos.
- **Autenticación adicional**: Configura `HOLYARRS_ALLOWED_HOSTS` y/o autenticación a nivel de proxy (Authelia, Authentik, Cloudflare Access).
- **No expongas el puerto 6262 directamente** en el router ni uses DMZ.

## 🛠️ Gestión y mantenimiento

### Actualizar

Descarga la imagen más reciente y recrea el contenedor. HolyArrs hace backup automático si la versión cambia el esquema de datos.

```bash
docker compose pull
docker compose up -d
```

### Restaurar backup previo a actualización

Si una actualización falla, restaura el backup automático y reinicia:

```bash
docker exec holyarrs /holyarrs restore --pre-update
docker restart holyarrs
```

### Diagnóstico de configuración (doctor)

Revisa permisos, conectividad, rutas y ajustes. Cada línea muestra OK, WARN o FAIL con instrucciones de corrección.

```bash
docker exec holyarrs /holyarrs doctor
```

### Restablecer cuenta de propietario

Si pierdes el acceso a la cuenta owner:

```bash
docker exec -i holyarrs /holyarrs reset-owner
```

### Ver logs en tiempo real

El contenedor no tiene shell; usa logs de Docker:

```bash
docker logs -f holyarrs
```

### Consultar versión exacta

Desde la etiqueta de la imagen:

```bash
docker inspect --format '{{ index .Config.Labels "org.opencontainers.image.version" }}' holyarrs
```

### Solución de problemas comunes

| Problema | Solución |
|----------|----------|
| Permisos en carpetas de medios | Verifica `PUID`/`PGID` con `id`. |
| Errores en `/config` en share de red | Mueve `/config` a disco local. |
| Puerto 6262 ocupado | Cambia el lado izquierdo (ej. `6263:6262`). |
| HolyArrs no alcanza al cliente de descarga | Usa nombre de contenedor en la misma red Docker o IP del host. |
| Imports se copian en vez de mover | Usa carpeta padre compartida (ver configuración avanzada). |

## 📝 Licencia

Este proyecto está licenciado bajo **AGPL-3.0**. Ver [LICENSE](https://github.com/HolyArrs/HolyArrs/blob/main/LICENSE) para más detalles.

---

> 📖 **Artículo original**: [HolyArrs: Una sola aplicación autohospedada para series, películas y música](https://genbyte.blogspot.com/2026/11/holyarrs-una-sola-aplicacion.html)  
> 🐙 **Repositorio oficial**: [HolyArrs/HolyArrs](https://github.com/HolyArrs/HolyArrs)  
> 📦 **Imagen Docker**: [holyarrs/holyarrs](https://hub.docker.com/r/holyarrs/holyarrs)  
> 📚 **Documentación**: [docs.HolyArrs.com](https://docs.HolyArrs.com)  
> 💬 **Comunidad**: [Discord](https://discord.com/invite/mthsvesKpC) · [Reddit](https://reddit.com/r/HolyArrs)