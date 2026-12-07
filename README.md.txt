# Checkpoint 4 - Sincronización del agente con el ecosistema de negocio

Alumno: Rodrigo Garrido

Workflow de n8n que conecta el sistema multi-agente del Módulo 3 con tres herramientas reales:

- **Gmail** (casilla de correo): trigger de mails entrantes y borradores
- **HubSpot** (CRM): búsqueda y alta/actualización de contactos
- **Slack** (canal del equipo): aviso de borrador listo

## Controles incluidos

1. IF anti auto-reply: ignora Auto-reply, Automatic reply, Out of office, Undeliverable, no-reply@ y noreply@
2. Look up en HubSpot antes de crear el contacto (evita duplicados, error 409)
3. Gmail Create Draft: el mensaje de la IA queda en borradores, no se envía (Human-in-the-loop)
4. Set de limpieza de payload antes de HubSpot, Gmail y Slack (evita error 400)

## Credenciales activas

![Credentials de n8n](credenciales.png)

Gmail con OAuth2. HubSpot y Slack con token y permisos mínimos (contactos en HubSpot, envío de mensajes en Slack).

## Cómo importarlo

En n8n: Workflows > Import from file > checkpoint4_rodrigo_garrido.json.
Después hay que reconectar las credenciales de Gmail, HubSpot, Slack, Google Sheets y Gemini.