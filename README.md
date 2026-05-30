# ROVI MiniApp Broker — Telegram MiniApp

MiniApp estática para Telegram enfocada en brokers/asesores inmobiliarios de ROVI.

## Qué incluye este MVP

- **Dashboard del día** con métricas de inbox, leads calientes y tareas.
- **Qué hago ahora** para priorizar la siguiente acción comercial.
- **Captura rápida** de mensajes de Telegram/WhatsApp.
- **Clasificación automática básica**:
  - `caliente`
  - `seguimiento`
  - `inventario`
  - `descartado`
  - `nuevo`
- **Inbox de capturas** con acciones rápidas.
- **Pipeline rápido** de leads.
- **Generador de mensajes** para WhatsApp/Telegram:
  - primer contacto,
  - seguimiento,
  - confirmar visita,
  - reactivación,
  - post-visita.
- **Match lead ↔ propiedad** con inventario demo local.
- **Seguimientos inteligentes** con tareas locales.
- **Consulta CRM preparada** vía proxy seguro:
  - `GET /crm-bridge/health`
  - `POST /crm-bridge/graphql`
- **Telegram WebApp SDK** con `ready`, `expand` y `sendData()` protegido con fallback.

## Seguridad CRM

La MiniApp **no escribe directo al CRM desde el navegador**.

Flujo seguro recomendado:

1. Usuario captura/selecciona lead en la MiniApp.
2. MiniApp genera borrador local o payload `sendData()`.
3. Bot/backend recibe el payload.
4. Humano confirma.
5. Backend usa ROVI CRM Bridge / GraphQL / MCP para crear lead, nota, tarea o cambio de etapa.

No se deben exponer en JavaScript:

- MongoDB URI.
- API keys.
- tokens del CRM.
- permisos de escritura.

## Probar local

```bash
cd /root/.hermes/profiles/rovi-broker/workspace/telegram-miniapp-rovi
python3 -m http.server 8080
```

Abrir:

```text
http://localhost:8080
```

## Publicar en Telegram

Telegram requiere una URL pública HTTPS.

Pasos:

1. Subir estos archivos a un hosting HTTPS o VPS con Nginx.
2. Verificar que responda `https://TU-DOMINIO/miniapp/`.
3. En BotFather:
   - `/mybots`
   - elegir bot
   - `Bot Settings`
   - `Menu Button`
   - `Configure menu button`
   - pegar la URL HTTPS.

## Nginx sugerido

```nginx
location /miniapp/ {
    alias /var/www/telegram-miniapp-rovi/;
    index index.html;
    try_files $uri $uri/ /miniapp/index.html;
}

location = /miniapp {
    return 301 /miniapp/;
}
```

Antes de recargar:

```bash
nginx -t
systemctl reload nginx
```

## Ruta local del proyecto

```text
/root/.hermes/profiles/rovi-broker/workspace/telegram-miniapp-rovi
```
