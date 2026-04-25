# n8n Booking Integration — Nómadas del Pirineo

Two automated workflows that turn booking confirmation emails into calendar events, a spreadsheet database, and WhatsApp reminders.

---

## Architecture

```
Gmail (info@) ──► Parse email ──► IF data OK?
                                       │ YES
                               ┌───────┴──────────────────┐
                               ▼                          ▼
                    Google Sheets             Google Calendar
                  (row inserted at top)     (all-day event created)
                               
                                       │ NO
                               Gmail alert to admin
                               
Schedule (daily 10:00) ──► Read Sheets ──► Filter tomorrow ──► WhatsApp
```

---

## Prerequisites

| Service | What you need |
|---|---|
| n8n | Self-hosted or n8n Cloud (v1.0+) |
| Gmail | OAuth2 app configured in Google Cloud Console |
| Google Sheets | OAuth2 (same app) + a prepared spreadsheet |
| Google Calendar | OAuth2 (same app) + calendar ID |
| Twilio | Account with WhatsApp Sandbox or approved sender |

---

## Step 1 — Google Cloud Console setup

1. Go to [console.cloud.google.com](https://console.cloud.google.com) → create a project named **Nomadas n8n**.
2. Enable these APIs:
   - Gmail API
   - Google Sheets API
   - Google Calendar API
3. Create **OAuth 2.0 credentials** (Web Application type).
4. Add your n8n instance URL as an authorized redirect URI:
   `https://YOUR-N8N-DOMAIN/rest/oauth2-credential/callback`
5. Download the client ID and secret.

---

## Step 2 — Google Spreadsheet

1. Create a new Google Spreadsheet named **Reservas - Nómadas del Pirineo**.
2. Rename the first sheet tab to **Reservas**.
3. Add these headers in row 1 (columns A–L):

| A | B | C | D | E | F | G | H | I | J | K | L |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Fecha Recepción | ID Reserva | Nombre Huésped | Teléfono | Email Huésped | Entrada | Salida | Huéspedes | Alojamiento | Total | Email Origen | Asunto Email |

4. Copy the Spreadsheet ID from the URL:
   `https://docs.google.com/spreadsheets/d/**SPREADSHEET_ID**/edit`

---

## Step 3 — Twilio (WhatsApp)

1. Create a Twilio account at [twilio.com](https://twilio.com).
2. Go to **Messaging → Try it out → Send a WhatsApp message**.
3. For production: request a WhatsApp Business Sender.
4. Note your:
   - Account SID
   - Auth Token
   - WhatsApp-enabled number (format: `+14155238886`)

---

## Step 4 — n8n credentials

In n8n → Settings → Credentials, create:

### Google OAuth2
- Type: `Google OAuth2 API`
- Name: `Google - Nómadas del Pirineo`
- Scope: `https://mail.google.com/ https://www.googleapis.com/auth/spreadsheets https://www.googleapis.com/auth/calendar`
- Use the client ID + secret from Step 1

### Twilio
- Type: `Twilio API`
- Name: `Twilio - Nómadas del Pirineo`
- Account SID + Auth Token from Step 3

---

## Step 5 — Import workflows

1. In n8n → **Workflows → Import from file**.
2. Import `01-booking-confirmation.json` and `02-whatsapp-reminder.json`.

---

## Step 6 — Configure each workflow

### Workflow 01 — Booking Confirmation

Open each node and replace placeholders:

| Node | Field | Value |
|---|---|---|
| Gmail - Watch Inbox | Credential | Select `Gmail - info@nomadasdelpirineo.com` |
| HTTP - Insert Row at Top | URL | Replace `{{ $vars.SPREADSHEET_ID }}` in n8n Variables or hardcode the ID |
| HTTP - Insert Row at Top | Credential | Select `Google - Nómadas del Pirineo` |
| Google Sheets - Write Booking | Document ID | Your Spreadsheet ID |
| Google Sheets - Write Booking | Credential | Select `Google - Nómadas del Pirineo` |
| Google Calendar - Create Event | Calendar | Select your booking calendar |
| Gmail - Alert Unrecognized Email | Credential | Select `Gmail - info@nomadasdelpirineo.com` |

**Set n8n variable** (Settings → Variables):
- Name: `SPREADSHEET_ID`
- Value: the ID from Step 2

### Workflow 02 — WhatsApp Reminder

| Node | Field | Value |
|---|---|---|
| Google Sheets - Read All Bookings | Document ID | Your Spreadsheet ID |
| Google Sheets - Read All Bookings | Credential | Select `Google - Nómadas del Pirineo` |
| Twilio - WhatsApp Reminder | From | `whatsapp:+YOUR_TWILIO_NUMBER` |
| Twilio - WhatsApp Reminder | Credential | Select `Twilio - Nómadas del Pirineo` |

---

## Step 7 — Test

1. **Test Workflow 01**: Send a test booking email to `info@nomadasdelpirineo.com` with subject containing "booking" or "reserva". Manually trigger the Gmail node and check that:
   - A new row appears at the top of the Spreadsheet
   - A calendar event is created for the stay dates

2. **Test Workflow 02**: Manually trigger the Schedule node. If there is a booking with today's date as check-in, a WhatsApp message will be sent.

3. **Activate both workflows** with the toggle once tests pass.

---

## Email parsing — supported formats

The email parser handles booking confirmation formats from:
- Direct bookings via your website contact form
- Airbnb (guest name, dates, guests)
- Booking.com confirmations
- Manual emails in Spanish and English

**Fields extracted:** Booking ID, Guest name, Check-in, Check-out, # guests, Phone, Email, Accommodation type, Total amount.

If an email cannot be parsed (missing name or dates), Workflow 01 sends an alert to `info@nomadasdelpirineo.com` so you can add it manually.

---

## WhatsApp message template

```
¡Hola [Nombre]! 👋

Te recordamos que mañana es tu llegada a Nómadas del Pirineo 🏔️

📅 Check-in: [Fecha entrada]
📅 Check-out: [Fecha salida]
🏠 Alojamiento: [Tipo]
👥 Huéspedes: [Número]

¡Estamos muy emocionados de recibirte! 🎉

Para cualquier consulta de última hora:
📧 Info@nomadasdelpirineo.com
🌐 www.nomadasdelpirineo.com

¡Hasta mañana! 🏕️
```

To customize the message, edit the **Twilio - WhatsApp Reminder** node → `message` field.

---

## Spreadsheet columns reference

| Col | Header | Source |
|---|---|---|
| A | Fecha Recepción | Email received timestamp |
| B | ID Reserva | Booking reference or auto-generated |
| C | Nombre Huésped | Parsed from email |
| D | Teléfono | Parsed from email (used for WhatsApp) |
| E | Email Huésped | Parsed from email |
| F | Entrada | Check-in date |
| G | Salida | Check-out date |
| H | Huéspedes | Number of guests |
| I | Alojamiento | Room/accommodation type |
| J | Total | Total booking amount |
| K | Email Origen | Sender address |
| L | Asunto Email | Email subject line |

Newest reservation always appears in **row 2** (just below headers).
