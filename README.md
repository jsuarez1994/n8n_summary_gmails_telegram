# automate_n8n_personal

Plataforma personal de automatización con n8n corriendo en Docker. Objetivo principal: recibir cada mañana un resumen de los emails del día anterior agrupado por categoría de Gmail, enviado por Telegram.

---

## Workflow: Gmail → Telegram Daily Digest

**Funcionamiento:** Cada día a las **10:00 AM (Europe/Madrid)** se ejecuta un schedule que:

1. Obtiene todos los correos del día anterior
2. Los agrupa en 4 categorías (📩 Principal, 🫂 Social, 🎀 Promociones, 🔔 Notificaciones)
3. Envía un mensaje de Telegram con este formato:

```
Gmail Digest 29/3/2026
16 emails

[🔔 Notificaciones - 11]
- Amazon Associates: Informe mensual para el Identificador...
- tecnoempleo.com: Nuevas alertas de empleo: java en Sevilla
- ...
(+3 more)

[🎀 Promociones - 5]
- TheFork: Top 100 España del mes
- ...
```

Máximo 8 emails por categoría, asuntos truncados a 60 chars, mensaje total limitado a 1550 chars.

**Integraciones:**
- **Gmail** — OAuth2 (Google Cloud Console, proyecto `n8n-auto-gmail-whatsapp`)
- **Telegram** — Bot API (bot creado via @BotFather)

---

## Stack

| Servicio | Imagen | Puerto |
|----------|--------|--------|
| n8n | `docker.n8n.io/n8nio/n8n:latest` | 5678 |

Base de datos: **SQLite** (embebida en n8n, persistida en volumen `n8n_app_data`).

> **Nota:** el `docker-compose.yml` incluye `NODE_TLS_REJECT_UNAUTHORIZED=0` para evitar errores de certificado SSL en redes con inspección SSL corporativa.

UI de n8n: `http://localhost:5678`

---

## Setup inicial (ya realizado)

### Requisitos
- Docker Desktop instalado y corriendo
- Cuenta de Google Cloud con Gmail API habilitada
- Bot de Telegram creado via @BotFather

### 1. Variables de entorno

```bash
cp .env.example .env
```

Editar `.env` con los valores reales. Variables obligatorias:

| Variable | Descripción |
|----------|-------------|
| `N8N_ENCRYPTION_KEY` | Clave de 32 bytes — generar con `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"` |
| `N8N_API_URL` | `http://localhost:5678` |
| `N8N_API_KEY` | Generar en n8n: Settings → n8n API → Create API Key |

### 2. Arrancar los contenedores

```bash
docker compose up -d
```

### 3. Credenciales en n8n (`http://localhost:5678/credentials`)

| Nombre | Tipo | Datos necesarios |
|--------|------|-----------------|
| `Gmail Personal` | Gmail OAuth2 API | Client ID + Client Secret de Google Cloud Console |
| `Telegram Personal` | Telegram API | Access Token del bot (obtenido de @BotFather) |

#### Google Cloud — Gmail OAuth2
1. [console.cloud.google.com](https://console.cloud.google.com) → proyecto `n8n-auto-gmail-whatsapp`
2. APIs y servicios → Biblioteca → **Gmail API** habilitada
3. Credenciales → ID de cliente OAuth → URI de redirección: `http://localhost:5678/rest/oauth2-credential/callback`
4. Pantalla de consentimiento → **Público** → Usuarios de prueba → añadir tu email

#### Telegram — Bot API
1. En Telegram busca `@BotFather` → `/newbot`
2. Sigue los pasos y copia el **token** que te devuelve
3. Abre el bot y envíale un mensaje, luego visita:
   `https://api.telegram.org/bot<TOKEN>/getUpdates`
4. Busca `"id"` dentro de `"chat"` — ese es tu **chat ID**
5. En n8n crea credencial **Telegram API** con el token como Access Token

> **Nota de red:** si estás en una red corporativa que bloquea `api.telegram.org`, la verificación de credenciales y el envío fallarán. Verifica con: `docker exec n8n_app wget -qO- https://api.telegram.org/bot<TOKEN>/getMe`

---

## Comandos habituales

```bash
# Arrancar
docker compose up -d

# Parar
docker compose down

# Logs de n8n
docker compose logs -f n8n

# Reiniciar solo n8n (tras cambios en .env o docker-compose.yml)
# IMPORTANTE: usar "up -d", no "restart" — restart no recarga variables de entorno
docker compose up -d
```

---

## Estructura del proyecto

```
automate_n8n_personal/
├── docker-compose.yml          # Servicio n8n (SQLite embebido)
├── .env                        # Credenciales (no commitear)
├── .env.example                # Plantilla de variables
├── .gitignore
├── CLAUDE.md                   # Guía para Claude Code
├── workflows/                  # Exports de workflows en JSON
└── .agents/skills/             # Skills de IA instalados
```

---

## Skills de IA instalados

Disponibles en `.agents/skills/` para uso con Claude Code:

- `n8n-mcp-tools-expert` — usar herramientas del MCP de n8n
- `n8n-workflow-patterns` — arquitectura de workflows
- `n8n-node-configuration` — configuración de nodos específicos
- `n8n-expression-syntax` — expresiones `{{ }}` en n8n
- `n8n-code-javascript` — nodos Code en JavaScript
- `n8n-validation-expert` — interpretar errores de validación
- `docker-expert` — cambios en Docker/Compose
