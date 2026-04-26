# n8n Booking Automation — Nómadas del Pirineo

Automatización para [nomadasdelpirineo.com](https://nomadasdelpirineo.com) — deportes de aventura en el Pirineo Aragonés (Sobrarbe / Ordesa, Huesca).

---

## Arquitectura

```
Gmail (info@)
  └─▶ 01 · Parsear email ──▶ Google Sheets  ◀──── 03 · Sincronizar hora
                             (base de datos             (cada 15 min, opcional)
                              de solicitudes)
                                   ▲
                                   │ (fuente de verdad de horario)
                            Google Calendar
                                   │
                             02 · Recordatorio
                                   └──▶ WhatsApp (día anterior 18:00h)
```

**Principio clave:** El **Google Calendar** es la fuente de verdad para el horario de cada actividad. El horario depende del clima y puede cambiar hasta el día anterior — por eso el WhatsApp lee el calendario, no la hoja de cálculo.

---

## Actividades y codificación de color

El guía introduce cada reserva en el calendario con este código de color en el **título** del evento:

| Color título | Color Google Cal | Actividad          | Precio aprox. | Edad mín. |
|---|---|---|---|---|
| `ROJO`       | Tomato 🔴        | Vía Ferrata        | 43–46 € / 37 € niño | 6 años |
| `AZUL`       | Blueberry 🔵     | Barranquismo       | 46–53 € / 37 € niño | 6 años |
| `AMARILLO`   | Banana 🟡        | Kayak              | 44 €                | —      |
| `GRIS`       | Graphite ⚫      | Rafting            | 43 €                | —      |
| `MORADO`     | Grape 🟣         | Barranco + Ferrata | 82 € / 65 € niño    | 10 años|
| `VERDE`      | Basil 🟢         | Espeleología       | 46 € / 35 € niño    | 10 años|
| `VERDEAGUA`  | Peacock 🩵       | Barranco Infantil  | —                   | 5 años |

> El workflow detecta el tipo de experiencia por la palabra clave en el título del evento. El color del evento sirve como fallback si la palabra clave no está en el título.

---

## Formato obligatorio del evento de calendario

Para que los workflows funcionen correctamente, cada evento debe seguir esta estructura:

### Título
```
ROJO - Juan García
AZUL - Familia Martínez
VERDEAGUA - Laura Pérez
```
*(código de color en mayúsculas, guion, nombre del cliente)*

### Hora de inicio
La hora de encuentro real (p. ej. 9:00). **Esta es la hora que recibirá el cliente por WhatsApp.**
Cuando el horario cambie por el tiempo, actualiza solo la hora del evento — el recordatorio ya usará la nueva hora.

### Descripción del evento (campos reconocidos)
```
+34649123456
3 pax
Punto de encuentro: Parking de Otal (si es diferente al punto por defecto)
Notas: cliente con perro, llevar snack extra
```

- **Primera línea o formato `+34XXXXXXXXX`** → teléfono para WhatsApp *(obligatorio para que se envíe el recordatorio automático)*
- **`X pax`** → número de participantes
- **`Punto de encuentro: ...`** → sobreescribe el punto por defecto de la actividad
- El resto de texto se guarda como notas

---

## Puntos de encuentro por defecto

| Actividad | Punto de encuentro |
|---|---|
| Vía Ferrata | Parking Barranco de Sorrosal, Broto *(varía según la ferrata)* |
| Barranquismo | Oficina Nómadas del Pirineo — Av. de Pineta 7, Escalona |
| Kayak | Embarcadero Embalse de Mediano, Aínsa |
| Rafting | Oficina Nómadas del Pirineo — Av. de Pineta 7, Escalona |
| Barranco + Ferrata | Oficina Nómadas del Pirineo — Av. de Pineta 7, Escalona |
| Espeleología | Cueva de Tella — Tella-Sin, Huesca |
| Barranco Infantil | Oficina Nómadas del Pirineo — Av. de Pineta 7, Escalona |

---

## Los 3 workflows

### 01 · Reserva mrplan → Spreadsheet
**Propósito:** Registrar en la hoja de cálculo cada confirmación de reserva que envía el sistema de reservas online (mrplan.es / ruralgest.net) a `info@nomadasdelpirineo.com`.

**Sistema de reservas:** mrplan.es — las confirmaciones llegan desde `reservas@ruralgest.net` con asunto `Reserva XXXX-XXXXXXX [XXXXXXX] (Proveedor)`.

**Flujo:**
```
Gmail trigger (from:reservas@ruralgest.net) → Parsear email mrplan → ¿Datos mínimos?
                                                    │ SÍ → Insertar fila en posición 2 → Escribir en Sheets
                                                    │ NO → Email de aviso al equipo
```
- El parser extrae de forma estructurada: nombre de actividad exacto, fecha, **hora contratada**, nombre/email/teléfono del cliente, número de participantes, importe total
- El campo **Hora Actividad (H)** se pre-rellena con la hora del bono mrplan. Si el guía cambia la hora en el calendario, el Workflow 03 la actualiza
- El **Estado** se guarda como `Confirmada` (la reserva ya viene pagada por TPV desde mrplan)
- La columna **Notas (L)** almacena el nombre exacto de la actividad mrplan (p. ej. `Vía Ferrata del Bellós K2`)

### 02 · Calendario → WhatsApp recordatorio
**Propósito:** Enviar un recordatorio por WhatsApp a cada cliente el día anterior a su actividad.

**Flujo:**
```
Cada día a las 18:00 → Obtener eventos de mañana en el calendario
  → Mapear a tipo de experiencia → ¿Tiene teléfono?
       │ SÍ → WhatsApp con hora y qué traer (específico por actividad)
       │ NO → Email de aviso al equipo para contactar manualmente
```
- La hora del mensaje viene **directamente del calendario** — si cambia, el recordatorio ya refleja la nueva hora
- El mensaje incluye punto de encuentro y lista de qué traer, adaptados a cada actividad

### 03 · Sincronizar hora del calendario a Spreadsheet *(opcional)*
**Propósito:** Mantener la columna **Hora Actividad** del Spreadsheet actualizada cuando el guía modifica un evento de calendario.

**Flujo:**
```
Cada 15 minutos → Consultar eventos modificados en los últimos 15 min
  → ¿Hay eventos de actividades modificados?
       │ SÍ → Leer Sheets → Buscar fila por nombre + fecha → Actualizar Hora Actividad
       │ NO → Fin (no hace nada)
```

---

## Requisitos previos

| Servicio | Necesitas |
|---|---|
| n8n | Instancia propia o n8n Cloud (v1.0+) |
| Gmail | OAuth2 configurado en Google Cloud Console |
| Google Sheets | OAuth2 (mismo proyecto) |
| Google Calendar | OAuth2 (mismo proyecto) |
| Twilio | Cuenta con WhatsApp Sandbox o sender aprobado |

---

## Paso 1 — Google Cloud Console

1. Ir a [console.cloud.google.com](https://console.cloud.google.com) → crear proyecto **Nomadas n8n**.
2. Activar las APIs:
   - **Gmail API**
   - **Google Sheets API**
   - **Google Calendar API**
3. Crear credenciales → **OAuth 2.0** (tipo: aplicación web).
4. Añadir la URL de callback de n8n como redirect URI:
   ```
   https://TU-DOMINIO-N8N/rest/oauth2-credential/callback
   ```
5. Anotar el **Client ID** y **Client Secret**.

---

## Paso 2 — Google Spreadsheet

1. Crear una hoja de cálculo llamada **Reservas - Nómadas del Pirineo**.
2. Renombrar la primera pestaña a **`Reservas`**.
3. Añadir estos encabezados en la fila 1 (columnas A–M):

| A | B | C | D | E | F | G | H | I | J | K | L | M |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Fecha Solicitud | ID Reserva | Nombre Cliente | Teléfono | Email Cliente | Experiencia | Fecha Actividad | Hora Actividad | Participantes | Total | Estado | Notas | Email Origen |

4. Copiar el **Spreadsheet ID** de la URL:
   `https://docs.google.com/spreadsheets/d/**AQUÍ**/edit`

---

## Paso 3 — Twilio (WhatsApp)

1. Crear cuenta en [twilio.com](https://twilio.com).
2. Ir a **Messaging → Try it out → Send a WhatsApp message** para el sandbox de pruebas.
3. Para producción: solicitar un **WhatsApp Business Sender**.
4. Anotar:
   - Account SID
   - Auth Token
   - Número habilitado para WhatsApp (formato: `+14155238886`)

---

## Paso 4 — Credenciales en n8n

Ir a **n8n → Settings → Credentials** y crear:

**Google OAuth2 API**
- Nombre: `Google — Nómadas del Pirineo`
- Scopes: `https://mail.google.com/ https://www.googleapis.com/auth/spreadsheets https://www.googleapis.com/auth/calendar`

**Twilio API**
- Nombre: `Twilio — Nómadas del Pirineo`
- Account SID + Auth Token

---

## Paso 5 — Variables de n8n

Ir a **n8n → Settings → Variables** y crear:

| Variable | Valor |
|---|---|
| `SPREADSHEET_ID` | ID de tu hoja de cálculo (del paso 2) |
| `CALENDAR_ID` | ID del calendario de actividades (en Google Calendar → configuración del calendario → `...@group.calendar.google.com`) |

---

## Paso 6 — Importar y configurar los workflows

1. En n8n → **Workflows → Import from file**.
2. Importar los tres archivos `.json` de la carpeta `workflows/`.
3. En cada workflow, abrir los nodos y seleccionar las credenciales correctas (todos los `REPLACE_WITH_...` deben ser sustituidos).

### Workflow 01 — nodos a configurar
El trigger escucha solo emails de `reservas@ruralgest.net` (sistema mrplan) — no hay que ajustar el filtro.

| Nodo | Campo | Valor |
|---|---|---|
| Gmail — Vigilar bandeja | Credential | `Gmail — info@nomadasdelpirineo.com` |
| HTTP — Insertar fila | URL | usa la variable `$vars.SPREADSHEET_ID` *(ya configurada)* |
| HTTP — Insertar fila | Credential | `Google — Nómadas del Pirineo` |
| Google Sheets — Escribir reserva | Credential | `Google — Nómadas del Pirineo` |
| Gmail — Avisar email no reconocido | Credential | `Gmail — info@nomadasdelpirineo.com` |

### Workflow 02 — nodos a configurar
| Nodo | Campo | Valor |
|---|---|---|
| Google Calendar — Eventos de mañana | Calendar | ID del calendario (o usa `$vars.CALENDAR_ID`) |
| Google Calendar — Eventos de mañana | Credential | `Google — Nómadas del Pirineo` |
| Twilio — WhatsApp recordatorio | From | `whatsapp:+TU_NUMERO_TWILIO` |
| Twilio — WhatsApp recordatorio | Credential | `Twilio — Nómadas del Pirineo` |
| Gmail — Aviso sin teléfono | Credential | `Gmail — info@nomadasdelpirineo.com` |

### Workflow 03 — nodos a configurar
| Nodo | Campo | Valor |
|---|---|---|
| HTTP — Eventos modificados | Credential | `Google — Nómadas del Pirineo` |
| Google Sheets — Leer todas las reservas | Credential | `Google — Nómadas del Pirineo` |
| Google Sheets — Actualizar Hora Actividad | Credential | `Google — Nómadas del Pirineo` |

---

## Paso 7 — Pruebas

### Probar Workflow 01
1. Enviar un email de prueba a `info@nomadasdelpirineo.com` con asunto `Reserva ferrata - 15 julio` y cuerpo:
   ```
   Nombre: Juan García
   Fecha: 15/07/2025
   Personas: 2
   Teléfono: +34649070336
   ```
2. Ejecutar manualmente el nodo **Gmail — Vigilar bandeja**.
3. Verificar que aparece una nueva fila en la posición 2 de la hoja **Reservas**.

### Probar Workflow 02
1. Crear un evento de calendario para **mañana** con título `ROJO - Juan García` y descripción `+34649070336 / 2 pax`.
2. Ejecutar manualmente el nodo **Schedule — Cada día 18:00**.
3. Verificar que se recibe el WhatsApp en el número indicado.

### Probar Workflow 03
1. Modificar la hora de un evento de calendario existente.
2. Ejecutar manualmente el nodo **Schedule — Cada 15 min**.
3. Verificar que la columna H (Hora Actividad) se actualiza en la fila correspondiente de Sheets.

### Activar los workflows
Una vez superadas las pruebas, activar los tres workflows con el toggle de n8n.

---

## Mensaje de WhatsApp (ejemplo)

```
¡Hola Juan García! 👋

Te escribimos desde *Nómadas del Pirineo* para recordarte tu aventura de mañana.

🧗 *Vía Ferrata* — martes, 15 de julio de 2025

⏰ *Hora de encuentro:* 09:00h
📍 *Punto de encuentro:*
Parking del Barranco de Sorrosal — Broto (el guía confirma el punto exacto)
👥 *Participantes:* 2

🎒 *Qué traer:*
• Ropa cómoda sin bolsillos laterales grandes
• Zapatillas de deporte con suela antideslizante
• Agua y algo de picar
• (Casco y arnés incluidos)

Todo el material técnico está incluido. ¡Solo necesitas llegar con energía! ⚡

Cualquier duda de última hora:
📞 649 070 336
📧 info@nomadasdelpirineo.com

¡Hasta mañana! 🏔️
— Equipo Nómadas del Pirineo
```

---

## Columnas de la hoja Reservas

| Col | Encabezado | Fuente |
|---|---|---|
| A | Fecha Solicitud | Timestamp del email recibido |
| B | ID Reserva | Extraído del email o auto-generado (`NDP-…`) |
| C | Nombre Cliente | Extraído del email |
| D | Teléfono | Extraído del email |
| E | Email Cliente | Extraído del email |
| F | Experiencia | Detectado por palabras clave del email |
| G | Fecha Actividad | Extraída del email |
| **H** | **Hora Actividad** | **Vacío al crear — actualizado por Workflow 03 desde el calendario** |
| I | Participantes | Extraído del email |
| J | Total | Extraído del email (si viene en la confirmación) |
| K | Estado | `Confirmada` (reserva pagada por TPV vía mrplan) |
| L | Notas | Nombre exacto de la actividad mrplan (p. ej. `Vía Ferrata del Bellós K2`) |
| M | Email Origen | Dirección del remitente |
