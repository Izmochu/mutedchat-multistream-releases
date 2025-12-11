# README.md — MutedChat Stream Panel

## 1. Introducción

MutedChat Stream Panel es una herramienta local diseñada para gestionar emisiones en **Twitch**, **YouTube** y **Kick** desde un único panel. Permite:

- Actualización simultánea de título y categoría.  
- Multistream local utilizando MediaMTX + FFmpeg.  
- Control directo de OBS Studio mediante WebSocket v5.  
- Integración completa con OAuth a través de un backend seguro desplegado en Render.

El sistema está dividido en dos componentes:

- **Backend OAuth remoto (Render)** → Maneja autenticación segura con Twitch/YouTube/Kick.  
- **Panel local (este proyecto)** → UI, almacenamiento de tokens, control de OBS, multistream y actualizaciones de metadatos.

---

## 2. Flujo OAuth Completo

1. El usuario clic en “Conectar plataforma”.  
2. El panel local redirige al backend OAuth remoto.  
3. El backend realiza el flujo OAuth oficial:  
   - Abre página de login.  
   - Intercambia `code` por `access_token`.  
   - Obtiene `broadcaster_id` o `channel_id` si aplica.  
4. El backend envía los tokens al panel local mediante:  
   ```
   /auth/store_token/{provider}?data=<base64>
   ```
5. El panel local guarda el token en `tokens.json`.

De esta forma el PC del usuario **nunca almacena client_secret**, solo access tokens.

---

## 3. Multistream – Funcionamiento

MutedChat usa:

- **OBS Studio** → genera el stream principal.  
- **MediaMTX** → recibe el RTMP local.  
- **FFmpeg** → reenvía esa señal hacia Twitch, YouTube y Kick simultáneamente (sin reencodeo).  

Proceso:

1. OBS emite a:  
   ```
   rtmp://localhost/live/master
   ```
2. El usuario activa multistream.  
3. `multistream_runner.py` lanza FFmpeg para cada plataforma activa.  
4. Cada plataforma recibe la misma señal en paralelo.

Esto permite multistream **completamente local**, sin servidores intermediarios.

---

## 4. Actualización de Metadatos

### 4.1 Twitch
- Usa Helix API `/channels`.  
- Requiere `broadcaster_id`.  
- Soporta actualización de título y categoría (game_id).

### 4.2 YouTube
- Solo actualiza emisiones activas.  
- Usa `/liveBroadcasts` para obtener el live actual.  
- Modifica el snippet del broadcast.

### 4.3 Kick
- Utiliza API pública no oficial `/channels`.  
- Soporta actualización de título y categoría si se puede resolver.

### 4.4 Actualización simultánea
El endpoint local:
```
POST /update/all
```
Actualiza en las tres plataformas a la vez y devuelve errores por plataforma si las hubiera.

---

## 5. OBS WebSocket v5

El panel controla OBS directamente a través del protocolo WebSocket v5:

- Inicio de stream.  
- Parada de stream.  
- Estado actual del stream.

Implementa todo el handshake oficial (sal, challenge, hashes SHA256, autenticación).

---

## 6. Módulos del Proyecto

### 6.1 Rutas
- `routes/core.py` → estado general, actualización global, OBS, reset tokens.  
- `routes/auth_receiver.py` → guarda tokens OAuth recibidos del backend remoto.  
- `routes/twitch.py`, `routes/youtube.py`, `routes/kick.py` → OAuth + endpoints específicos.  
- `routes/multistream.py` → control del relay y MediaMTX.  
- `routes/settings.py` → lectura y edición del archivo `.env`.  
- `routes/category_utils.py` → generación masiva de categorías Twitch.  
- `routes/ui.py` → panel principal.

### 6.2 Servicios
- `twitch_service.py` → título/categoría en Twitch.  
- `youtube_service.py` → título en YouTube live activo.  
- `kick_service.py` → título/categoría en Kick.  
- `obs_service.py` → control WebSocket OBS v5.  
- `multistream_service.py` → MediaMTX (arranque, parada, configuración).  

### 6.3 Infraestructura
- `config.py` → variables de entorno y rutas RTMP.  
- `tokens.py` → lectura y escritura de `tokens.json`.  
- `multistream_runner.py` → ejecución de FFmpeg para multistream.

---

## 7. Seguridad

- Los **client_secret** no residen en la máquina del usuario.  
- `tokens.json` es local y nunca sale del PC.  
- OBS comunica por WebSocket local.  
- El sistema de vídeo nunca pasa por servidores externos ajenos a las plataformas.  
- Multistream completamente local (MediaMTX + FFmpeg).

---

## 8. Requisitos del Sistema

- Python 3.10+  
- Flask  
- FFmpeg en `/bin/ffmpeg.exe`  
- MediaMTX en `/mediamtx/` (con `.exe` y `.yml`)  
- OBS Studio con WebSocket v5 activado  
- Archivo `.env` con RTMP URLs, stream keys y credenciales OBS  
- Backend OAuth desplegado en Render (`OAUTH_BACKEND_URL`)

---

## 9. Flujo Operativo del Usuario

1. Abrir panel:  
   ```
   http://127.0.0.1:5555/
   ```
2. Conectar Twitch / YouTube / Kick mediante OAuth.  
3. Configurar RTMP keys en Settings si es necesario.  
4. Emitir desde OBS hacia MediaMTX.  
5. Activar multistream desde la UI.  
6. Cambiar título/categoría en tiempo real sin reiniciar stream.  
7. Detener stream o multistream desde la UI.

---

## 10. Limitaciones Actuales

- Sin refresco automático de tokens.  
- Kick depende de una API pública no oficial.  
- Sin reencodeo (requiere configuración correcta en OBS).  
- Sin panel de logs avanzado.

---

## 11. Futuras Mejoras

- Refresh tokens automático via backend.  
- Integración con emisiones programadas de YouTube.  
- Reencodeo opcional para plataformas con requisitos distintos.  
- Dashboard de métricas (bitrate, dropped frames, CPU, etc.).  
- Sistema local de caché para categorías Kick.

---

## 12. Licencia
Proyecto interno. No se recomienda distribuir públicamente sin eliminar credenciales y datos sensibles.
