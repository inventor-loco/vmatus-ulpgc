# n8n Booking Automation — Nómadas del Pirineo

End-to-end automation for [nomadasdelpirineo.com](https://nomadasdelpirineo.com) — adventure experiences in the Aragonese Pyrenees (Sobrarbe / Ordesa, Huesca). Three n8n workflows covering: booking email ingestion, day-before WhatsApp reminders, and calendar-to-spreadsheet time sync.

---

## Architecture

```
Gmail (info@)
  └─▶ 01 · Parse mrplan email ──▶ Google Sheets  ◀──── 03 · Sync time
       (from reservas@ruralgest.net)   (booking DB)          (every 15 min)
                                            ▲
                              Google Calendar (source of truth for timing)
                                            │
                                      02 · Reminder
                                            └──▶ WhatsApp (18:00 day before)
```

**Key principle:** The guide enters each booking into Google Calendar. Weather can shift activity times until the morning of the event. Workflow 02 reads the meeting time directly from Calendar at 18:00 the day before — so the WhatsApp message always reflects the latest confirmed schedule, not a stale value in the spreadsheet.

---

## The Booking Engine: mrplan / ruralgest

Online bookings come from **mrplan.es**, operated under the domain **ruralgest.net**. Every confirmed reservation triggers an email:

- **From:** `reservas@ruralgest.net`
- **To:** `info@nomadasdelpirineo.com`
- **Subject:** `Reserva 3805-4037535 [3447764] (Proveedor)`
  - `3805-4037535` = booking reference (written to col B)
  - `3447764` = individual ticket/voucher ID
- **Encoding:** Quoted-printable (n8n decodes automatically; the parser adds a QP fallback just in case)
- **State at arrival:** Already paid by TPV → status is always `Confirmada`

### Annotated email body structure

```
Vía Ferrata del Bellós K2          ← activity name (first significant line)
Reserva: 3805-4037535              ← booking reference
25/04/2026  14:30  - 2 Tickets     ← date  time  participants
…
Pincha aquí para descargar tu bono ← wallet download link (block delimiter)

francisco javier Alonso de cabo    ← guest name  (line 1 of guest block)
fr__an@hotmail.com                 ← email       (line containing @)
616815341                          ← phone       (line matching /^[+]?[\d\s\-]{7,}$/)

Cobro del importe                  ← payment section (end block delimiter)
…
2 x 50€ = 100€
Importe Total: *100€*
```

The parser uses block-delimiter extraction (`Pincha aquí…\n(…)\nCobro del importe`) rather than generic regex to reliably isolate the guest block from the surrounding boilerplate.

---

## Google Calendar Convention

The guide creates one event per booking:

### Title format
```
ROJO - Juan García
AZUL - Familia Martínez
VERDEAGUA - Laura Pérez
```
`<COLOR_CODE> - <client name>` — colour keyword in uppercase, dash separator.

### Description format
```
+34649123456
3 pax
Punto de encuentro: Parking de Otal
Notas: cliente con perro
```
- Line 1 (or matching `+34…`): phone for WhatsApp
- `X pax`: participant count
- `Punto de encuentro: …`: overrides the activity default
- Everything else: stored as notes

### Start time
The real meeting time. When weather forces a reschedule, the guide updates only this field. Workflow 02 picks it up at 18:00.

---

## Activity / Colour Mapping

| Code | Google Cal colour | Calendar colorId | Activity | Default meeting point |
|---|---|---|---|---|
| `ROJO` | Tomato 🔴 | 11 | Vía Ferrata | Parking Barranco de Sorrosal, Broto |
| `AZUL` | Blueberry 🔵 | 9 | Barranquismo | Oficina Nómadas — Av. de Pineta 7, Escalona |
| `AMARILLO` | Banana 🟡 | 5 | Kayak | Embarcadero Embalse de Mediano, Aínsa |
| `GRIS` | Graphite ⚫ | 8 | Rafting | Oficina Nómadas — Av. de Pineta 7, Escalona |
| `MORADO` | Grape 🟣 | 3 | Barranco + Ferrata | Oficina Nómadas — Av. de Pineta 7, Escalona |
| `VERDE` | Basil 🟢 | 10 | Espeleología | Cueva de Tella — Tella-Sin, Huesca |
| `VERDEAGUA` | Peacock 🩵 | 7 | Barranco Infantil | Oficina Nómadas — Av. de Pineta 7, Escalona |

Detection priority: keyword in event title → Google Calendar `colorId` as fallback. `VERDEAGUA` is checked before `VERDE` to avoid the prefix collision.

---

## Google Sheets Schema

Sheet name: **`Reservas`** (tab 1). Headers in row 1, data from row 2 downward (newest first — see WF01 note).

| Col | Header | Source |
|---|---|---|
| A | Fecha Solicitud | Email received timestamp |
| B | ID Reserva | mrplan booking ref (`3805-4037535`) |
| C | Nombre Cliente | Parsed from email |
| D | Teléfono | Parsed + normalized to `+34XXXXXXXXX` |
| E | Email Cliente | Parsed from email |
| F | Experiencia | Detected category (e.g. `Vía Ferrata`) |
| G | Fecha Actividad | Parsed from email (`DD/MM/YYYY`) |
| **H** | **Hora Actividad** | Pre-filled from mrplan email; updated by WF03 when calendar changes |
| I | Participantes | Parsed ticket count |
| J | Total | Parsed total price |
| K | Estado | Always `Confirmada` (mrplan = paid) |
| L | Notas | Exact mrplan activity name (e.g. `Vía Ferrata del Bellós K2`) |
| M | Email Origen | Sender address |

---

## The Three Workflows

### WF01 — `01-booking-email-to-sheets.json`
Trigger: Gmail polling for emails from `reservas@ruralgest.net`.

Flow: Gmail trigger → Code (parse) → IF (minimum data?) → HTTP batchUpdate (insert row at pos 2) → Google Sheets (write A–M) | Gmail alert to team.

**"Newest on top" trick:** Google Sheets `append` always adds to the bottom. Instead, WF01 calls the Sheets API `batchUpdate` with `insertDimension` (`startIndex:1, endIndex:2`) to push all existing rows down, then writes to row 2. This keeps the newest booking at the top without a sort step.

### WF02 — `02-calendar-whatsapp-reminder.json`
Trigger: Schedule cron `0 18 * * *`.

Flow: Schedule → Code (tomorrow's ISO range) → Google Calendar getAll → Code (map events to experiences, extract phone/pax/meeting point) → IF (has phone?) → Twilio WhatsApp | Gmail alert to team.

The meeting time in the WhatsApp message comes from `ev.start.dateTime` at execution time — not from anything stored. The guide has until 18:00 to adjust the calendar.

### WF03 — `03-calendar-sheets-sync.json`
Trigger: Schedule cron `*/15 * * * *`.

Flow: Schedule → Code (timestamp 15 min ago) → HTTP GET Calendar API with `updatedMin` → Code (filter to known activity keywords, extract new time + date) → IF (any changes?) → Google Sheets read all → Code (match row by first name + date, flexible date format) → IF (row found?) → Google Sheets update col H.

This is the weakest link: matching relies on first name + date. It silently skips calendar events with no matching Sheets row (e.g. direct calendar entries without an mrplan booking).

---

## Setup Checklist

### 1. Google Cloud Console
1. New project `Nomadas n8n`.
2. Enable: Gmail API, Google Sheets API, Google Calendar API.
3. Create OAuth 2.0 credential (web application type).
4. Add redirect URI: `https://<your-n8n-domain>/rest/oauth2-credential/callback`
5. Note Client ID + Client Secret.

### 2. Google Spreadsheet
1. Create spreadsheet: **Reservas - Nómadas del Pirineo**.
2. Rename tab 1 to `Reservas`.
3. Add headers A1:M1 (see schema above).
4. Copy the Spreadsheet ID from the URL.

### 3. Twilio
1. Account at twilio.com.
2. Sandbox (`+14155238886`) for testing; production requires an approved WhatsApp Business sender.
3. Note Account SID, Auth Token, WhatsApp-enabled number.

### 4. n8n Credentials
- **Google OAuth2 API** — name: `Google — Nómadas del Pirineo`
  - Scopes: `https://mail.google.com/ https://www.googleapis.com/auth/spreadsheets https://www.googleapis.com/auth/calendar`
- **Gmail OAuth2** — name: `Gmail — info@nomadasdelpirineo.com` (same Google account)
- **Twilio API** — name: `Twilio — Nómadas del Pirineo`

### 5. n8n Variables
| Variable | Value |
|---|---|
| `SPREADSHEET_ID` | From spreadsheet URL |
| `CALENDAR_ID` | From Google Calendar settings → `…@group.calendar.google.com` |

### 6. Import & wire credentials
1. **Workflows → Import from file** — import all three JSONs.
2. In each workflow replace every `REPLACE_WITH_*` placeholder with the real credential.
3. In WF02 node `Google Calendar — Eventos de mañana`, set the calendar to `$vars.CALENDAR_ID`.
4. In WF02 node `Twilio`, set `From` to `whatsapp:+<your-twilio-number>`.

### 7. Test before activating
- **WF01:** Forward a real or mock mrplan email to `info@nomadasdelpirineo.com`; run trigger manually; verify row appears at position 2 in Sheets.
- **WF02:** Create a calendar event for tomorrow with `ROJO - Test Client` + phone in description; run manually; verify WhatsApp received.
- **WF03:** Move a calendar event time by 30 min; run manually; verify col H updates.

---

## Design Decisions (briefing for next engineer / AI)

**Why Calendar is the source of truth, not Sheets:**
mrplan locks in a time at booking. Weather in the Pyrenees changes hourly. The guide updates only the Calendar event — not the email, not the form. Any system that reads Sheets for the reminder time will send wrong information. WF02 reads Calendar at 18:00 so the message is always current.

**Why `insertDimension` instead of `append`:**
The user wants newest reservations at the top (easier manual review). Google Sheets `append` unconditionally adds to the bottom. The only way to prepend without a full rewrite is `batchUpdate → insertDimension`. The HTTP node uses `googleApi` credential type (generic OAuth) because `batchUpdate` is not exposed through n8n's native Sheets node `append` operation.

**Why structural block-delimiter parsing:**
mrplan emails have a consistent structure (wallet link line → guest block → payment section). Pure regex on variable-format fields is brittle. Anchoring to the two delimiter strings gives reliable extraction even if field order or labels change slightly.

**Why `Intl.DateTimeFormat` with `Europe/Madrid`:**
Spain observes DST (UTC+1 winter / UTC+2 summer). Hardcoding `+02:00` would give wrong times from November to March. The `Intl` API handles the DST transition automatically.

**VERDEAGUA before VERDE in EXPERIENCE_MAP:**
JavaScript `Array.find` stops at the first match. If `VERDE` were first, `VERDEAGUA` events (which contain the substring `VERDE`) would be mis-classified as Espeleología.

**WF03 matching weakness:**
The sync uses first-name + date to find the Sheets row. If two clients with the same first name have activities on the same day, only the first Sheets row will be updated. This is acceptable given the scale (small operation, rare edge case), but a future improvement would be storing the Calendar event ID in Sheets at booking time.

---

## What Is Not Built

| Gap | Notes |
|---|---|
| Cancellation handling | mrplan sends a cancellation email; no workflow catches it. The guide must update Sheets manually. |
| WhatsApp delivery confirmation | Twilio delivery receipts are not logged anywhere. |
| Sheets → Calendar sync | If the guide edits Sheets (not Calendar), the discrepancy is never reconciled. |
| Multi-day/overnight events | Not offered by Nómadas del Pirineo at time of writing; all-day Calendar events are filtered out by WF03. |
| mrplan session/variant handling | A single booking can contain multiple sub-items (e.g. adult + child tickets at different prices). The parser takes the first date/time line match; if mrplan ever sends them separately, the parser needs adjustment. |
