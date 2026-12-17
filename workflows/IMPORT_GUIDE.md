# Stockelo · Lead qualification system (n8n template)

Eight n8n workflows that take an inbound lead, read the message with AI, pick the right plan with fixed business rules, update HubSpot, reply in the lead's own language and send large accounts to a human for approval. A daily health check confirms every connection still works. Designed and built by Javiera Arancibia for Stockelo, a demo SaaS company used as a realistic test bed.

Measured on 40 test leads: median reply in 13.5 s, right plan 33/34, large-account call right 34/34 (all 7 large accounts sent to approval, 0 false flags), 0 leads lost.

## What's inside

| File | Workflow | What it does |
|---|---|---|
| `01_lead_qualification.json` | STK-P1 · Lead qualification | Single API entry (secret key), AI extraction (Gemini), rules, HubSpot upsert, reply email, human approval with reminder |
| `02_watchdog.json` | STK-P1 · Watchdog | Every 15 min: retries AI failures (max 3), flags expired approvals; daily 9:00 digest |
| `03_demo_booked_5C.json` | STK-P1 · Demo booked (5C) | Detects new HubSpot meetings and moves the deal to "Demo booked" with a note and an alert |
| `04_shared_send_alert.json` | STK-SHARED · Send alert | Logs every alert once and sends it to Telegram |
| `05_shared_error_alerts.json` | STK-SHARED · Error alerts | Error workflow: turns any failure into a readable alert with the next step to take |
| `06_web_form.json` | STK-P1 · Web form | Public contact form. It forwards each submission to the API in 01, with 3 retries |
| `07_health_check.json` | STK-P1 · Health check | Smoke test, daily at 8:30 or on demand (see below) |
| `08_metrics_export.json` | STK-P1 · Metrics export | Key-protected endpoint that returns the logged results of a test run |

## Before you import

**Credentials** (n8n → Credentials), then select them on the nodes that ask:
- HubSpot: private app token (`hubspotAppToken`) with read and write on contacts, companies and deals (`crm.objects.contacts.*`, `crm.objects.companies.*`, `crm.objects.deals.*`). HubSpot covers notes and meetings with the contacts scope; if your account answers 403 on notes, also request `crm.objects.notes.*`.
- Google Gemini API (`googlePalmApi`)
- SMTP for sending email
- Telegram bot
- Header Auth named `X-Stockelo-Key` with a long random value. The API entry, the web form, the watchdog retry, the metrics endpoint and the health check all use it, so calls without the key get a 403.

**HubSpot custom properties** (HubSpot → Settings → Properties). Create them before the first lead, or HubSpot will answer 400:

| Object | Internal name | Type | Notes |
|---|---|---|---|
| Company | `stk_clave_empresa` | Single-line text | Mark it as **unique value**: it is the key that stops duplicate companies |
| Deal | `stk_plan_sugerido` | Dropdown | Options `Starter`, `Growth`, `Pro` |
| Deal | `stk_puntaje` | Number | Score 0–100 |
| Deal | `stk_canales` | Single-line text | Sales channels found in the message |
| Deal | `stk_pedidos_mes` | Number | Orders per month |
| Deal | `stk_origen` | Dropdown | Options `web`, `webhook`, `formulario`, `correo` |
| Deal | `stk_ultimo_mensaje` | Date and time | When the last message arrived |

**Data tables** (n8n → Data tables). Column types matter: the duplicate-alert check compares `alerta_enviada` with `true`, so it must be a boolean.
- Boolean: `entrada_valida`, `cuenta_grande`, `intento_manipulacion`, `recordatorio_enviado`, `alerta_enviada`
- Number: `canales`, `pedidos_mes`, `puntaje`, `segundos_respuesta`, `intentos_ia`
- Date: `recibido_en`, `respondido_en`, `aprobacion_pedida_en`, `aprobacion_decidida_en`, `demo_agendada_en`, `demo_fecha`, `creada_en`, `enviada_en`
- Every other column is a string.

Columns:
- Lead log: `lead_id, test_id, origen, recibido_en, nombre, correo, empresa, sitio_web, mensaje, entrada_valida, errores_entrada, estado, idioma, pais, canales, pedidos_mes, plan, puntaje, prioridad, cuenta_grande, hubspot_deal_id, respondido_en, segundos_respuesta, error, extraccion, intento_manipulacion, explicacion, hubspot_contact_id, hubspot_company_id, hubspot_accion, respuesta_tipo, aprobacion_estado, aprobacion_pedida_en, aprobacion_decidida_en, aprobacion_comentario, recordatorio_enviado, ejecucion_id, intentos_ia, demo_agendada_en, demo_fecha`
- Alerts: `clave, proyecto, tipo, gravedad, lead_id, flujo, paso, detalle, accion_sugerida, link, alerta_enviada, creada_en, enviada_en`

## Placeholders to replace

| Placeholder | Where to find the real value |
|---|---|
| `you@example.com` | Sender, approver and test inbox ("Reply settings" node) |
| `YOUR_HUBSPOT_PORTAL_ID` | HubSpot → Settings → Account |
| `https://meetings.hubspot.com/YOUR-BOOKING-LINK` | HubSpot → Meetings |
| `STAGE_ID_*` (7) | HubSpot → Deal pipeline → stage IDs. The workflows use the `default` sales pipeline; if you use another one, change `pipeline: 'default'` in 01 ("Prepare CRM data") and the `'default'` check in 03 |
| `DATA_TABLE_ID_*` (2) | The tables you created above |
| `WORKFLOW_ID_SEND_ALERT` | The ID n8n gives workflow 04 after import |
| `YOUR_TELEGRAM_CHAT_ID` | Your chat with the bot |
| `http://localhost:5678` | Your n8n address, if it is not local (workflows 02, 06 and 07) |

Import order: 04 → 05 → 01 → 06 → 08 → 02 → 03 → 07. Then set `05` as the error workflow of 01, 02, 03, 06 and 07, and publish them.

## Health check (smoke test)

Runs every day at 8:30, before the 9:00 digest, or on demand from the "Run health check" button. It returns one table with PASS, WARN or FAIL per check:

| Area | What it proves |
|---|---|
| Security | The API rejects calls with no key and with a wrong key |
| Entry points | The metrics API answers with the key, and the web form opens |
| Services | The HubSpot token works, the 7 pipeline stages exist with the expected names, the Gemini model is still available and the Telegram bot reaches the alert chat |
| Data | No lead stuck or failed in the last 48 h, no approval past its 48 h expiry |
| Watchdog | The daily digest was sent in the last 26 h |

It only reads: it creates no test leads, sends no emails and writes nothing to HubSpot. Telegram gets an alert only when something FAILS, at most once a day for the same failure. To adapt the stage-name check, edit the expected labels in the "Health report" node.

## Safe by default

- **Test mode is on:** every email goes to the test inbox until you set `modo_prueba` to false.
- **Approval links are signed:** only the link sent by email can approve or reject.
- **The AI never decides alone:** Gemini only reads the message. Plan, score and approval come from fixed rules you can audit, and attempts to manipulate the AI are flagged.
- **No personal data or secrets in this template:** credentials are referenced by type only.
